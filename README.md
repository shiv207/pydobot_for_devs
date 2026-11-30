<!--
plan:
overview: How to drive a Dobot Magician from this repository and read each serial frame.
goal: Install the library, queue one move, and debug a stuck command from the printed log.
audience: Python developers writing arm, conveyor, or calibration scripts.
contentType: How-to
category: Robotics
open questions: The 20 mm sample move was not run on a physical arm.
-->

# Drive a Dobot Magician from Python

You’ll install this repository, open the arm, and queue one move. With `verbose=True`, each serial frame prints as `pydobot:` lines you can match to that move. Use those lines to see a command the arm never finished.

## Install the driver and this repository

Install the driver, then install this GitHub repository. The PyPI package named `pydobot` is a different library.

Install in this order:

1. Install the [Silicon Labs USB to UART driver][silabs].
2. Install this repository:

```sh
pip install git+https://github.com/shiv207/pydobot_for_devs.git
```

3. Confirm the import:

```python
import pydobot
```

From a checkout of this repo, run `pip install -e .` instead of the GitHub install. Stop when `import pydobot` raises no error.

[silabs]: https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers

The PyPI `pydobot` reader calls `read_all()` and parses the whole buffer as one frame. Its checksum ends with modulo 255. `pydobotplus` 0.1.3 documents `verbose=True`, but the constructor doesn't take that argument. In that version, `move_to` prints the pose on every call, waits by default, and uses a joint path.

This repository prints a frame only when `verbose` is true. `move_to` returns after the arm accepts the command, on a linear path. The checksum modulo is 256.

## Open the arm and queue a move

Omit `port` and the constructor scans for USB vendor ID (VID) `4292` or `6790`. `pose()` returns millimeters and joint degrees. `move_to` with `wait=True` returns after that command finishes.

```python
import pydobot

arm = pydobot.Dobot(verbose=True)
x, y, z, r, j1, j2, j3, j4 = arm.pose()
arm.move_to(x + 20, y, z, r, wait=True)
arm.close()
```

You’ll see `pydobot: NAME open` before the move and `pydobot: NAME closed` after `close()`. `NAME` is the port name from the driver. The sample adds 20&nbsp;mm on X, so check that the arm has that room. Call `close()` so the next process can open the port.

Pass `your_dobot_port` when more than one serial device is plugged in:

```python
arm = pydobot.Dobot(port="your_dobot_port", verbose=True)
```

## Read the serial log

`verbose=True` prints one line per serial event. `verbose=False` prints none of these lines. The logger named `pydobot` still warns when connect clears an alarm.

The trail uses these lines:

- `pydobot: NAME open` after the port opens
- `pydobot: failed to open serial port` when open fails
- `pydobot: >> MESSAGE` before each write
- `pydobot: << MESSAGE` after a full frame returns
- `pydobot: waiting for command N` while a call waits
- `pydobot: command N executed` when that index matches
- `pydobot: x:200.0 y:0.0 z:50.0 r:0.0 j1:0.0 j2:0.0 j3:0.0 j4:0.0` after a pose read
- `pydobot: NAME closed` after `close()`

`MESSAGE` is uppercase hex in the form `AA AA:LEN:ID:CTRL:PARAMS:CHECKSUM`. The reader finds that `AA AA` header, reads the length byte, and reads that many payload bytes. A stuck move shows a `>>` line with no matching `<<`, or a wait line whose index never executes.

## Keep a classic script on the same defaults

`move_to` defaults to `wait=False` and point to point (PTP) mode `MODE_PTP.MOVL_XYZ`. A call that omits `wait` queues the move and returns. Pass `wait=True` when the next line needs the arm at the target.

```python
arm.move_to(x, y, z + 40, r)
arm.move_to(x, y, z, r, wait=True)
```

`pose()` is the eight number tuple. `wait(ms)` queues a delay of `ms` milliseconds on the arm and doesn't sleep in Python. `suck(True)` and `grip(True)` take a bool. `go(x, y, z, r)` calls `move_to`.

Pass a mode when you want a joint move:

```python
arm.move_to(x, y, z, r, wait=True, mode=pydobot.dobot.MODE_PTP.MOVJ_XYZ)
```

`PTPMode` is the same enum as `MODE_PTP`. Scripts that import `pydobot.enums` can keep that import.

## Call the rest of the arm

`move_to` copies any coordinate you omit from the current pose. `get_pose()` returns a `Pose` with `position` and `joints`.

Motion calls:

- **`home()`**: Queues a home move and returns the command index.
- **`set_home(x, y, z, r=0)`**: Stores the home coordinate.
- **`move_rel(x=0, y=0, z=0, r=0, wait=False)`**: Adds the offsets to the current pose, then calls `move_to`.
- **`speed(velocity=100, acceleration=100)`**: Sets the speed later moves use, then waits.
- **`go_arc(x, y, z, r, cir_x, cir_y, cir_z, cir_r)`**: Queues an arc through the circle point.
- **`jog_x(v)`**, **`jog_y(v)`**, **`jog_z(v)`**, **`jog_r(v)`**: Jog that axis, then wait. Positive and negative `v` jog opposite ways. `0` stops.

End of arm calls:

- **`suck(enable)`**: Sets the suction cup and returns the command index.
- **`grip(enable)`**: Sets the gripper and returns the command index.
- **`laze(power=0, enable=False)`**: Sets the laser. The method name is `laze`. `power` is `0` to `255`.
- **`engrave(image, pixel_size)`**: Engraves from the current pose. `image` must provide `astype`, `min`, and `max`, as a NumPy array does.

Input and output calls:

- **`set_io(address, state)`**: Sets a multipurpose input/output (IO) pin. `address` must be from `1` to `22`.
- **`get_eio(address)`**: Reads extended input/output (EIO) and returns the reply message.
- **`set_eio(address, level)`**: Writes `level` and returns the reply message.
- **`set_color(enable=True)`**: Enables the color sensor and returns the command index.
- **`get_color()`**: Returns `[red, green, blue]` as three bools.
- **`set_ir(enable=True)`**: Enables the infrared (IR) sensor and returns the command index.
- **`get_ir()`**: Returns the IR state as a bool.
- **`set_hht_trig_output(state)`**: Sets the handheld teaching (HHT) trigger output.
- **`get_hht_trig_output()`**: Returns that output as a bool.

Conveyor calls:

- **`conveyor_belt(speed, direction=1, interface=0)`**: Sets belt speed. `speed` is `0.0` to `1.0`. `direction` is `1` or `-1`.
- **`conveyor_belt_distance(speed_mm_per_sec, distance_mm, direction=1, interface=0)`**: Moves a distance and returns the command index. `speed_mm_per_sec` above `100` raises `DobotException`.

Alarm calls:

- **`get_alarms()`**: Returns the `Alarm` values that are set.
- **`clear_alarms()`**: Clears the alarm state.

Connect logs a non-empty alarm set, then clears it.

## Catch a failed call

`DobotException` covers a missing arm, a port that didn't open, and a quiet port. It also covers an argument outside the ranges above. The port errors use the text `Device not found!` or `No response!`.

`move_to` raises `ValueError` when `position` is missing and `x`, `y`, and `z` are all missing. Catch `DobotException` around `Dobot()` when the cable may be unplugged. With `verbose=True`, `failed to open serial port` prints, then Python raises the exception.
