# Paperless Document Hub (paperless-ngx-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Paperless-ngx.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream Paperless-ngx
  `/api/health/` endpoint (default `http://127.0.0.1:8000`).
- **Webhook bridge**: `POST /v2/proxy/paperless-ngx-sso/api/webhook` normalizes Paperless event
  payloads (`type`/`action` or `event` strings; `document`/`data` blocks or flat fields) into
  Notify Hub events:
  - documents: `document-consumed`/`document-added`/`document-updated`/`document-accessed` (low),
    `document-shared` (medium), `document-deleted` (high)
  - taxonomy: `tag-created`/`tag-updated`/`correspondent-updated`/`document-type-created` (low),
    `correspondent-created` (medium), `tag-deleted`/`correspondent-deleted`/`document-type-deleted` (high)
  - tasks / mail: `task-failed` (high), `mail-processed` (low), `mail-failed` (high)
  - sharing / auth: `share-created`/`share-updated` (medium), `share-deleted` (high),
    `user-created`/`user-updated` (medium), `user-deleted`/`login-failed` (high), `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=paperless-ngx-sso --name="Paperless Document Hub" \
  --adapter=paperless --upstream=http://127.0.0.1:8000 \
  --repo=https://github.com/yv-meng/paperless-ngx-sso --version=1.0.0
python3 test_deb_local.py paperless-ngx-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/paperless-ngx-sso.sock` | TOS platform proxy |
| `/usr/local/paperless-ngx-sso/data`, `logs` | config + audit logs |
| system user/group `paperless-ngx-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
