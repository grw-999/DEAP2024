# DEAP2024

DEAP2024 is a Windows program for the design and evaluation of airfield pavements to DIO Design and Maintenance Guide 27 (DMG27).

This repository holds:

- `DEAP2024LatestVersion.json` - the latest program and aircraft database versions, read by DEAP2024 to tell users when an update is available
- `DEAP2024_minisign.pub` - the public key used to sign DEAP2024 downloads

## Verifying DEAP2024 downloads

Every DEAP2024 installer is published with two companion files:

- `<file>.sha256` - the SHA-256 hash, to check the download is complete
- `<file>.minisig` - a [minisign](https://jedisct1.github.io/minisign/) signature, to check the file came from the author and has not been changed

Public signing key (minisign, key ID 993E29CFF1E9AB7C):

    RWR8q+nxzyk+mRcWEaK7OG5Xz1akvS2ITklNRULRdMdjTAACNndVuNNG

Put the download and its `.sha256` and `.minisig` files in the same folder, then:

**Check the download is complete** (PowerShell):

    $f = "DEAP2024_0.9.8_x64_Installer.exe"
    $expected = (Get-Content "$f.sha256").Split(' ')[0]
    if ((Get-FileHash $f -Algorithm SHA256).Hash -eq $expected) { "OK - file matches" } else { "MISMATCH - do not install" }

or in Command Prompt `certutil -hashfile <file> SHA256`, or on Linux / macOS `sha256sum -c <file>.sha256`.

**Check the file came from the author** (minisign, any version from 0.8):

    minisign -Vm DEAP2024_0.9.8_x64_Installer.exe -P RWR8q+nxzyk+mRcWEaK7OG5Xz1akvS2ITklNRULRdMdjTAACNndVuNNG

A genuine file reports `Signature and comment signature verified` and a trusted comment naming the DEAP2024 version and file name. If either check fails, do not install the file.

The signing key will only ever be changed with a notice here, and the change will be visible in this repository's history.
