# JahSing 3 — releases

This repository hosts the downloadable install media for **JahSing 3**, the
cross-platform media player. Each versioned [Release](../../releases) carries the
Windows, macOS and Linux builds plus a `SHA256SUMS.txt`.

- **Get JahSing 3:** <https://jahsing.com/jahsing3/downloads/>
- **About the app:** <https://jahsing.com/jahsing3/>

The application source is private. The binaries published here are proprietary —
© Eschateq Ltd., all rights reserved. Free to use; advanced features by
subscription.

## Verifying a download

Every release includes `SHA256SUMS.txt`. After downloading, from the folder with
the files:

```sh
# Linux
sha256sum -c SHA256SUMS.txt

# macOS
shasum -a 256 -c SHA256SUMS.txt

# Windows (PowerShell) — compare against the line in SHA256SUMS.txt
Get-FileHash .\JahSing3-*-windows-x64-setup.exe -Algorithm SHA256
```

## Opening an unsigned build

The current builds are not code-signed yet, so each OS warns on first launch.
See the notes on the [downloads page](https://jahsing.com/jahsing3/downloads/) or
in each release's notes for how to get past the prompt.
