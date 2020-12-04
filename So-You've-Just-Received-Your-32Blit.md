Hello there. It's been a journey. Thank you for sticking with us.

If you're a Kickstarter backer and have just received your unit, it will probably have firmware v0.0.8 Beta and be pre-loaded with Rainbow Ascent. Uh, sorry about the latter.

If you're a beta backer who's been on the sidelines... you're going to want to update your firmware to at least v0.0.9 Beta- read on to find out how.

# Quickstart

The best way to try all of our - somewhat rough around the edges - examples and get a taste of 32blit is to grab the latest examples release compatible with your firmware from here: [32blit-beta-v0.0.9-STM32.zip](https://github.com/pimoroni/32blit-beta/releases/download/v0.0.9/32blit-beta-v0.0.9-STM32.zip).

You can either use an SD card by formatting it to FAT32 and copying the .bin files over, or you can use the [32blit tool](https://pypi.org/project/32blit/) to flash a single .bin file to external flash using `32blit flash flash --file filename.bin`.

You can also grab [Daft-Freak-contrib-v0.0.8.zip](https://github.com/pimoroni/32blit-beta/releases/download/v0.0.8/Daft-Freak-contrib-v0.0.8.zip), which contains a DOOM port, Gameboy emulator, MJPEG player, Music Player and Babble game, all created by beta power-user Daft-Freak.

And [rocks-and-diamonds-v0.0.1-STM32.zip](https://github.com/32blit/rocks-and-diamonds/releases/download/v0.0.1/rocks-and-diamonds-v0.0.1-STM32.zip), which contains an unfinished version of my Rocks And Diamonds remake.

# Update your firmware

There have been some SD card speed improvements and a significant bugfix since v0.0.8, so you might want to update your firmware. You should find a `firmware.bin` and a `firmware.dfu` file in [32blit-beta-v0.0.9-STM32.zip](https://github.com/pimoroni/32blit-beta/releases/download/v0.0.9/32blit-beta-v0.0.9-STM32.zip) (which you may already have downloaded for the examples).

We've prepared a guide to [flashing the firmware on your 32blit](https://github.com/pimoroni/32blit-beta/blob/master/docs/32Blit-Firmware.md#flashing-the-firmware-to-your-32blit) that should help you get this installed on your unit.

# Developing games for your firmware

If you're hanging on v0.0.9 for now, we don't blame you. To develop games for your firmware you'll want to start by grabbing the 32blit-beta repository at v0.0.9, which you can do with:

```
git clone https://github.com/pimoroni/32blit-beta -b v0.0.9
```

Then, head over to [Building & Running on 32blit](https://github.com/pimoroni/32blit-beta/blob/master/docs/32blit.md) and follow the guide for your respective operating system.

You should consider the [32blit boilerplate](https://github.com/32blit/32blit-boilerplate) as a starting point for your game. It will set up GitHub Actions to continually test your code, and will even release binaries for Windows, macOS, Linux and - of course - 32blit when you tag a release.

# The Cutting Edge

If you want to experience the cutting edge of 32blit, you should [join us on Discord](https://discord.gg/EyfGyP4jKV). Here the firmware is forged and ideas bounced back and forth.

One of the big things pending in 32blit-beta is "PIC." This stands for "Position-independent Code" and in plain English it means multiple games can be installed to, and executed from, 32blit's external flash rather than just the one-game-at-a-time approach in firmware v0.0.9 and before.

PIC is a breaking change, however. PIC games will not work on firmware v0.0.9 and before, and non-PIC games will trounce your external flash- hogging it all to themselves.

# Why are we still "Beta"?

I hear you. You're not a beta backer, but you're getting a 32blit with firmware still in flux.

Most of the real pain points have been ironed out, and the firmware has come leaps and bounds in the intervening months. The ever-talented Beta Backers have pushed 32blit further than we ever expected, and thus our ambitions and desires have grown in line with what the 32blit hardware has proven itself capable of.

As such we've got some really cool things we want to make happen before we consider the 32blit firmware "final". And even then, it'll still be in a constant cycle of improvement. Keep an eye on [32blit issues](https://github.com/pimoroni/32blit-beta/issues) and [pull requests](https://github.com/pimoroni/32blit-beta/pulls), read our [release notes](https://github.com/pimoroni/32blit-beta/pulls) and join the fray in Discord to learn exactly what these things might be.

Nothing should change that will dramatically affect your game code so you can, and should 😉, start writing games right away.