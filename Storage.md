# Storage

A GameCube can have several cards attached at once — an SD2SP2, an SD Gecko in
either memory card slot, a MemCard PRO GC, an optical drive emulator with its
own card. The **Storage** screen lists everything the app can see and lets you
say which one it writes to.

```
Storage
=======

  Downloads, settings backups and debug logs are written
  to the device marked *. Reading looks everywhere, so a
  file is still found wherever it was put.

 >* sd:/      GAMECUBE     1.8G free of 32.0G, writable
      holds firmware image, settings backup
    carda:/   (no label)   112.4M free of 1.9G, writable
    dvd:/     SWISS        29.1G free of 32.0G, read only
```

- **A** writes to the highlighted device from now on.
- **X** checks again — useful after a download, to see what landed where.
- **B** goes back.

## Reading and writing are different

**Reads search every device.** A file is wherever its owner put it, and
refusing to look elsewhere would help nobody. Your chosen device is searched
first, then the rest.

**Writes go to the chosen device and nowhere else.** A choice that quietly
falls back to another card is not a choice — so if a write cannot land where it
was told, it fails and names the device rather than appearing somewhere
unexpected.

## Whether a device is writable

Found out by writing to it: the screen creates a small file, writes a byte, and
removes it. There is no reliable way to be told — an optical drive emulator's
card is read-only through the drive interface, and a card can be
write-protected.

This runs when you open the screen, because opening it is you asking the
question. It does not happen at startup.

## The choice is remembered

The app has no settings of its own, so the choice is stored as
`blueretro_storage.txt` on the device you chose, naming that device.

It names it rather than merely existing because cards get cloned — a marker
saying `sd` sitting on `carda` is a copy, and is ignored. If two devices each
carry a marker naming themselves, that is genuinely ambiguous, so nothing is
chosen and the screen says why. Choosing again settles it.

## Device names

| Name | Usually |
| --- | --- |
| `sd:/` | SD2SP2 |
| `carda:/` `cardb:/` | SD Gecko, MemCard PRO GC, or anything else in a memory card slot |
| `dvd:/` | An optical drive emulator's own card — GC Loader, FlippyDrive |

A MemCard PRO GC appears as `carda` or `cardb` and needs nothing special.

The list comes from what the system actually mounted rather than a fixed list
of names, so a second partition or a device this app has never heard of shows
up on its own.

## Files the app uses

| File | What it is |
| --- | --- |
| `blueretro.bin` | Firmware image you supply, for updating from the card |
| `blueretro_dl.bin` | Firmware downloaded by the internet updater |
| `blueretro_config.bin` | Settings backup |
| `blueretro_profiles.txt` | Premade mappings — see [[Premade Profiles]] |
| `blueretro_games.txt` | Optional: game IDs and titles, so profiles show names rather than codes |
| `blueretro_clock.txt` | The timezone you chose |
| `blueretro_storage.txt` | Marks the device chosen on this screen |
| `br_debug_trace.bin` | Debug log, when you save one |

Only the first two are large. The rest are small enough to ignore.
