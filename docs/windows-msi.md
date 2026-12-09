# PdfCraft MSI installer for Windows

This branch adds a dedicated GitHub Actions workflow for the official Windows x64 MSI installer.
It is based on the upstream PdfCraft Windows packaging implementation; it does not replace or
change the `main` or `portable-windows` branches.

## Build automatically

A push to `windows-msi` starts **Actions → Windows MSI build**. The workflow can also be run
manually from the Actions tab.

## Build locally

On Windows with the Rust MSVC toolchain, Windows SDK, PowerShell 7 and .NET installed:

```powershell
dotnet tool install --global wix --version 5.0.2
pwsh packaging/windows/package.ps1 -Arch x64
```

The upstream packaging script builds the GUI and CLI with a statically linked MSVC C runtime,
stages OCR models and licence notices, builds the MSI with WiX v5, and runs the MSI/package
validation checks. It also creates a portable ZIP as a side effect; this branch's workflow
publishes only the MSI installer.

## Download

Open the successful workflow run, then download the
`pdfcraft-windows-x64-msi` artifact. It contains the `.msi` installer and its SHA-256 checksum.
The artifact is retained by GitHub Actions for 30 days.

## Signing

The upstream signing script signs the installer when the repository's Windows signing
credentials are configured. Without signing credentials, the build can still produce an
unsigned MSI; Windows may display its standard publisher warning.
