# cncjs-pendant-keyboard

A pendant to control [cncjs](https://github.com/cncjs/cncjs) with a USB numeric keypad.

The pendant connects to the cncjs WebSocket server, listens to the keypad over HID, and translates key presses into G-code writes and cncjs workflow commands. The keymap is built into the script; there is no configuration step.

## Installation

1. [Install cncjs](https://github.com/cncjs/cncjs#getting-started)
2. Clone and install this project

```bash
sudo apt install libusb-1.0-0-dev libudev-dev
git clone https://github.com/jochenderwae/cncjs-pendant-keyboard.git
cd cncjs-pendant-keyboard
sudo npm install -g --unsafe-perm
```

## Usage

```bash
cncjs-pendant-keyboard [options]
```

Option | Description
--- | ---
`-s, --secret <secret>` | cncjs secret key (default: read from `CNCJS_SECRET` or `~/.cncrc`)
`-p, --port <port>` | Serial port to open, e.g. `/dev/ttyUSB0` (default: none, open on demand)
`-b, --baudrate <baudrate>` | Baud rate (default: 115200)
`--socket-address <address>` | cncjs host (default: localhost)
`--socket-port <port>` | cncjs port (default: 8000)
`--controller-type <type>` | Grbl, Smoothie or TinyG (default: Grbl)
`--access-token-lifetime <lifetime>` | Access token lifetime (default: 30d)

## Connection

On startup the pendant connects to the cncjs server.

* If `-p` was given, the port is opened immediately.
* Otherwise, press **NumLock** on the keypad to open the port given by `-p`.
* If a port is opened from the cncjs web interface, the pendant picks it up automatically.

The keypad NumLock LED follows the connection state (on while a port is open). LED control is best-effort and fails silently if the system does not allow writing to the LED sysfs entries.

Jog and workflow keys do nothing until a port is open.

## Keymap

Key | Action
--- | ---
NumLock | Open the controller connection (`-p` port)
Numpad 4 / 6 | Jog X- / X+
Numpad 2 / 8 | Jog Y- / Y+
Numpad 1 / 7 | Jog Z- / Z+
Hold a jog key | Repeat the jog (first repeat after 600 ms, then every 100 ms)
Numpad + / - | Jog step size: 0.01, 0.1, 1, 10 (cycles through)
Esc | Unlock (`$X`) then home (`$H`)
Backspace | Park (`G28`)
Tab | Toggle spindle (`M3 S1000` / `M5`)
Numpad * / / | Feed override up / down (Grbl realtime bytes, 1% per press)
Numpad 0 | Pause the gcode workflow
Numpad Enter | Start or resume the gcode workflow
Numpad . | Stop the gcode workflow

Jog commands are sent as relative moves (`G91 ...`) over the cncjs serial port. The workflow keys drive the cncjs gcode sender: load a program in the web interface first, then use Enter/0/. to start, pause and stop it.

## Setup startup

```bash
pm2 start $(which cncjs-pendant-keyboard) -- -p "/dev/ttyUSB0"
pm2 save
```