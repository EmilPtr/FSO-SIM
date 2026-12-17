# FSO-SIM

**On hold: the GitHub repo is archived (2026-12-16).** Unarchive it before
pushing anything.

A small, hand-built, motorized throttle for FreeSpace 2 Open: a lever
plus three ETS encoders, with a motor that moves the lever to follow the
game's speed (match speed). The design is in `throttle.md`; there is no
firmware or code yet.

History: an earlier, larger throttle design and a flight stick were both
dropped. They are in git history (the old throttle in `sim.md` and
`wiring.svg` before commit 20f9360) and are not requirements.

## Related project

ATACS (voice commands for FSO) is a separate project:
https://github.com/EmilPtr/FSO-ATACS, checked out next to this folder at
`../FSO-ATACS`.

- ATACS listens for a keyboard key for push-to-talk (Space by default),
  not a joystick button.
- Its `scripting.lua` is the FSO Lua API reference, and its file handoff
  through FSO's write folder is the model for sending the game's speed to
  the throttle.
