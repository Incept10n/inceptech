# inceptech

ArgoCD **App-of-Apps** for the inceptech cluster — GitOps manifests only, no
application code.

- `root-app.yaml` — ArgoCD `Application` pointing at `apps/`, creating one
  `Application` per top-level `apps/*.yaml` (`include: '*.yaml'`, no recursion).
- `apps/<name>/` — manifests and/or Helm values for one service.
- `apps/<name>.yaml` — its ArgoCD `Application` wrapper.
- Sync policy is automated (`prune: true`, `selfHeal: true`) for every app.

## Secrets architecture

No secret values live in git:

```
OpenBao (KV v2, mount "secret")
   ↑  kubernetes auth: role eso-role, bound SA external-secrets/external-secrets
External Secrets Operator  →  native Kubernetes Secrets  →  workloads
```

- Single entry point: `ClusterSecretStore/openbao-backend`
  (`apps/openbao-conf/secretstore-openbao.yaml`).
- One `ExternalSecret` per consumer namespace (see `apps/*/…-external-secret…`).

## OpenBao bootstrap (manual)

The `openbao` ArgoCD app installs chart `openbao:0.30.4`
(`apps/openbao/values.yaml`): persistence ON, agent injector OFF.
The chart does **not** initialize or unseal the server, and the auth method,
role, policy and KV data are **not** managed by git — bootstrap them once per
fresh install.

> **`init` and `unseal` are always done by hand** — there is no auto-unseal
> (Shamir seal). After init, store the unseal keys and root token **outside the
> cluster** (password manager / external KMS).

All commands run through the CLI inside the server pod (binary is `bao`):

```bash
kubectl -n openbao exec -it openbao-0 -- bao
```

### 1. Init — once, on fresh storage only

```bash
kubectl -n openbao exec -it openbao-0 -- bao operator init
```

Prints **5 Shamir keys (threshold 3)** and a **root token**.
Losing ≥3 keys means losing all secrets permanently.

### 2. Unseal — after every pod / node restart

```bash
kubectl -n openbao exec -it openbao-0 -- bao operator unseal   # key 1
kubectl -n openbao exec -it openbao-0 -- bao operator unseal   # key 2
kubectl -n openbao exec -it openbao-0 -- bao operator unseal   # key 3 of 5 → unsealed
```

### 3. Login as root

```bash
kubectl -n openbao exec -it openbao-0 -- bao login   # paste the root token
```

### 4. KV v2 mount

`ClusterSecretStore` expects `path: "secret"`, `version: "v2"`:

```bash
kubectl -n openbao exec -it openbao-0 -- bao secrets enable -path=secret -version=2 kv
```

### 5. Kubernetes auth method

```bash
kubectl -n openbao exec -it openbao-0 -- bao auth enable kubernetes

# Dedicated reviewer SA allowed to call the TokenReview API
kubectl -n openbao create serviceaccount openbao-auth-reviewer
kubectl create clusterrolebinding openbao-auth-reviewer \
  --clusterrole=system:auth-delegator \
  --serviceaccount=openbao:openbao-auth-reviewer

# Long-lived reviewer token — TokenRequest tokens (kubectl create token)
# expire after ~1h and would silently break auth
kubectl -n openbao apply -f - <<'EOF'
apiVersion: v1
kind: Secret
metadata:
  name: openbao-auth-reviewer-token
  annotations:
    kubernetes.io/service-account.name: openbao-auth-reviewer
type: kubernetes.io/service-account-token
EOF

REVIEWER_JWT=$(kubectl -n openbao get secret openbao-auth-reviewer-token \
  -o jsonpath='{.data.token}' | base64 -d)

kubectl -n openbao exec -it openbao-0 -- \
  bao write auth/kubernetes/config \
      kubernetes_host="https://kubernetes.default.svc" \
      kubernetes_ca_cert=@/var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
      token_reviewer_jwt="$REVIEWER_JWT"
```

### 6. Policy + role

The role name **must match** `apps/openbao-conf/secretstore-openbao.yaml`
(`eso-role`), and the bound SA must match the ClusterSecretStore's
`serviceAccountRef`:

