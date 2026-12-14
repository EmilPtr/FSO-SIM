# FSO-SIM

A hand-built throttle controller for FreeSpace 2 Open. `sim.md` holds the
layout: hardware, button and keypad mapping, and building notes. So far
the project is design only; there is no firmware or code yet.

## Related project

ATACS (voice commands for FSO) is a separate project:
https://github.com/EmilPtr/FSO-ATACS, checked out next to this folder at
`../FSO-ATACS`.

- Voice handles named ships, named subsystems and wingman orders. The
  throttle handles the fast, generic controls.
- The pinky button is ATACS push-to-talk. ATACS listens for a keyboard
  key (Space by default), not a joystick button.
- `voice/config.py` in `sim.md` means that file in the ATACS repo.
