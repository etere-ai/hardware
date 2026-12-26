# Adding a device: what we need

You do not need all of it. Every line you can fill in saves days.

## Any device

- Maker, exact model, firmware version, and the page of the product.
- How it connects: USB, serial over USB, Ethernet, Wi-Fi, Bluetooth.
- Where its protocol is written, or a program with an open licence that already speaks it. **Say which licence.** Reading
  how something works is fine. Copying code from a licence that forbids it is not, and we will not merge it.
- Whether it can transmit. Then we need to know what must never be sent to it.

## A receiver that sends samples

- Frequency ranges, and what it does outside them.
- Sampling rates, and how much of each is clean, away from the edges.
- Format of a sample: how many bits, I first or Q first, byte order, real or complex.
- Gain: how many steps, how many stages, what "automatic" does.
- Whether the spectrum comes out reversed.
- Antenna power (bias tee): how it is switched, and its state when the device is turned on. **We leave it off**: it can damage
  what is connected to the antenna socket.
- On USB: vendor and product number, interface, endpoints.

## A radio with a control port

- Protocol: CI-V, Kenwood or Yaesu CAT, TCI, other.
- Serial speed, and the menu setting to change if there is one.
- The commands to read frequency, mode and signal, and what comes back.
- Whether it answers while it is transmitting.

## A capture is worth a thousand words

A few seconds of what goes back and forth is often enough. Before you attach it, take out serial numbers, addresses,
passwords and callsigns you do not want public.

## Two USB numbers on a Mac

Plug the device in, then in Terminal:

```sh
ioreg -p IOUSB -l -w 0 | grep -E '"(USB Product Name|idVendor|idProduct)"'
```
