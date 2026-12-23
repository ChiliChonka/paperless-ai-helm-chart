# Changelog

One section per chart version, newest first. The section of a version becomes the "Changes" part of its
GitHub release (`scripts/release-notes.sh`). `scripts/check.sh` fails when the version in
`paperless-ai/Chart.yaml` has no section here – write it in the same PR that bumps the version.

## 1.5.0

paperless-ai **4.12.0** (unchanged). Brings the chart up to what paperless-ai 4.x can do; nothing changes for existing
installations until you use the new options. Read README → *Upgrade* → *To chart 1.5.0*.

- `admin.*`: the first administrator from a Secret, mounted as a file (`PAPERLESS_AI_ADMIN_PASSWORD_FILE`), instead
  of a setup wizard that is open to everyone until the first account exists
- `persistence.backups`: backups on a volume of their own (`/backups`, `BACKUP_DIR`), an existing claim or one the
  chart creates and keeps on `helm uninstall`; the backup page stops warning about the data volume
- `extraVolumes`, `extraVolumeMounts`: watch folders and export folders of the built-in archive; mounts below
  `/app/data` or over `/tmp` are rejected
- OIDC: `publicClient` (no client secret, PKCE), `adminGroups`, `syncGroups`, `providerLogout`, `appRedirectUris`
- NOTES and README: built-in archive (Paperless-ngx is optional), setup code, webhook for instant processing, upload
  size behind ingress-nginx, memory for OCR and LibreOffice, downloads at runtime; links to the upstream
  documentation fixed
- Verified with paperless-ai 4.12.0 on Kubernetes (Longhorn, uid 1000, read-only root filesystem): the
  administrator was created from the Secret (file `root:1000`, `0440`), the login worked, a backup was written to
  the backup volume and reported as separate (without it: on the data volume), `helm test` passed; `helm upgrade`
  from chart 1.4.0 with the new options went through

## 1.4.0

paperless-ai **4.12.0** (from 4.9.0). `helm upgrade` is enough; migrations 28–31 run on the first start. Read
README → *Upgrade* → *To chart 1.4.0*. **Security update**: 4.10.0 tightens access checks after a responsible report
(viewers could edit documents, API keys could create labels without the permission, mail credentials could be sent
to another server).

- 4.9.3: the first administrator can come from the environment (`PAPERLESS_AI_ADMIN_USERNAME`,
  `PAPERLESS_AI_ADMIN_PASSWORD` – the password with `valueFrom`); new navigation and settings
- 4.9.4: OCR without the AI analysis, less OCR memory
- 4.10: filters on top, tile sizes, app sign-in with single sign-on; the backup page warns when the backup folder
  lies on the data volume – with this chart it does (see README)
- 4.11: backups kept per day, week, month and year (`BACKUP_KEEP_DAILY`/`_WEEKLY`/`_MONTHLY`/`_YEARLY`)
- 4.12: workflows on a canvas with HTTP requests and code steps, only administrators build workflows, HTTP requests
  of workflows reach only the internet by default (`PAPERLESS_AI_WORKFLOW_HTTP_ACCESS`); separate AI provider for
  *Ask your archive* (`RAG_CHAT_*`)
- Verified with the chart's security context (uid 1000, read-only root filesystem, `/tmp` as emptyDir): 4.9.0
  started on an empty volume (migrations up to 27), then 4.12.0 on the same volume – migrations 28–31 applied,
  `/health` 200, no permission errors in the log

## 1.3.0

paperless-ai **4.9.0** (from 4.7.1). `helm upgrade` is enough; migrations 21–27 run on the first start. Read
README → *Upgrade* → *To chart 1.3.0*.

- 4.8: profile pictures, sign-in for apps (one key per device), sync API, German user interface
- 4.8.1: share links for documents of the built-in archive are **on by default** – switch them off with
  `PAPERLESS_AI_SHARE_LINKS=false` in `envs` if you do not want them; folder view, PDF editing, notes, barcodes
- 4.8.2–4.8.4: OCR with a vision model (Ollama or OpenAI-compatible), opt-in
- 4.9: backup and restore of the whole instance (*Settings → Backup*, off until switched on); the default folder
  `data/backups/archive` lies on the data volume – this chart has no extra volume for it yet.
  `BACKUP_PASSWORD` and `RAG_EMBEDDING_API_KEY` need `valueFrom` (render-time validation)
