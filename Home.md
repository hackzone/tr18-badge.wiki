## Assembly Instructions

[Photo assembly instructions: https://imgur.com/a/LZrb8vO](https://imgur.com/a/LZrb8vO)

## K so what do?

The Reality event badge has the following features:
* It looks pretty kickass
* Automagically animating RGB LEDs, with a retro toggle switch!

* Optional: a super bright white LED in the middle, with a push button!
* Optional: two 2.54mm 3.3v pin header breakouts, with a push button and a toggle switch to select the active one! Add any device you want!

Wait.. why is there an ESP8266 breakout on this thing?!
* Because we can!
* Because as any badass badge should, there's a Defcon Shitty AddOn (SAO) breakout on the badge, and if you want to use more than only its power bus, you can do just that with an ESP :')

## Bugs everywhere!
D3 doesn't have a trace to its GND pin ¯\\_(ツ)_/¯ You need to bend the GND pin of D4 to D3 to bridge the two.

## Team
Team HackZone delegation:
`Quinten van Kessel` - Prototyping, packaging
`Tom Clement` - PCB design, ordering, packaging