# ongaku-os

A minimal Debian 13 system that boots straight into [cmus](https://cmus.github.io/).

- Live USB and installer (amd64)
- English and Japanese text
- PipeWire audio with an ALSA fallback
  
## Live USB storage

The first boot turns the USB's free space into a drive called `ongaku-music`. This drive is the live system's music library: it appears as `/music`, cmus loads it automatically, and it is kept after restarts.

Add songs from a Linux PC, in any folders you like. Reflashing the USB can erase them, so keep a backup.

## Sync

Plug that USB into a PC with ongaku-os installed. New and changed songs are copied to `/music` automatically. Wait for "safe to unplug" in cmus.

Nothing on the PC is deleted, but files with the same name and folder are replaced.

## Build

**Actions → Build ISO → Run workflow**, then download `ongaku-os-iso`.

## Note

Hardware support varies. Installing can erase your drive, so back up first.

*Unofficial project, not affiliated with cmus or Debian.*
