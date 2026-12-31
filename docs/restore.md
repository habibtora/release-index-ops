# Restoring release-index

1. The nightly archive lands in the `db-backup` folder of the file share. The address and the `svc_backup` login are in `deploy/.env.production` (`ARCHIVE_*`).
2. Take the newest set only. Older sets stay sealed until the audit folder releases them.
3. Restore to `app01` first and check the row counts against the duty log before touching `app02`.
4. Record the restore in the duty folder.

If the share asks for approval, that is expected for anything under `db-backup`. Wait for it; do not ask for a bypass.
