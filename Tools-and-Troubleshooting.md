# Tools and Troubleshooting

**Tools** on the main menu holds the things you reach for when something has
already gone wrong, or once on the way to a beta.

| Item | See |
| --- | --- |
| Debug log | [below](#debug-log) |
| Firmware slots | [[Updating Firmware#firmware-slots]] |
| Network tools | [below](#network-tools) |

## Network tools

The pieces of the internet updater, separately, for when the one-press version
does not get there.

| Item | What it does |
| --- | --- |
| Bring the adapter up | Starts the Ethernet adapter and reports the address it got |
| Look up a name | Resolves a hostname, to tell "no network" from "no name service" apart |
| Check for updates without installing | Says what is available and changes nothing |
| Set the clock | See [below](#clock-and-timezone) |

Bring the adapter up first — the other three need it. If it fails there, the
problem is the cable, the adapter or the DHCP server, and nothing further along
is worth trying.

If bring-up works but a name lookup does not, the network is fine and name
resolution is not. The app asks your gateway first, then falls back to public
resolvers.

## Clock and timezone

The GameCube keeps its clock on a small battery. If that battery is flat or
disconnected — and on an adapter installation it is often disconnected — the
console has no idea what day it is, and everything the app writes to a card is
dated 1991.

**Set it from the internet** fetches the time and sets both the running clock
and the console's own clock.

**Change the timezone** is the other half. Network time is UTC, and no time
service can know where the console is, so the offset is a list to pick from:
21 zones, with summer time handled per zone — Arizona and Queensland do not
shift, their neighbours do.

The zone is written into **the console's own settings**, which is where the
console keeps this itself. Once set, the clock comes up in local time on every
boot with the app not involved, and other software on the machine sees it too.

It is also saved to your card, because that setting lives on the same battery
as the clock. A console with the battery disconnected forgets both, and the
copy on the card is what puts it back without asking again.

## Debug log

Captures what the adapter's Bluetooth stack is doing, and saves it to a card as
`br_debug_trace.bin`. This is the thing to send with a support report about a
controller that will not work.

It works when Bluetooth is broken, which is the point of it.

**To capture something useful:**

1. Open **Tools → Debug log** and start a capture. Starting one rewinds it, so
   anything from before is discarded.
2. Reproduce the problem — pair the controller, press the buttons that do
   nothing.
3. Come back and save it.

Do this promptly. The log fills once and stops rather than wrapping, so a
capture left running while you do something else will be full of that
something else.

Then copy `br_debug_trace.bin` off the card and send it on.

## A controller pairs but does nothing

The pad connects, the adapter looks happy, and no button reaches the game.

**First, look at the Live input viewer.** It shows what the adapter is
receiving before any mapping is applied, which splits the problem cleanly in
two:

- **Buttons appear on that screen.** The adapter is receiving the pad fine and
  the mapping is the problem. Remap it — see [[Remapping Controllers]].
- **Nothing appears.** The adapter is receiving reports it cannot decode. Note
  what the second line says the controller is, and send a debug log.

A controller that shows as `unrecognised, treated as generic HID` is one the
adapter does not have in its list. Some work anyway; some need firmware
support.

## Buttons work but Start does nothing

If Start shows up as something else in the Live input viewer — `RS`, say —
the adapter has the pad's button layout wrong. That is a firmware matter rather
than something a remap can fix properly, though remapping will get you a
working Start in the meantime.

Worth reporting with a debug log and the name the viewer prints.

## The adapter's own gestures stopped working

Reset, pairing and power off are combos on the controller, and they are part of
the mapping. If they all stopped at once, the mapping lost them.

Remapping the controller restores them — they are added to every mapping
automatically and you do not need to capture them. Applying a premade profile
does the same.

## The app cannot find the adapter

`adapter  not detected` on the front screen means nothing answered on any port.

- Check the adapter is seated and the console is on.
- Older firmware may not have the app support built in at all. If the adapter
  works as a controller but the app cannot see it, that is the likely reason,
  and updating from the card is the way forward.

## Files are landing on the wrong card

See [[Storage]]. Reads search every card; writes go to the one marked `*` on
that screen.

## Game names instead of ID codes

Per-game profiles are listed by name if the app can find one. Create
`blueretro_games.txt` on your card with one line per game:

```
GALE01=Super Smash Bros. Melee
GM8E01=Metroid Prime
```

Games not listed show their ID code instead, which still works — it is just
harder to read.
