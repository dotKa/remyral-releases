# Remyral 0.10.1

### Fixed

- Self-hosted install with `--tls letsencrypt`: the server never requested a certificate and served Traefik's default
  one. The Let's Encrypt resolver was set only on the HTTPS entry point, and Traefik applies that default only to
  routers without a TLS section of their own; every console router sets `tls=true`. `remyral-ctl` now writes a
  file-provider route (`proxy/dynamic/acme.yml`) that carries the resolver for the console name, on install, on a
  domain change (and its rollback) and on upgrade. An installation already on `--tls letsencrypt` gets it by re-running
  `sudo remyral-ctl install` (it keeps every secret). The `cloudflare` and `proxy` modes are unchanged. (#41)
