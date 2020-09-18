# Audio

32blit has 8 simultaneous audio channels capable of any permutation of waveforms from the set: `NOISE`, `SQUARE`, `SAW`, `TRIANGLE` and `SINE`.

Additionally a `WAVE` waveform type allows arbitrary waveform data - such as samples from an audio file - to be played.

Each channel has its own waveform generator with configurable frequency and volume feeding into an envelope generator and a basic low-pass filter.

## Waveform Generator

The waveform generator operates at 22050Hz.

Any permutation of the six available waveform types is supported. The output value is a sum of all the waveforms chosen, divided by the number of active waveforms.

Waveforms are generated using a waveform offset value from 0 to 65535. This offset is incremented upon every audio tick, depending upon the channel frequency: `((f * 256) << 8) / 22050`.

For example a frequency of 440 would increment the waveform offset value by 1307 every tick or 28819350 every second, thus overflowing the waveform offset back to 0 at a rate of 440 times a second. Understanding how the waveform offset is incremented is important to understanding how waveforms are generated.

### Noise

The Noise waveform does not use the offset directly. Instead, when the the waveform offset overflows to 65536 a new Noise sample is generated as a random integer between -2047 and 2048 using `rand()`. This sample is then used by the waveform generator.

### Saw

![](https://raw.githubusercontent.com/pimoroni/32blit-beta/waveform-graphics/docs/resources/32blit-audio-saw.png)

The Saw waveform rises from -32767 to 32768 with the value of the waveform offset.

The value of each sample is just: `offset - 0x7fff`

### Triangle

![](https://raw.githubusercontent.com/pimoroni/32blit-beta/waveform-graphics/docs/resources/32blit-audio-triangle.png)

The Triangle waveform rises from -32767 to 32765 while the waveform offset is `< 32767`:

```
sample = offset * 2 - 32767
```

When the waveform offset is `>= 32767` the waveform falls from `32767`  down to `-32769`.

### Square

![](https://raw.githubusercontent.com/pimoroni/32blit-beta/waveform-graphics/docs/resources/32blit-audio-square.png)

An additional `pulse_width` duty cycle value is used by the Square wave.

When the waveform offset is `< pulse_width` the Square wave will output `32767`.

When the waveform offset is `>= pulse_width` the Square wave will output `-32767`.

### Sine

![](https://raw.githubusercontent.com/pimoroni/32blit-beta/waveform-graphics/docs/resources/32blit-audio-sine.png)

For efficiency the Sine waveform uses a built-in lookup table (wavetable) of 256 values, mapping a complete sinusoidal wave starting at `-32768`.

The sine wave is offset by `pi / 2` producing a peak somewhere around the middle of the waveform.

A lookup into the Sine wavetable is calculated by shifting the waveform offset eight places to the right. `65535 >> 8 == 255`.

### Arbitrary Waveform (Wave)

The arbitrary waveform uses a 64 sample buffer filled by a user callback which is called when the end of the buffer is reached. This function must fill the channel `wave_buffer` with samples.

A separate wave position value tracks the current position in the buffer.

## Envelope Generator

The envelope generator has Attack, Decay and Release phases timed in milliseconds from 0 to 65535 (`uint16_t`). The sustain volume is a fraction of the channel volume from 0 to 65535.

```
  // Attack (750ms) - Decay (500ms) -------- Sustain ----- Release (250ms)
  // 
  //                +         +                                  +    +
  //                |         |                                  |    |
  //                |         |                                  |    |
  //                |         |                                  |    |
  //                v         v                                  v    v
  // 0ms               1000ms              2000ms              3000ms              4000ms
  //                                                                                  
  // |              XXXX |                   |                   |                   |
  // |             X    X|XX                 |                   |                   |
  // |            X      |  XXX              |                   |                   |
  // |           X       |     XXXXXXXXXXXXXX|XXXXXXXXXXXXXXXXXXX|                   |
  // |          X        |                   |                   |X                  |
  // |         X         |                   |                   |X                  |
  // |        X          |                   |                   | X                 |
  // |       X           |                   |                   | X                 |
  // |      X            |                   |                   |  X                |
  // |     X             |                   |                   |  X                |
  // |    X              |                   |                   |   X               |
  // |   X               |                   |                   |   X               |
  // |  X +    +    +    |    +    +    +    |    +    +    +    |    +    +    +    |    +
  // | X  |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |
  // |X   |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |
  // +----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+----+--->
```