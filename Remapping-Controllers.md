# Remapping Controllers

**Remap a controller** walks through every GameCube control in turn and records
what you press for it. It reads the pad directly rather than through its
current mapping, so a controller that is mapped wrongly — or not at all — can
still be used to answer the prompts.

The pad being remapped stops driving the game while this is happening, and
starts again when it finishes.

## Before it starts

Two questions come first, both answered before anything is captured.

### How your triggers work

| Choice | Suits | What it does |
| --- | --- | --- |
| Analog, click derived | Xbox and similar, no switch at the bottom | One analog capture; the click fires from the analog value near full travel |
| Analog plus a real full pull click | GameCube and NSO pads | Analog capture, then the click captured separately so it lands exactly where the hardware says |
| Digital only | Switch Pro and similar | Treated as buttons; the axis is driven to full so games reading the analog value still see a pressed trigger |

Pick the one that matches the pad in your hand. If your triggers have a
distinct click at the bottom of the pull, the middle option gives the most
faithful result — the click lands on the switch rather than wherever 95% of
the analog range happens to fall.

### Which profile to save it to

If the adapter has seen games run, it offers to attach the mapping to one of
them rather than to everything:

```
Save the new mapping for
========================

   > Metroid Prime
     Super Smash Bros. Melee
     Every game
```

A per-game profile wins over the general one while that game is running, and
the general one is left alone either way. **B** backs out of the wizard
entirely.

The top entry is usually the companion app itself, since running it is a launch
like any other. The cursor starts on the second entry for that reason.

## The prompts

About fourteen of them, in a fixed order, each showing a diagram of the
controller with the control being asked for highlighted.

- **Tap** the control you want to use for it.
- **Hold** anything to cancel the whole wizard.

Sticks are captured as a whole rather than one direction at a time — sweep the
stick in a full circle and it takes the pair.

Between prompts the wizard waits for the controller to sit still. If that takes
more than a moment it says so, which usually means a stick is not centring or a
trigger is resting off zero.

## The review

Nothing is written to the adapter until the end. The last screen says what was
captured and where it is going:

```
Mapping wizard - review
=======================

  Port 2, 14 controls captured.
  To be saved for: Metroid Prime

  Nothing has been written to the adapter yet.

  Tap anything to save it.
  Hold anything to throw it away and change nothing.
```

**Tap** to save. **Hold** to discard the lot — if you fluffed a prompt eight
steps back, this is the way out, and it really does change nothing.

## After saving

The mapping takes effect immediately; no restart. You are offered the chance to
map another controller — press something on the next pad first, since the
wizard remaps whichever device reported most recently.

The adapter's own gestures — reset, pairing, power off and the rest — are added
to every mapping automatically, so a remap can never cost you the ability to
power the console down from the pad. You do not need to capture them and there
is no prompt for them.

## If it fails

The adapter checks that every entry actually arrived before it commits, and
refuses the commit if one went missing. The app retries rather than accepting
that, because the alternative is asking you to walk through fourteen prompts
again.

If it still fails, the screen says so plainly and **your previous mapping is
untouched**. A refused commit is not a lost configuration.
