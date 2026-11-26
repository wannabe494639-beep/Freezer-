# Freezer

Native Windows gaming companion built with C# and WinForms.

## Windows download

The website and Freezer updater use the stable latest-release asset:

https://github.com/wannabe494639-beep/Freezer-/releases/latest/download/Freezer-latest.exe

Versioned installers and source archives are published at:

https://github.com/wannabe494639-beep/Freezer-/releases

## Releases

Windows releases are built by GitHub Actions from the matching source archive in `source/`. Create a branch named `release/vX.Y.Z` containing `source/Freezer-X.Y.Z-Source.zip`; the workflow builds the executable and publishes the versioned EXE, stable `Freezer-latest.exe`, and source ZIP as release assets.

The current source is Windows-only. Linux and macOS support may be added in later versions.
