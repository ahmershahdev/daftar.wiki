# Verifying a notice

Forwarded "official notices" are easy to fake. Every notice in Daftar is stored with the SHA-256 fingerprint of the
file the issuer published, so anyone can check a copy.

## In the browser

Open `/verify/` and drop the file. The browser computes the fingerprint with Web Crypto; the file never leaves the
device. The page then says whether a published (or withdrawn) notice has that fingerprint, and links to it.

A match means the file is byte-for-byte the archived document. No match means it was edited, re-saved, re-scanned or
compressed by a messaging app, or that Daftar does not have it. It does not by itself prove a forgery.

## From the command line

```sh
sha256sum notice.pdf                 # Linux
shasum -a 256 notice.pdf             # macOS
certutil -hashfile notice.pdf SHA256 # Windows
curl "https://<site>/verify/?sha256=<hash>"
```

The JSON API also returns `sha256` for each notice, and the citation files include it.
