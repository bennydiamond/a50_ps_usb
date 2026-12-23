# Astro A50 gen 5: PlayStation USB port on Linux

The Astro A50 gen 5 base station has a USB port meant for a PlayStation. Plugged into a Linux
PC, that port works as a stereo output and a microphone, but the headset disconnects and
reconnects every 7 seconds or so. The udev rule in this repository stops that loop. (udev is the
Linux service that applies settings to devices as they are plugged in.)

This makes it possible to share one headset between two PCs: the first on the PC port, the
second on the PlayStation port.

## Check that you have this problem

Set the base station to PlayStation, then look for the device:

```sh
lsusb -d 046d:0b1b
```

The PC port has a different ID, `046d:0b1c`, and does not need this rule.

Follow the kernel log with `sudo journalctl -k -f`. The loop looks like this, repeating with a
new device number each time:

```text
usb 5-4: new full-speed USB device number 30 using xhci_hcd
usb 5-4: reset full-speed USB device number 30 using xhci_hcd
usb 5-4: can't restore configuration #1 (error=-110)
usb 5-4: USB disconnect, device number 30
```

## Install

From a clone of this repository, on the PC connected to the PlayStation port:

```sh
sudo install -m 0644 70-a50-playstation.rules /etc/udev/rules.d/
sudo udevadm control --reload
```

Unplug the headset's USB cable, wait a few seconds, and plug it back in. The rule applies at
every later plug-in and reboot.

## Check that it works

Audio should appear about 6 seconds after plugging in. One "disconnected" notification during
that time is normal ([explained below](#the-first-connection-attempt-fails)).

In the output of `lsusb -t`, the headset should have no driver on its Human Interface Device
interface, and `snd-usb-audio` on the three audio ones:

```text
|__ Port 004: Dev 057, If 0, Class=Human Interface Device, Driver=[none], 12M
|__ Port 004: Dev 057, If 1, Class=Audio, Driver=snd-usb-audio, 12M
|__ Port 004: Dev 057, If 2, Class=Audio, Driver=snd-usb-audio, 12M
|__ Port 004: Dev 057, If 3, Class=Audio, Driver=snd-usb-audio, 12M
```

If the microphone records only silence, check that the boom is down.

## Optional: name the audio devices

`52-a50-playstation.conf` makes the output show up as "A50 PlayStation" and the microphone as
"A50 PlayStation Mic" in volume controls. It only changes these names, and the reset fix does not
depend on it. It needs WirePlumber 0.5 or newer, the service that manages PipeWire audio devices
(check with `wireplumber --version`).

As your normal user, without `sudo`:

```sh
mkdir -p ~/.config/wireplumber/wireplumber.conf.d
cp 52-a50-playstation.conf ~/.config/wireplumber/wireplumber.conf.d/
systemctl --user restart wireplumber
```

The restart interrupts audio for a moment. To go back to the default names, delete the copied file
and restart WirePlumber again.

## Uninstall

```sh
sudo rm /etc/udev/rules.d/70-a50-playstation.rules
sudo udevadm control --reload
```

Then replug the headset.

## Limitations

- Button presses and status messages that the headset sends to the PC over this port are lost,
  and software cannot configure the headset through it.
- There is a single stereo output. The separate Game and Voice outputs, and the balance between
  them, exist only on the PC port.
- The rule is for Linux. Windows was not tested.

## Why this device is tricky

### One USB device, two unrelated functions

On this port the headset presents four interfaces, the units that Linux attaches drivers to:

| Interface | Class | Role |
|---|---|---|
| 0 | HID | Control messages in both directions |
| 1 | Audio control | Describes the audio layout |
| 2 | Audio streaming | Microphone to PC |
| 3 | Audio streaming | PC to headphones |

HID (Human Interface Device) is the USB class of keyboards, gamepads and media keys. The audio
interfaces are standard and work with the stock Linux driver. The trouble comes from interface 0,
but a USB reset applies to the whole device, so a problem there also cuts the audio.

### The HID interface triggers a reset

About 1.1 seconds after `usbhid`, the Linux HID driver, attaches to interface 0, the kernel
resets the headset. Detaching only that driver, with audio left running, stops the loop.

The delay matches the error handling in `usbhid`, which retries a failing device for one second
and then resets it. The underlying USB error was not captured, so that part is an inference. Why
the interface fails is also unknown; it may expect messages that only a PlayStation sends.

### The headset does not recover from the reset

A USB device normally resumes after a reset. This one stops answering when Linux selects its
configuration again, the step that activates its interfaces. Linux waits 5 seconds, reports
error `-110` (timeout), drops the device and detects it afresh. The driver attaches again, and
the loop restarts.

### The first connection attempt fails

The same timeout happens once at plug-in, before any interface exists:

```text
usb 5-4: can't set config #1, error -110
```

Linux then detects the headset a second time and the connection holds. This costs about
5 seconds and one notification. The rule cannot prevent it, because it acts on an interface that
has not been created yet.

### The rule has to act quickly

The rule sets `authorized` to `0` on interface 0, which makes Linux detach the driver and keep it
off. udev runs it after the interface appears, so `usbhid` attaches for a moment first and the
rule must finish before the reset at 1.1 seconds. In normal conditions it does.

Slowing down USB setup breaks this. The kernel setting `usbcore.quirks=046d:0b1b:gn`, which adds
pauses between USB requests, looks like a plausible cure for the first failed attempt. In testing
it did not cure it, and the reset loop came back with the rule installed.

If the loop persists with the rule in place, the kernel boot parameter
`usbhid.quirks=0x046d:0x0b1b:0x0004` tells `usbhid` to ignore the device from the start, which
removes the race. It has not been tested on this headset.

## Tested with

One headset (USB device revision 1.03) on CachyOS, with kernel 7.3.6, systemd 262 and
PipeWire 1.6.12.

The syntax of `52-a50-playstation.conf` was checked, but the names have not been confirmed on a
running system yet.
