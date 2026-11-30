# pydobot

Drive a Dobot Magician from Python. One `Dobot` object moves the arm, runs the tools on it, and can print every serial frame while you work.

Use it when you are writing a pick script, a conveyor cell, or a calibration routine and you need to see what the arm accepted.

## Install

Install the [Silicon Labs USB to UART driver](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers) first. The Magician shows up as a serial port only after that driver is present.

PyPI package `pydobot` is a different project. Install this one from GitHub:

```sh
pip install git+https://github.com/shiv207/pydobot_for_devs.git
```

From a checkout, use `pip install -e .` instead.

The import works when this succeeds:

```python
import pydobot
```

## Make the first move

Leave the port empty. The constructor looks for USB vendor id `4292` or `6790`, which is how a Magician enumerates.

```python
import pydobot

arm = pydobot.Dobot(verbose=True)
x, y, z, r, j1, j2, j3, j4 = arm.pose()
arm.move_to(x + 20, y, z, r, wait=True)
arm.close()
```

`pose()` returns millimeters and joint angles in degrees, in that order. `move_to` with `wait=True` returns after the arm reports that command finished. `close()` lets the next process open the same port.

Pass a device name when more than one serial port is present:

```python
arm = pydobot.Dobot(port="/dev/tty.usbserial-0001", verbose=True)
```

On connect you will see a short burst of setup frames, then the pose line, then the move. The first line and the last line look like this:

```text
pydobot: /dev/tty.usbserial-0001 open
pydobot: /dev/tty.usbserial-0001 closed
```

The sample adds 20 mm to X. Confirm the arm has room before you run it.

## See every frame

`verbose=True` prints the serial conversation to stdout. `verbose=False` prints nothing from this library. Alarm clearing still writes a warning through the logger named `pydobot`.

Each line starts with `pydobot:`:

- `pydobot: NAME open` after the port opens
- `pydobot: failed to open serial port` when the port does not open
- `pydobot: >> MESSAGE` before a write
- `pydobot: << MESSAGE` after a full frame comes back
- `pydobot: waiting for command N` while a call waits
- `pydobot: command N executed` when that index matches
- `pydobot: x:200.0 y:0.0 z:50.0 r:0.0 j1:0.0 j2:0.0 j3:0.0 j4:0.0` after a pose read
- `pydobot: NAME closed` after `close()`

`MESSAGE` is the frame in uppercase hex: `AA AA:LEN:ID:CTRL:PARAMS:CHECKSUM`.

That log is the debugging tool. A move that never finishes shows a `>>` with no matching `<<`, or a wait line whose index never executes. You do not have to attach a second serial program to see it.

The reader finds the `AA AA` header, reads the length byte, then reads that many payload bytes. It does not treat the whole receive buffer as one message.

## Keep scripts you already have

`move_to` defaults to `wait=False` and a linear path, `MODE_PTP.MOVL_XYZ`. A call that omits `wait` queues the move and returns. Pass `wait=True` when the next line of Python depends on the arm being there.

```python
arm.move_to(x, y, z + 40, r)          # returns after the arm accepts it
arm.move_to(x, y, z, r, wait=True)     # returns after the arm finishes it
```

`pose()` is still the 8 number tuple. `wait(ms)` still queues a delay on the arm. It does not sleep inside Python. `suck(True)` and `grip(True)` still take a bool. `go(x, y, z, r)` calls `move_to`.

To move in joint space, pass the mode:

```python
arm.move_to(x, y, z, r, wait=True, mode=pydobot.dobot.MODE_PTP.MOVJ_XYZ)
```

`PTPMode` is the same enum as `MODE_PTP`. The older enum in `pydobot.enums` is still there for scripts that already import it.

## Run the rest of the cell

Coordinates you omit are copied from the current pose. `get_pose()` returns a `Pose` with `.position` and `.joints` if you prefer names to the flat tuple.

Motion:

- `home()` queues a home move
- `set_home(x, y, z, r=0)` stores that home coordinate
- `move_rel(x=0, y=0, z=0, r=0, wait=False)` adds offsets to the current pose
- `speed(velocity=100, acceleration=100)` sets the speed used by later moves
- `go_arc(x, y, z, r, cir_x, cir_y, cir_z, cir_r)` queues an arc through the circle point
- `jog_x(v)`, `jog_y(v)`, `jog_z(v)`, `jog_r(v)` jog one axis. Positive and negative `v` jog opposite ways. `0` stops

End of arm:

- `suck(enable)` sets the suction cup
- `grip(enable)` sets the gripper
- `laze(power=0, enable=False)` sets the laser. The method name is `laze`. `power` is `0` to `255`
- `engrave(image, pixel_size)` engraves from the current pose. `image` must provide `astype`, `min`, and `max`, as a NumPy array does

IO and sensors:

- `set_io(address, state)` sets a multipurpose pin. `address` is `1` to `22`
- `get_eio(address)` and `set_eio(address, level)` read and write extended IO. Both return the reply message, not an int
- `set_color(enable=True)` and `get_color()` talk to the color sensor. `get_color()` returns `[red, green, blue]` as three bools
- `set_ir(enable=True)` and `get_ir()` talk to the infrared sensor. `get_ir()` returns a bool
- `set_hht_trig_output(state)` and `get_hht_trig_output()` set and read the handheld teaching trigger

Conveyor:

- `conveyor_belt(speed, direction=1, interface=0)` sets belt speed. `speed` is `0.0` to `1.0`. `direction` is `1` or `-1`
- `conveyor_belt_distance(speed_mm_per_sec, distance_mm, direction=1, interface=0)` moves a distance. Speed above `100` raises `DobotException`

Alarms:

- `get_alarms()` returns the `Alarm` values that are set
- `clear_alarms()` clears them

On connect, a non-empty alarm set is logged and then cleared.

## Where the other libraries stop

Classic `pydobot` covers `pose`, `move_to`, `suck`, `grip`, and `wait`. Its reader calls `read_all()` and parses the whole buffer as one frame. If two replies are sitting in the buffer, the parse is wrong. The checksum ends with modulo 255, marked as unchecked in that source.

`pydobotplus` 0.1.3 adds alarms, the conveyor, color, infrared, jog, home, and the laser. It also documents `Dobot(port, verbose=False)`. That constructor does not take `verbose`. The serial log goes through `logger.debug`, so with the default log level you see nothing. `move_to` prints the pose on every call. Its default move waits, and the path is a joint move, so a script copied from classic `pydobot` changes behavior.

This package is the classic calls, the Magician calls, and a log that follows the frames. `move_to` stays `wait=False` and linear unless you say otherwise. The checksum modulo is 256. A bad conveyor speed or a bad IO address raises `DobotException` instead of failing later inside the serial write.

## When a call fails

`DobotException` means the arm is missing, the port did not open, the port went quiet, or an argument is outside the range above. The text is `Device not found!` or `No response!` for the port cases.

`move_to` raises `ValueError` when you pass no position and no X, Y, or Z.

Catch `DobotException` around `Dobot()` if the USB cable is loose. The verbose line `failed to open serial port` prints first, then the exception.
