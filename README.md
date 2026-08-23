# Kali Linux Mouse Fix

## Problem

On Kali Linux X11, the USB mouse had erratic movement and reversed
left/right buttons. The laptop touchpad also interfered with the mouse.

## Diagnosis

The USB receiver was detected as:

`USB Receiver USB Receiver`

The touchpad was detected as:

`ELAN0751:00 04F3:31C2 Touchpad`

Testing the USB receiver showed that the physical mouse buttons were
mapped incorrectly.

## Working Fix

The mouse buttons were corrected with:

```bash
xinput set-button-map 10 3 2 1 4 5 6 7 8 9
