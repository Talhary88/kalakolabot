# kalakolabot

Encrypted deployment. The application source is stored encrypted in `source.enc`
and is only decrypted inside the CI runner at execution time, using a key held in
the repository's Actions secrets. The source is not readable from this repository.

## Required Actions secrets

Set these under **Settings → Secrets and variables → Actions**:

| Secret | Purpose |
| --- | --- |
| `SOURCE_KEY` | Decryption passphrase for `source.enc` (required) |
| `ENV_FILE` | Full `.env` contents |
| `CREDS_JSON` | WhatsApp `auth_info/creds.json` contents |
| `PAT_TOKEN` | GitHub PAT (`repo` + `workflow`) for run cancel / self re-dispatch |
| `PAGESPEED_API_KEY` | Optional |
| `SAFE_BROWSING_API_KEY` | Optional |
| `SSLLABS_EMAIL` | Optional |

The workflow runs on push to `main`, on a schedule, and via manual dispatch.
