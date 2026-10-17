# SoundFonts and MIDI

OpenPiano uses FluidSynth to turn note events into audio. A SoundFont supplies the instrument samples and program definitions used by the synthesizer.

## Selecting an instrument

Open **Controls** and use the three related selectors:

1. **Instrument** selects a SoundFont file.
2. **Bank** selects an available SoundFont bank.
3. **Preset** selects a program within that bank.

Bank and preset lists are read from the selected SoundFont. A file can contain one piano program, many instrument programs, or nonstandard bank assignments, so the available choices differ between files.

OpenPiano includes Default and Grand Piano SoundFonts, marked **OpenPiano Built-in** in the Instrument list. No additional sound download is required to begin.

For the optional Steinway D-274 Hi-Fi piano, open **Settings** and select **Download Hi-Fi D-274 Piano (~400 MB)**. The download is about 396 MB and is verified before import. When installed, select **Steinway D-274 Hi-Fi [OpenPiano External]** in the Instrument list. It appears directly below Grand Piano.

## Adding custom SoundFonts

OpenPiano supports `.sf2` and `.sf3` files. Place custom files in:

```text
%LOCALAPPDATA%\OpenPiano\soundfonts
```

Restart OpenPiano after adding or removing files. The Instrument selector is assembled when SoundFonts are discovered, and custom files are listed alongside built in instruments.

Changing the selected SoundFont, bank, or preset affects live playback and subsequent WAV rendering. It does not rewrite a MIDI recording because MIDI stores note events rather than instrument samples.

## Connecting a MIDI controller

1. Connect and power on the MIDI device before opening its selector.
2. Open **Controls**.
3. Open **MIDI In** to refresh the available Windows MIDI inputs.
4. Select the desired device.
5. Play a note and confirm that the corresponding piano key highlights.

OpenPiano preserves the note velocity sent by the controller. The application transpose setting is applied to incoming MIDI notes, within the selected 61 or 88 key range.

### MIDI input scope

MIDI input processes note on/off and sustain-pedal messages (CC64), as well as Reset All Controllers (CC121), All Notes Off (CC123), and All Sound Off (CC120). Other controller messages are not passed through as a general MIDI control interface.

Once a hardware sustain-pedal message is received, the pedal controls sustain instead of the automatic **Sustain %** release. With **Hold Space for sustain** enabled, Space can also hold sustain. See [Playing OpenPiano](Playing-OpenPiano#space-sustain-modes).

## If no MIDI device appears

- Open the MIDI selector again to refresh it.
- Confirm that Windows recognizes the device.
- Close other software that may have exclusive control of the same MIDI port.
- Disconnect and reconnect the controller, then reopen the selector.
- Restart OpenPiano if the device was connected after startup and does not appear after refresh.

## If a SoundFont is silent or incomplete

- Confirm that the file ends in `.sf2` or `.sf3` and is stored in the user SoundFont folder.
- Restart OpenPiano after adding the file.
- Try another bank and preset. Program 0 is not guaranteed to exist in every SoundFont.
- Return to the built in default instrument to determine whether the problem belongs to the custom file.
- Use **All Notes OFF** after changing instruments if a previous note remains active.

[Back to Home](Home)

