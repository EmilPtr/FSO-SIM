# Motorized throttle

A small, hand-built throttle for FreeSpace 2 Open. It has only four
controls: a throttle lever and three encoders for energy (ETS). The gimmick
is that the lever is motorized. When the game changes your speed (match
speed, or the keyboard throttle keys), the lever moves to the new speed by
itself, the way a self-driving car's steering wheel turns on its own.

## Hardware

| Part | Used for |
|---|---|
| Lever with a potentiometer on its axle | Throttle axis, and the position feedback for the motor |
| Yellow TT gearmotor (1:48) | Moves the lever |
| L293D motor driver (one channel used) | Drives the motor from the microcontroller |
| 3 detented rotary encoders | Weapon, shield and engine energy |
| Pro Micro or RP2040 board | USB game controller, plus a USB serial port for the game's speed |
| Separate 7.5–9 V supply | Motor power. The L293D loses about 2–3 V, so the motor gets about 5–6 V. Not the board's USB 5 V |

There is no servo. A servo is only a geared motor, a pot and a controller,
and the lever already has the pot, so the microcontroller closes the loop
itself. This keeps one sensor instead of two, and the motor can coast
(go free) so the lever moves easily by hand.

## Controls

| Input | Game control | Notes |
|---|---|---|
| Lever pot | Throttle axis, **absolute** | All the way back is stop, all the way forward is full speed. |
| Weapons encoder | Weapon energy up/down | One detent = one step |
| Shields encoder | Shield energy up/down | One detent = one step |
| Engines encoder | Engine energy up/down | One detent = one step |

Bind everything in the game under Options → Controls. Each encoder step is
sent as a ~50 ms joystick button press (the game reads buttons once per
frame, so shorter presses can be missed).

ETS is zero-sum: raising one system lowers the other two. Encoders only say
"up a step" or "down a step", so they can never disagree with the game the
way fixed-position knobs would.

## Mechanics

- **Pot on the lever axle**, so it measures the lever, not the motor.
- **End stops on the lever**, not in the gearbox. Slamming the lever into
  the motor's gears is what cracks plastic teeth.
- **Turn the motor's output shaft by hand before building.** A 1:48 TT
  motor should turn with some effort. If it's too stiff (1:120 motors
  usually are), put a friction clutch (a spring-loaded felt or rubber
  washer) between the motor and the lever.
- Couple the motor's D-shaped output shaft to the lever with a printed
  adapter, or mount the lever on it and put the pot on the other end of the
  same axle.

## Game to throttle link

FSO doesn't send anything back to a joystick, so the game's speed comes
from a Lua script, the same way ATACS works:

1. **Lua (in FSO):** on each frame, read the player ship's
   `Physics.VelocityDesired` (a world vector), take its forward component,
   divide by `Physics.VelocityMax` forward speed, and clamp to 0–1. Write it
   to a file in the game's write folder about 20 times a second, and only
   when it changes.
2. **PC helper:** read that file and send the number over USB serial to the
   board.
3. **Board:** use it as the lever's target position.

The lever then follows any speed change the game makes, not only match
speed.

## Firmware

The control loop is proportional: drive the motor in proportion to the
error (target − pot), with a small deadband so it doesn't hunt around the
target. Slow down near the target, because the plastic gears have slop. Add
a derivative term only if it overshoots.

States:

- **Hand:** the motor coasts and the lever is free. The pot is the throttle
  axis as usual.
- **Game moves the lever:** when the game's speed differs from the lever's
  position by more than a threshold, drive the lever there. The pot follows,
  so the axis the game reads ends up at the same speed.
- **Takeover:** coast the motor at once and go back to Hand when any of
  these happens:
  - the pot moves the opposite way to the motor;
  - **driving but not moving:** the motor is driving hard but the pot
    shows the lever barely moving (something is holding it). Check every
    20–50 ms, and skip the first ~100 ms after the motor starts while it
    gets going;
  - the motor has driven for over ~0.5 s without reaching the target (a
    last resort).

  Never let the motor stall against a hand: that heats it and strips gears.

The game's speed comes from the lever, so it lags behind the lever while
your hand is moving it. Ignore the game's target while the lever is being
moved by hand, and for about half a second after it stops. Otherwise the
motor pulls the lever back to where it was a moment ago.

### Why not measure the motor's current

Current rises when a hand pushes against the motor, so it can detect a
grab. The pot does the same job with no extra parts. A TT motor's current
is messy: it spikes to near stall at every start, has brush and PWM noise,
and its normal running current changes with gear friction, so the gap
between normal and grabbed is small. The L293D also has no current sense
output. Add real current sensing (an INA219 or INA169 board) only if the
pot method feels too slow.

The L293D has no current limit either, so the takeover rules above are
what protect the motor, and they must always run. The chip's own thermal
shutdown is the only backstop if the firmware hangs. A DRV8833 with a
sense resistor would add a hardware current limit; consider it if you buy
parts later.

## Wiring notes

- **L293D:** pin 16 (logic power) to 5 V from USB; pin 8 (motor power) to
  the 7.5–9 V supply; all grounds joined. Drive IN1/IN2 for direction and
  PWM the enable pin for speed. Enable low = coast (lever free); enable
  high with IN1 = IN2 = brake. 3.3 V logic from an RP2040 is enough for its
  inputs.
- **Current:** each channel is rated 600 mA continuous, 1.2 A peak, and a
  TT motor can stall at about 1 A. Short stalls are fine; long ones trip
  its thermal shutdown. To get more headroom, run both channels in parallel
  (tie the matching inputs and outputs together).
- **Heat:** the four middle ground pins are its heat sink. Solder them to a
  wide area of copper or ground.
- The L293**D** (with the D) has the motor's flyback diodes built in. A
  plain L293 needs external diodes.
- Solder a 0.1 µF ceramic capacitor across the motor terminals.
- Run the motor's power and ground wires separately from the pot's, and
  average the pot readings. Brushed motor noise makes the pot reading jump.
- A little smoothing and a small deadzone at both ends of the pot let the
  lever reach exactly 0% and 100%.

## To test early

- With a throttle axis bound, check whether FSO overwrites match speed as
  soon as the axis reading changes. If the lever follows the game, the two
  never disagree, but confirm it.
- With the afterburner on, the desired speed goes past the normal maximum.
  Check what the lever should do then (clamping it at full is the plan).

## Open questions

- Encoder push buttons: unused for now.
- Lever travel angle and the pot's usable range.