```bash
kubectl -n openbao exec -i openbao-0 -- bao policy write eso-policy - <<'EOF'
# KV v2 read for the External Secrets Operator
path "secret/data/*" {
  capabilities = ["read"]
}
path "secret/metadata/*" {
  capabilities = ["list", "read"]
}
EOF

kubectl -n openbao exec -it openbao-0 -- bao write auth/kubernetes/role/eso-role \
    bound_service_account_names="external-secrets" \
    bound_service_account_namespaces="external-secrets" \
    policies="eso-policy" \
    ttl=1h
```

### 7. Secret data

KV keys consumed by the `ExternalSecret`s:

| KV key (`secret/data/…`)     | ExternalSecret          | Namespace         |
|------------------------------|-------------------------|-------------------|
| `watchly-api` (api-key)      | `watchly-api-secret`    | watchly           |
| `watchly-3d-models`          | `watchly-3d-models-secret` | watchly-3d-models |
| `savely`                     | `savely-secret`         | savely            |
| `displayify`                 | `displayify-secrets`, `displayify-lb-secrets` | displayify, nginx-load-balancer |
| `regru` (REGRU_USERNAME, REGRU_PASSWORD) | `regru-password` | cert-manager |
| `outline` (`postgres_password`, `secret_key`, `utils_secret`, `oidc_client_secret`) | `outline-secrets` | outline |
| `outline` (`outline_api_token`, `yandex_s3_access_key_id`, `yandex_s3_secret_access_key`) | `outline-backup-secret` | outline |
| `coffeely-backup` (`yandex_s3_access_key_id`, `yandex_s3_secret_access_key`) | `coffeely-backup-secret` | coffeely |
| `auth` (`session_secret`, `storage_encryption_key`, `jwt_secret`, `oidc_hmac_secret`, `oidc_client_secret_hash`, `oidc_issuer_private_key`, `users_yml`) | `auth-secrets` | auth |

> `regru-password` also exists as a manually created secret in the
> `cert-manager` namespace — delete it after the KV entry is filled in, or the
> ExternalSecret will refuse to own it (ownership conflict).
>
> `REGRU_USERNAME` is required by the reg.ru DNS01 webhook
> (`apps/regru-webhook/`), which is what lets cert-manager solve `regru-dns`
> challenges with the `regru-dns` ClusterIssuer. The `ExternalSecret` uses
> `dataFrom.extract`, so every key under KV `secret/regru` (e.g.
> `REGRU_USERNAME`, `REGRU_PASSWORD`) lands in the secret automatically —
> no manifest change is needed when adding a key.

### 8. Verify

```bash
kubectl get clustersecretstore openbao-backend   # Ready=True
kubectl get externalsecret -A                    # STATUS=SecretSynced, READY=True
```

## Outline + Authelia bootstrap

