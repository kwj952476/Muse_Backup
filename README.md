# Muse_Backup

Encrypted backup packs (gpg AES-256), base64-encoded (.b64) for connector upload while SSH egress is down.
Restore: base64 -d <pack>.b64 > pack.gpg && gpg -d pack.gpg | tar --zstd -x ; verify MANIFEST.sha256 inside.