- Verified with the chart's security context (uid 1000, read-only root filesystem, `/tmp` as emptyDir):
  4.7.1 started on an empty volume, then 4.9.0 on the same volume – migrations 21–27 applied, `/health` 200; a
  backup from the command line was written into `data/backups/archive`

## 1.2.0

paperless-ai **4.7.1** (from 4.5.1). `helm upgrade` is enough; migrations 19–20 run on the first start. Read
README → *Upgrade* → *To chart 1.2.0*.

- 4.5.2: dates, schedules and logs follow `TZ` (without it: UTC) – set it via `envs`
- 4.6: office documents, text files and e-mails in the built-in archive (opt-in); LibreOffice is downloaded
  once to `data/office` (~80 MB) and needs about 1 GB of memory while loaded
- 4.6: OpenAI shuts `gpt-5`, `gpt-5-mini`, `gpt-5-nano` and `o3` down on 11 December 2026 – switch the model
- 4.7: searchable PDFs and an OCR API server for Paperless-ngx (both opt-in, served on the existing port)
- 4.7.1: scripts that sign in with a password and use the session cookie need the header `X-Requested-With`
  for changes; API keys are not affected
- Verified with the chart's security context (uid 1000, read-only root filesystem, `/tmp` as emptyDir):
  4.5.1 started on an empty volume, then 4.7.1 on the same volume – migrations 19–20 applied, `/health` 200

## 1.1.0

paperless-ai **4.5.1** (from 4.3.1). `helm upgrade` is enough; migrations run on the first start. Back up the
volume first and read README → *Upgrade* → *To chart 1.1.0*.

- 4.4: prompt rules – different prompts and settings per kind of document (`PROMPT_RULES` via `envs`)
- 4.5: optional built-in archive without Paperless-ngx (files in `data/library`), workflows, search syntax,
  API for the Paperless-ngx mobile apps (`/ngx`), MCP server (`/mcp`), API keys with fine-grained permissions
- 4.5: existing accounts become administrators; API keys need the new permissions to delete documents or
  manage labels
- 4.5.1: OCR with PP-OCRv6, model size selectable
- Verified with the chart's security context (uid 1000, read-only root filesystem, `/tmp` as emptyDir):
  4.3.1 started on an empty volume, then 4.5.1 on the same volume – migrations 10–18 applied, `/health` 200
- Not yet: extra volumes for watch folders (`/scans`, `/consume`)

## 1.0.0

paperless-ai **4.3.1**. paperless-ai 4.0 is a rewrite: one Node.js process, settings in
`data/config.json` + SQLite, environment variables override **and lock** settings in the web interface.

**Breaking – upgrade from 0.1.x needs manual steps** (README → *Upgrade*): chart 0.1.x put version labels
into the StatefulSet's volume claim template, which Kubernetes does not allow to change, so a plain
`helm upgrade` fails. Delete the StatefulSet once with `--cascade=orphan`, upgrade, delete the pod.
The PVC `data-<release>-0` is kept; paperless-ai migrates the 3.x `data/.env` and `documents.db` on the
first start.

- Paperless-ngx at any address (in-cluster Service or external URL): `paperless.url`, `paperless.publicUrl`,
  API token from an existing Secret (`paperless.existingSecret`), `hostAliases`, own CA bundle
  (`extraCaCerts`)
- Single sign-on with OpenID Connect (`oidc.*`), `publicUrl`; `TRUST_PROXY=1` with the ingress
- Probes on `/health` with a startup probe; container port fixed at 3000
- Runs as uid 1000 with a read-only root filesystem (`/tmp` as emptyDir), `fsGroup` 1000
- `image.variant: cuda` for OCR on NVIDIA GPUs
- Render-time validation: variables ending in `_KEY`, `_SECRET`, `_TOKEN`, `_PASSWORD` in `envs` need
  `valueFrom`; OIDC needs issuer, client secret and `publicUrl`
- Volume claim template only carries stable labels – later upgrades need no manual steps
- Paperless-ngx 3.5+: add the host paperless-ai uses to `PAPERLESS_ALLOWED_HOSTS` (README)

## 0.1.2

paperless-ai 3.0.9.

- Defaults: `ingress.enabled: false`, `persistence.data.size: 5Gi`
- README updated

## 0.1.1

paperless-ai 3.0.9. Initial version of the chart.
