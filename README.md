# ongaku-os

A minimal Debian 13 system that boots straight into [cmus](https://cmus.github.io/).

- Live USB and installer (amd64)
- English and Japanese text
- PipeWire audio with an ALSA fallback
  
## Live USB storage

The first boot turns the USB's free space into a drive called `ongaku-music`. This drive is the live system's music library: it appears as `/music`, cmus loads it automatically, and it is kept after restarts.

Add songs from a Linux PC, in any folders you like. Reflashing the USB can erase them, so keep a backup.

## Sync to an installed PC

This copies your music from the live USB onto a computer with ongaku-os **installed**.

1. Start the PC normally, from its own drive.
2. Plug in the ongaku-os USB.
3. New and changed songs copy to the PC's `/music` automatically.
4. Wait for "safe to unplug" in cmus, then remove the USB.

Sync is one-way (USB to PC). It never deletes songs from the PC, but replaces files with the same name and folder.

## Build

**Actions → Build ISO → Run workflow**, then download `ongaku-os-iso`.

## Note

Hardware support varies. Installing can erase your drive, so back up first.

*Unofficial project, not affiliated with cmus or Debian.*
