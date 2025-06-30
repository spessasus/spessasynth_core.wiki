# Getting started with spessasynth_core

## Installation
```shell
npm install --save spessasynth_core
```

## Minimal Setup
A minimal setup for the synthesizer involves two lines of code:
```ts
const synth = new SpessaSynthProcessor()
```

## Understanding the audio loop
Spessasynth_core provides very *raw* access to the audio data, outputing float PCM samples.
These samples can then be sent to speakers, saved somewhere or processed, generally in a loop.

### Example MIDI player audio loop
Here is the most basic audio loop for the synthesizer and sequencer:

```js
const bufferSize = 128;
while(true)
{
    sequencer.processTick();
    const samplesL = new Float32Array(bufferSize);
    const samplesR = new Float32Array(bufferSize);
    const reverbL = new Float32Array(bufferSize);
    const reverbR = new Float32Array(bufferSize);
    const chorusL= new Float32Array(bufferSize);
    const chorusR = new Float32Array(bufferSize);
    processor.renderAudio(
        [samplesL, samplesR],
        [reverbL, reverbR],
        [chorusL, chorusR]
    );
    // process the audio here
}
```
This loop processes the sequencer before rendering the audio to the buffers.
Note that spessasynth_core does not provide audio effects, so you will have to supply your own.

Also keep in mind that the buffer size should not be larger than 128,
as the renderAudio function calculates the envelopes and LFOs once,
so buffer size represents the shortest amount of time between those changes.

## Examples
### MIDI to WAV converter

Here is what this code does:
- Import necessary modules
- Read the files passed to the command line
- Initalize the processor
- Initalize the sequencer
- Initalize the output buffers
- Render loop:
  - Process sequencer
  - Initialize buffer arrays
  - Render out
  - Fill the output arrays
- Convert to WAV and save

```js
import * as fs from "node:fs";
import { MIDI } from "spessasynth_core";
import { SpessaSynthProcessor } from "spessasynth_core";
import { SpessaSynthSequencer } from "spessasynth_core";
import { audioToWav } from "spessasynth_core";
import { loadSoundFont } from "spessasynth_core";

// process arguments
const args = process.argv.slice(2);
if (args.length !== 3)
{
    console.log("Usage: node index.js <soundfont path> <midi path> <wav output path>");
    process.exit();
}
const sf = fs.readFileSync(args[0]);
const mid = fs.readFileSync(args[1]);
const midi = new MIDI(mid);

// calculate duration
const sampleRate = 44100;
const sampleCount = 44100 * (midi.duration + 2);

// initalize processor
const synth = new SpessaSynthProcessor(sampleRate, {
    enableEventSystem: false,
    effectsEnabled: false
});
synth.soundfontManager.reloadManager(loadSoundFont(sf));
await synth.processorInitialized;

// initialize the sequencer
const seq = new SpessaSynthSequencer(synth);
seq.loadNewSongList([midi]);
seq.loop = false;

// initialize output buffers
const outLeft = new Float32Array(sampleCount);
const outRight = new Float32Array(sampleCount);
let filledSamples = 0;
// note: buffer size is recommended to be very small, as this is the interval between modulator updates and LFO updates
const bufSize = 128;
while (filledSamples + bufSize < sampleCount)
{
    const bufLeft = new Float32Array(bufSize);
    const bufRight = new Float32Array(bufSize);
    // process sequencer
    seq.processTick();
    const arr = [bufLeft, bufRight];
    // render
    synth.renderAudio(arr, arr, arr);
    // write out
    outLeft.set(bufLeft, filledSamples);
    outRight.set(bufRight, filledSamples);
    filledSamples += bufSize;
}

// convert to wav and save
const wave = audioToWav({
    leftChannel: outLeft,
    rightChannel: outRight,
    sampleRate: sampleRate
});
fs.writeFileSync(args[2], new Buffer(wave));
process.exit();
```

You can find more examples in the `examples` folder.