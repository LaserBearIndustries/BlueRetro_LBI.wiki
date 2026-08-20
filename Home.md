# BlueRetro for GameCube — Laser Bear Industries

Firmware and documentation for the Laser Bear GameCube BlueRetro adapter.

The adapter lets Bluetooth controllers drive a real GameCube. The **BlueRetro
Companion** app runs on the console itself and configures the adapter through
the controller port, so remapping a pad or updating the firmware needs no
computer, no serial cable and no working Bluetooth.

## Companion app

| Page | What is on it |
| --- | --- |
| [[Companion App]] | What it is, what you need, getting it running, the main menu |
| [[Remapping Controllers]] | The mapping wizard, trigger modes, per-game profiles |
| [[Premade Profiles]] | Writing mappings as a text file instead of capturing them |
| [[Updating Firmware]] | Updating over the internet or from a card, and firmware slots |
| [[Storage]] | Choosing which card the app reads and writes, and the files it uses |
| [[Tools and Troubleshooting]] | Network, clock, debug logs, and what to try when something is wrong |

## Quick answers

**Nothing happens when I press buttons.** The controller is paired but the
adapter cannot decode it. See
[[Tools and Troubleshooting#a-controller-pairs-but-does-nothing]].

**Which firmware do I need?** The adapter reports its own board type, and the
app refuses to install firmware for the other one. See
[[Updating Firmware#hw1-and-hw2]].

**The update said it worked but nothing changed.** Check the version on the
app's front screen, then [[Updating Firmware#firmware-slots]].

**Files are landing on the wrong memory card.** See [[Storage]].
