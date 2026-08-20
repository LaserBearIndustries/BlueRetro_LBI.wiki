# Premade Profiles

**Apply a premade profile** loads a mapping from a text file on your card
instead of capturing it button by button. Useful for a layout you already know,
for setting up several adapters the same way, and for anything the wizard
cannot express — a button mapped to two outputs, an unusual deadzone, turbo.

Put `blueretro_profiles.txt` in the root of a card. The app reads it from
whichever card has it.

## Format

A profile is a `[Name]` line followed by one mapping per line:

```
SOURCE,DEST[,max[,threshold[,deadzone[,turbo]]]]
```

- **SOURCE** is the control on the Bluetooth pad.
- **DEST** is what the GameCube sees.
- **max**, **threshold**, **deadzone** and **turbo** are optional and default
  to `100`, `50`, `0` and `0`.

Lines starting with `#` are comments. Blank lines are ignored.

```
[GameCube default]
LX_LEFT,LX_LEFT,100,50
LX_RIGHT,LX_RIGHT,100,50
RB_DOWN,RB_DOWN,100,50
MM,MM,100,50
LM,LM,100,50
LM,LT,100,95
```

Up to 16 profiles in one file; each may have up to 54 mappings.

## Names

The names are exactly what the **Live input viewer** prints, so whatever you
see on that screen can be typed straight into this file. That is the intended
way to find a name: press the control and read it off.

Face buttons are by **position, not letter** — `RB_DOWN`, `RB_RIGHT`,
`RB_LEFT` and `RB_UP` are the bottom, right, left and top of the diamond as
your thumb sees it. So the button under your thumb becomes GameCube A whatever
the pad happens to print on it, which is what makes one profile work across
Xbox, PlayStation and Nintendo layouts.

| Group | Names |
| --- | --- |
| Left stick | `LX_LEFT` `LX_RIGHT` `LY_DOWN` `LY_UP` |
| Right stick | `RX_LEFT` `RX_RIGHT` `RY_DOWN` `RY_UP` |
| D-pad | `LD_LEFT` `LD_RIGHT` `LD_DOWN` `LD_UP` |
| Face buttons | `RB_LEFT` `RB_RIGHT` `RB_DOWN` `RB_UP` |
| Triggers | `LM` `RM` analog, `LT` `RT` click |
| Shoulders | `LS` `RS` |
| Stick clicks | `LJ` `RJ` |
| System | `MM` (Start/Menu) `MS` (Select/Back) `MT` (Home) `MQ` (Capture) |

## The extra fields

**max** scales the output, as a percentage. `100` is full travel.

**threshold** is where an analog input counts as pressed, as a percentage. This
is what makes a full-pull click work:

```
LM,LM,100,50     analog trigger, normal
LM,LT,100,95     the same trigger also clicks, but only past 95%
```

Two lines from one source is how a single physical trigger drives both the
GameCube's analog value and its click.

**deadzone** ignores movement near centre, for a worn stick.

**turbo** repeats the input while held.

## Applying one

The app lists the profiles it found; pick one and it asks which game profile to
save it to, the same as the wizard.

**A profile replaces the whole mapping for that controller**, so list
everything it should do — anything you leave out is not mapped. The reset,
pairing and power off combos are the exception: they are added for you and do
not need listing.

If a line has a name the app does not recognise, that line is skipped and the
rest of the profile is applied. The count of skipped lines is reported at the
end, so a typo costs you one mapping rather than the whole file.

## A starting point

A `blueretro_profiles.txt` with a documented `[GameCube default]` profile —
what the adapter ships with — is included in the release. Copy it to your card
and edit from there.
