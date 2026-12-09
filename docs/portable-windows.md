# PdfCraft Portable for Windows

This branch adds a dedicated Windows x64 portable build to the upstream PdfCraft source.

## Build

The `.github/workflows/portable-windows.yml` workflow runs on pushes to `portable-windows`
and can also be started manually from **Actions → Windows portable build → Run workflow**.

It uses the upstream Windows packaging script:

```powershell
dotnet tool install --global wix --version 5.0.2
pwsh packaging/windows/package.ps1 -Arch x64
```

The script builds the GUI and CLI with the statically linked MSVC C runtime, stages the OCR
models and required notices, creates the portable ZIP, and runs its packaging checks. No
Visual C++ Redistributable installation is required on the target PC.

## Run portably

1. Download the `pdfcraft-*-windows-x64-portable.zip` artifact from the workflow run.
2. Extract the entire ZIP to a writable folder or USB drive.
3. Run `pdfcraft.exe`.

The included `portable.txt` marker makes PdfCraft keep settings, logs, crash recovery files,
and new digital IDs in `PdfCraftData` beside the executable. Keep the whole extracted folder
together when moving it between computers. If the drive is read-only, PdfCraft falls back to
the normal per-user data folders.

The portable copy does not silently change Windows' default PDF application or register itself
system-wide. The upstream `packaging/windows/portable.txt` file documents optional per-user
registration and how to undo it.

## Scope

- Windows x64 (Intel/AMD 64-bit).
- Uses the original PdfCraft GUI, CLI, OCR model staging, and portable-mode implementation.
- Does not replace or modify the upstream `main` branch.
- Workflow artifacts are retained by GitHub Actions for 30 days.