Outline не поддерживает вход по логину/паролю нативно (только внешний
OIDC/SAML/Slack/Google). Поэтому рядом поднят **Authelia** (`auth` namespace,
<https://auth.inceptech.ru>) — OIDC-провайдер с локальной базой пользователей
логин/пароль (`file` backend, argon2id-хэши). Outline подключён к нему как
OIDC-клиент `outline` (callback: `https://outline.inceptech.ru/auth/oidc.callback`).

DNS нужен для **двух** имён (A → тот же IP, что у `coffeely.inceptech.ru`):

- `outline.inceptech.ru`
- `auth.inceptech.ru`

Пользователи и пароли лежат в OpenBao `secret/auth` ключом `users_yml`.
Сброс/смена пароля через веб отключены (файл смонтирован read-only) — пользователи
редактируются через `bao kv patch`. SMTP не настроен, поэтому приглашения и
email-уведомления Outline отключены; вход по OIDC работает без почты.

Одноразовая заливка секретов (после появления ArgoCD-приложений `auth` и
`outline`, до первого входа; `bao kv put` создаёт записи с нуля):

```bash
OIDC_SECRET=$(openssl rand -hex 32)
OIDC_HASH=$(docker run --rm --entrypoint authelia authelia/authelia:4.39.28 \
  crypto hash generate pbkdf2 --password "$OIDC_SECRET" | sed 's/^Digest: //')

read -rsp 'Пароль admin@inceptech.ru: ' ADMIN_PASSWORD; echo
ADMIN_HASH=$(docker run --rm --entrypoint authelia authelia/authelia:4.39.28 \
  crypto hash generate argon2 --password "$ADMIN_PASSWORD" | sed 's/^Digest: //')
USERS_YML=$(printf "users:\n  admin:\n    disabled: false\n    displayname: 'Admin'\n    password: '%s'\n    email: 'admin@inceptech.ru'\n    groups:\n      - 'admins'\n" "$ADMIN_HASH")
OIDC_KEY=$(openssl genrsa 2048 2>/dev/null)

jq -n \
  --arg postgres_password "$(openssl rand -hex 24)" \
  --arg secret_key "$(openssl rand -hex 32)" \
  --arg utils_secret "$(openssl rand -hex 32)" \
  --arg oidc_client_secret "$OIDC_SECRET" \
  '{postgres_password:$postgres_password, secret_key:$secret_key,
    utils_secret:$utils_secret, oidc_client_secret:$oidc_client_secret}' \
  | kubectl -n openbao exec -i openbao-0 -- bao kv put secret/outline -

jq -n \
  --arg session_secret "$(openssl rand -hex 32)" \
  --arg storage_encryption_key "$(openssl rand -hex 32)" \
  --arg jwt_secret "$(openssl rand -hex 32)" \
  --arg oidc_hmac_secret "$(openssl rand -hex 32)" \
  --arg oidc_client_secret_hash "$OIDC_HASH" \
  --arg oidc_issuer_private_key "$OIDC_KEY" \
  --arg users_yml "$USERS_YML" \
  '{session_secret:$session_secret, storage_encryption_key:$storage_encryption_key,
    jwt_secret:$jwt_secret, oidc_hmac_secret:$oidc_hmac_secret,
    oidc_client_secret_hash:$oidc_client_secret_hash,
    oidc_issuer_private_key:$oidc_issuer_private_key, users_yml:$users_yml}' \
  | kubectl -n openbao exec -i openbao-0 -- bao kv put secret/auth -
```

Добавление/смена пароля пользователя:

```bash
HASH=$(docker run --rm --entrypoint authelia authelia/authelia:4.39.28 \
  crypto hash generate argon2 --password 'НОВЫЙ_ПАРОЛЬ' | sed 's/^Digest: //')
kubectl -n openbao exec openbao-0 -- bao kv get -field=users_yml secret/auth > users.yml
# отредактировать users.yml (добавить пользователя / заменить password)
jq -Rs '{users_yml: .}' users.yml \
  | kubectl -n openbao exec -i openbao-0 -- bao kv patch secret/auth -
```

После изменения `users.yml` перезапусти Authelia (`kubectl -n auth rollout restart
deployment/authelia`): `watch` выключен, потому что на ноде исчерпан лимит
inotify-инстансов. Первый вошедший через OIDC пользователь становится
администратором Outline (дальше приглашения — вручную/без почты, либо добавить
SMTP в `outline-secrets`).

## Бэкап Outline в Markdown (Yandex Object Storage)

`apps/outline/backup-cronjob.yaml` — CronJob `outline-md-backup` (namespace
`outline`, ежедневно 04:00 МСК). Он вызывает штатный экспорт всего воркспейса
Outline (`collections.export_all`, формат `outline-markdown`): zip с `.md` на
каждый документ (иерархия коллекций/папок сохранена), вложениями и
относительными внутренними ссылками. Экспорт включает все обычные коллекции
(включая приватные при `includePrivate: true`), но **не** включает личные и
архивные коллекции. `pg_dump` не делается — это бэкап только контента.

Объект кладётся в
`s3://backup-inceptech/outline/<YYYY-MM-DD>/outline-markdown-<YYYY-MM-DD>.zip`
(бакет `backup-inceptech`, папка `outline`). После успешной загрузки и проверки
размера объекта джоба удаляет FileOperation из Outline, чтобы zip не занимал
PVC `outline-data`. Срок хранения старых бэкапов настраивается
lifecycle-правилом бакета.

Настройка:

- Бакет `backup-inceptech` (`ru-central1`), сервисному аккаунту выдана роль на
  запись/чтение объектов (например, `storage.admin` на бакет).
- `outline_api_token` в OpenBao — админский API-ключ Outline (не пароль
  пользователя). Создан ключ `outline-md-backup` для пользователя `Admin`;
  при необходимости его можно отозвать/пересоздать в Outline: **Settings →
  API & Access → New API key**, затем:

  ```bash
  kubectl -n openbao exec openbao-0 -- bao kv patch secret/outline \
    outline_api_token='<новый токен>'
  ```

- `yandex_s3_access_key_id` и `yandex_s3_secret_access_key` в OpenBao —
  статический ключ сервисного аккаунта Yandex Cloud.

Всё это уже применено: ExternalSecret `outline-backup-secret` синхронизирует
ключи в Secret, CronJob `outline-md-backup` создан ArgoCD.

Проверка вручную:

```bash
kubectl -n outline create job --from=cronjob/outline-md-backup outline-md-backup-manual
kubectl -n outline logs job/outline-md-backup-manual
```

## Бэкап Postgres coffeely в Yandex Object Storage

`apps/coffeely/backup-cronjob.yaml` — ConfigMap `coffeely-backup-script` и
CronJob `coffeely-db-backup` (namespace `coffeely`, ежедневно 04:00 МСК). Джоба
делает `pg_dump` базы `coffeely` (клиент PostgreSQL 17 через сервис
`postgres.coffeely.svc.cluster.local`), проверяет, что дамп непустой и содержит
маркер завершения `pg_dump`, сжимает gzip и проверяет архив `gzip -t`, затем
загружает его в бакет `backup-inceptech`:

`s3://backup-inceptech/coffeely/<YYYY-MM-DD>/coffeely-<YYYY-MM-DD>.sql.gz`

Сразу после загрузки сверяется размер объекта в S3 с локальным. Пароль БД
берётся из существующего Secret `coffeely-secrets` (`POSTGRES_PASSWORD`), а
ключи S3 — из отдельного Secret `coffeely-backup-secret`
(`apps/coffeely/backup-externalsecret.yaml`), который синхронизируется из
OpenBao `secret/coffeely-backup`; backend к S3-ключам доступа не получает.

Настройка:

- Бакет `backup-inceptech` (`ru-central1`) уже используется бэкапом Outline;
  сервисному аккаунту Yandex Cloud нужны права на запись/чтение (например,
  `storage.admin` на бакет).
- Завести ключи в OpenBao (можно скопировать значения из `secret/outline`, где
  уже лежит ключ сервисного аккаунта):

  ```bash
  kubectl -n openbao exec openbao-0 -- sh -c '
    AK=$(bao kv get -field=yandex_s3_access_key_id secret/outline)
    SK=$(bao kv get -field=yandex_s3_secret_access_key secret/outline)
    bao kv put secret/coffeely-backup \
      yandex_s3_access_key_id="$AK" yandex_s3_secret_access_key="$SK"
  '
  ```

- Срок хранения старых дампов настраивается lifecycle-правилом бакета на
  префикс `coffeely/` (здесь не управляется).

Проверка вручную:

```bash
kubectl -n coffeely create job --from=cronjob/coffeely-db-backup coffeely-db-backup-manual
kubectl -n coffeely logs -f job/coffeely-db-backup-manual
```

Восстановление (дамп содержит `CREATE TABLE` без `DROP` — восстанавливать в
пустую БД или предварительно пересоздать базу):

```bash
kubectl -n coffeely exec -i postgres-0 -- psql -U coffeely -d coffeely \
  < <(aws --endpoint-url https://storage.yandexcloud.net s3 cp \
       s3://backup-inceptech/coffeely/<YYYY-MM-DD>/coffeely-<YYYY-MM-DD>.sql.gz - \
       | gunzip -c)
```

## Migrating secrets between OpenBao instances

`scripts/migrate-secrets.sh` recursively copies every secret from a source
OpenBao KV v2 mount to a destination one (used when migrating to a rebuilt
cluster). Requires `bao` CLI and `jq` locally.

```bash
export SRC_TOKEN="s...."   # token of the SOURCE instance
export DST_TOKEN="s...."   # token of the DESTINATION instance

# Port-forward each instance so they are reachable locally:
#   source      -> http://127.0.0.1:8200
#   destination -> http://127.0.0.1:8201

./scripts/migrate-secrets.sh
```

Tokens are taken from the environment on purpose — do not hardcode them in the
script. The destination KV mount is created automatically if missing.

## ArgoCD UI access

The admin password is **not stored in git** — it is created once on ArgoCD
install:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
```

If the secret no longer exists (deleted after a password change), reset it with
`kubectl -n argocd exec argocd-server -- argocd account update-password`.

Port-forward the UI:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Open <https://localhost:8080>, login `admin`.
