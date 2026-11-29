# Operations

## Recover a request

If the client disconnects during a transaction, its outcome may be unknown.
Query the original request ID or use the documented recovery flow before
retrying. If a retry is needed, keep the original ID and parameters. Do not
create a new request ID just because the first response was lost.

## Back up and restore

Back up the local state directory while the service is stopped or by following
the documented consistent-copy procedure. Validate a backup and restore it to
a separate directory before relying on it.

- [Kernel CLI and recovery](https://github.com/FeiSaMa/molt/blob/main/docs/operations/kernel-cli.md)
- [Backup and restore](https://github.com/FeiSaMa/molt/blob/main/docs/operations/v2-backup-restore.md)
- [User systemd service](https://github.com/FeiSaMa/molt/blob/main/docs/operations/molt-kernel-systemd.md)
- [External integration boundary](https://github.com/FeiSaMa/molt/blob/main/docs/operations/external-integration.md)

## Install packages

The [v1.2.0rc10 Linux x86_64 prerelease](https://github.com/FeiSaMa/molt/releases/tag/v1.2.0rc10)
provides deb, rpm, and Arch packages. They require glibc 2.43+ and Python
3.11+, are unsigned, and include SHA-256 checksums in `SHA256SUMS`. Verify the
downloaded asset before installing. The systemd user unit is included but is
not enabled or started automatically.

The current release notes and package validation details are in the
[repository release notes](https://github.com/FeiSaMa/molt/blob/main/docs/releases/1.2.0rc10.md).
