# NPN Exports
This is a (non-exhaustive) list of exports in the NPM package

> [!TIP]
> I suggest using enums from this library (if they fit your needs) instead of coding in raw numbers in your program
> as this ensures that if something gets updated, your program won't break.

### Synthesizer and Sequencer
**TODO**

### SoundFont
- BasicSoundBank - represents a sound bank file. (be it DLS or SF2)
- BasicSample - represents a sample. (be it DLS or SF2)
- BasicInstrumentZone - represents an instrument zone in a sound bank.
- BasicInstrument - represents an instrument (layer two) in a sound bank.
- BasicPreset - represents a preset (top layer) in a sound bank.
- BasicPresetZone - represents a preset zone in a sound bank.
- Generator - represents an SF2 generator.
- Modulator - represents an SF2 modulator.
- loadSoundFont - the main function for loading a sound bank.
- modulatorSouces - an enum for modulator sources as defined in SF2 specification.

### MIDI
- MIDI - the MIDI file parser.
- BasicMIDI - the base class for MIDI sequences.
- MIDIBuilder - the MIDI file builder.
- MIDIMessage - represents a single MIDI/meta/sysEx event.
- RMIDINFOChunks - an enum for RMIDI info chunk data.

### Others
- IndexedByteArray - an Uint8Array with an internal counter called `currentIndex`. Extensively used in the library.
- audioBufferToWav - a function that converts audio buffer to a WAV file.
- SpessaSynthLogging - a function to control log output of the library.
- midiControllers - an enum for all MIDI controllers.
- messageTypes - an enum for all the MIDI event status bytes.