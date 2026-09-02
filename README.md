# Kymatra releases

Signed, notarized builds of **Kymatra**, a free audio visualizer for macOS that
draws a live oscilloscope behind your desktop icons.

**Download the latest version → [kymatra.com/download](https://kymatra.com/download)**

This repository holds the disk images and nothing else. The source is not here.

## Verifying a download

Every release lists the SHA-256 of its disk image, and the same hash is on the
download page. To check the file you got is the file that was published:

```
shasum -a 256 Kymatra.dmg
```

The image is signed with a Developer ID and notarized by Apple, so macOS opens
it without a warning. If you want to confirm that yourself:

```
spctl --assess --type open --context context:primary-signature -v Kymatra.dmg
```

That should say `accepted` and `source=Notarized Developer ID`.

## Requirements

macOS 26.0 or later, Apple silicon.

## Anything else

Bugs, suggestions and questions go to the
[Discord](https://discord.gg/xtYhkKtEeQ) or to support@kymatra.com. Issues are
turned off here because nobody is watching them.
