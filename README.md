# Kymatra releases

Builds of **Kymatra**, a free music visualizer for Mac and Windows that draws
whatever your computer is playing on your wallpaper, behind your desktop icons.

**Download the latest version → [kymatra.com/download](https://kymatra.com/download)**

This repository holds the downloads and nothing else. The source is not here.
Each release carries two files:

- `Kymatra.dmg`, for Mac: signed with a Developer ID and notarized by Apple.
- `Kymatra-Windows-<version>-x64.zip`, for Windows: not signed, so Windows asks
  before the first run. Choose More info, then Run anyway.

## Verifying a download

Every release lists the SHA-256 of each file, and the same hashes are on the
download page. To check the file you got is the file that was published:

On a Mac, in Terminal:

```
shasum -a 256 Kymatra.dmg
```

On Windows, in PowerShell:

```
(Get-FileHash Kymatra-Windows-<version>-x64.zip).Hash.ToLower()
```

On a Mac, macOS opens the disk image without a warning. If you want to
confirm that yourself:

```
spctl --assess --type open --context context:primary-signature -v Kymatra.dmg
```

That should say `accepted` and `source=Notarized Developer ID`.

## Requirements

- Mac: macOS 26.0 or later, Apple silicon.
- Windows: Windows 11, or Windows 10 22H2, 64-bit.

## Anything else

Bugs, suggestions and questions go to the
[Discord](https://discord.gg/xtYhkKtEeQ) or to support@kymatra.com. Issues are
turned off here because nobody is watching them.
