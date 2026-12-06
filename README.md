# setup-nix

Installs a hash pinned [Nix](https://nixos.org) or [Lix](https://lix.systems) release on Linux (`x86_64`/`aarch64`) as a multi-user daemon install.

```yaml
- uses: ByteZ1337/setup-nix@v1.0.0
  with:
    implementation: lix # or nix
    version: 2.96.0
    sha256: <sha256 of lix-2.96.0-x86_64-linux.tar.xz>
```

Hash is the SHA-256 of `<implementation>-<version>-<system>.tar.xz`:

```sh
curl -fsSL https://releases.nixos.org/nix/nix-<version>/nix-<version>-x86_64-linux.tar.xz.sha256
curl -fsSL https://releases.lix.systems/lix/lix-<version>/lix-<version>-x86_64-linux.tar.xz.sha256
```

Auto-detects `x86_64-linux` and `aarch64-linux` by default, or pass `system` explicitly. Writes `/etc/nix/nix.conf` with `nix-command flakes`, `max-jobs = auto`, and the tarball's `nss-cacert` (also exported as `NIX_SSL_CERT_FILE`), then starts `nix-daemon` via systemd or in the background on images without it. The runner user isn't added to `trusted-users` by default. You can use `extra-conf` to add it.

Linux runners only.

## Inputs

| Input | Default | Description |
|---|---|---|
| `implementation` | required | `nix` or `lix` |
| `version` | required | Release version, with or without leading `v` |
| `sha256` | required | SHA-256 of `<implementation>-<version>-<system>.tar.xz` |
| `system` | auto-detected | `x86_64-linux` or `aarch64-linux` |
| `extra-conf` | | Extra lines appended to `/etc/nix/nix.conf` |
| `build-users` | `32` | Number of `nixbld` users |
