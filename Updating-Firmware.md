# Updating Firmware

Two ways in, both installing through the controller port. Neither needs the
adapter removed from the console.

> **Do not power off during an install.** The screen says so; it means it.

## Update over the internet

One press does the lot: brings the network up, checks for a newer version,
downloads it, verifies it, and installs it.

Needs a Nintendo Broadband Adapter or compatible Ethernet adapter, and a card
with room for the download.

What it checks, in this order, before anything reaches the adapter:

1. The signed manifest is verified against a Laser Bear key **before any field
   in it is read**.
2. The download's size is checked before a byte is fetched.
3. The download's SHA-512 is checked against the manifest.
4. The board type in the image's own header is checked against the adapter.

Only then is the adapter opened for writing. By the time anything is sent, the
only thing being trusted is a signature made offline with a key that never
touches a build machine.

The download lands on your card as `blueretro_dl.bin` under its own name, so it
cannot overwrite an image you put there yourself, and a failed install can be
retried from the card without downloading again.

### If the network is not up

**Tools → Network tools** has the pieces separately: bring the adapter up, look
up a name, and check for updates without installing. See
[[Tools and Troubleshooting#network-tools]].

## Update from the card

Put `blueretro.bin` in the root of a card, or in the folder the app was
launched from. Both are searched, on every card the app can see.

If there is more than one, you choose — and the choice is made on versions
rather than on card names, since "sd or carda" is not a question anyone can
answer:

```
Update from the card
====================

  There is a blueretro.bin in more than one place. Which one?

 >  sd:/
      v26.08.3_LBI, 907680 bytes
      BlueRetro_hw2_gamecube
    carda:/
      v26.07_LBI, 901232 bytes
      BlueRetro_hw2_gamecube
```

Whichever card is selected under [[Storage]] comes first in that list.

Before flashing, the screen shows what is installed, what is on the card, and
which card it came from. Check the `from` line if you have several cards
that is the whole reason it is printed.

## HW1 and HW2

HW1 Generally refers to external dongles like those made by RetroTime,
HW2 Generally refers to internal adapters like the ones by Laser Bear Industries, but also includes DIY installs

The two adapter revisions take different firmware, and crossing them can leave
an adapter unable to answer the console at all which is the repair path most
owners have, so it is worth not losing.

Three things have to agree: what the adapter says it is, what the manifest says
the image is for, and the board name in the downloaded image's own header. The
last is the real gate.

- **A mismatch stops.** Nothing is written.
- **An adapter too old to say which board it is** is refused over the internet,
  rather than guessed at, and sent to the card path instead.
- **The card path warns but allows it**, because it is the only way out of an
  adapter that cannot identify itself. If you get that warning, be sure the
  image is right for your board — nothing there can check it for you.

## Firmware slots

**Tools → Firmware slots** shows the two update slots and the factory image,
which one is running, and the version in each. **A** boots the highlighted one
and the adapter restarts.

The choice sticks a power cycle will not undo it.

**Factory** is whatever was last flashed over serial. It is never touched by an
update, which makes it a reliable way back, but check its version on this
screen before going there: older builds cannot always come forward again with the companion app

### When an update "worked" but nothing changed

This screen is where to look. An adapter can end up running the older slot, in
which case everything about the update looked fine and none of it is in effect.

The reliable check is the **adapter version on the app's front screen**. If it
did not change after an update, the update is not what is running, whatever the
install screen said. Firmware slots will show which one is.
