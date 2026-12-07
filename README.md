# Musher releases

Signed builds of the Musher agent host `musher`, which pairs a machine with
your account and runs your agents on it. Each release `host-vX.Y.Z` is built
from the source tag `apps/cli/vX.Y.Z`.

## Files

| File | What it is |
| --- | --- |
| `musher-host-<os>-<arch>.tar.gz` (`.zip` on Windows) | `musher` for Linux, macOS, and Windows on amd64 and arm64, with `mls-client`, which agents need for projects, spm, which runs the host as a service, and their notices |
| `install.sh` | Installs the host on Linux or macOS and pairs the machine |
| `install.ps1` | The same for Windows, in PowerShell |
| `host.json` | The release's version and the server version it needs, which servers and machine updates read |
| `SHA256SUMS`, `SHA256SUMS.sig` | Every file's SHA-256, and its signature |

Releases with a hyphen in the tag, such as `host-v2.5.0-rc.1`, are
prereleases; `latest` and the install script skip them.

## Installing

On a Linux or macOS machine that runs agents:

```sh
curl -fsSL https://musher.eyvant.com/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://musher.eyvant.com/install.ps1 | iex
```

Each downloads the archive for the machine, checks it against `SHA256SUMS`,
installs `musher`, `mls-client`, and spm, and pairs the machine: it shows a
pairing code, a QR code, and a fingerprint to confirm in the app.
`install.sh` installs in `~/.local/bin`; `install.ps1` in
`%LOCALAPPDATA%\Programs\musher`, which it adds to the user's `PATH`. To name
the machine, run `curl -fsSL https://musher.eyvant.com/install.sh | sh -s -- -name build-01`,
or on Windows:

```powershell
& ([scriptblock]::Create((irm https://musher.eyvant.com/install.ps1))) -name build-01
```

Running the command again on a paired machine updates it to the latest
release.

To install by hand instead, download the archive for the system, unpack it,
and put `musher` (`musher.exe` on Windows) on `PATH`, with `mls-client` and
spm beside it. On macOS, a file downloaded with a browser is quarantined: run
`xattr -d com.apple.quarantine musher mls-client` before the first run.

## Checking a download

`SHA256SUMS.sig` is the base64 Ed25519 signature of `SHA256SUMS` under this
key:

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAFDmO7N29x/WIgZHX11p4NaUm9PySTXkJyZPxlth/2/M=
-----END PUBLIC KEY-----
```

Check it with OpenSSL 3, after saving the key as `release-key.pub`:

```sh
base64 -d SHA256SUMS.sig > SHA256SUMS.sig.bin
openssl pkeyutl -verify -rawin -pubin -inkey release-key.pub -in SHA256SUMS -sigfile SHA256SUMS.sig.bin
sha256sum -c --ignore-missing SHA256SUMS
```
