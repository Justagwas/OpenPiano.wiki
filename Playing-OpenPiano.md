# Playing OpenPiano

OpenPiano accepts computer keyboard, mouse, and MIDI input in the same session. Pressed notes are highlighted on the visual keyboard and can be recorded without changing input modes.

## Input methods

| Input | Pitch behavior | Velocity |
| --- | --- | --- |
| Computer keyboard | Uses the visible key mapping, then applies transpose | Uses the **Velocity** setting |
| Mouse | Plays the displayed piano key directly, including while dragging between keys | Uses the **Velocity** setting |
| MIDI controller | Uses incoming MIDI note messages, then applies transpose | Preserves the velocity sent by the controller |

MIDI input supports note on/off messages and sustain-pedal messages (CC64). It also handles Reset All Controllers (CC121), All Notes Off (CC123), and All Sound Off (CC120). This is not general support for every MIDI controller message.

## Keyboard ranges

- **61 Keys** spans MIDI notes 36 through 96, from C2 through C7.
- **88 Keys** spans MIDI notes 21 through 108, from A0 through C8.

The larger range uses additional modifier combinations for notes that cannot fit on unmodified letter and number keys. The labels printed on the piano show the active mapping.

### Keyboard layout choice

On first use, OpenPiano offers two mapping modes:

- **QWERTY Layout** keeps the note pattern attached to standard QWERTY characters.
- **Current Keyboard Layout** follows the characters produced by the active Windows keyboard language.

The choice affects computer keyboard bindings only. It can be changed later with **Settings > Keyboard > Change Layout**. Existing custom bindings are translated where a corresponding key can be identified.

## Editing keybinds

1. Open **Settings** and select **Change Keybinds**.
2. Select the piano key that should receive a different binding.
3. Press the desired keyboard or supported mouse button combination.
4. Continue selecting notes and assigning bindings as needed.
5. Use **Ctrl+Z** to undo the most recent assignment.
6. Select **Save** to apply the edited mapping or **Discard** to restore the previous mapping.

Mappings are stored across the complete 88 note range. The currently displayed range can be edited, so select **88 Keys** when the outer notes also need new bindings. The relevant portion of the saved mapping is used when switching between the 61 and 88 key views.

## Sound controls

| Control | Effect |
| --- | --- |
| **Volume** | Sets the master output level from 0 to 200 percent; 100 percent is the normal level and higher values add gain |
| **Velocity** | Sets attack strength from 1 to 127 for computer keyboard and mouse input |
| **Transpose** | Shifts computer keyboard and MIDI input by up to 21 semitones in either direction, limited to the active piano range |
| **Sustain %** | Controls how long released notes remain active; 0 disables sustain and 100 sustains until explicitly released |
| **Sustain Fade** | Controls how gradually the Space sustain gate opens or closes |

### Space sustain modes

By default, sustain follows the selected percentage and holding **Space** temporarily turns it off. Enable **Hold Space for sustain** to reverse this behavior: sustain remains off until Space is held.

Values between 1 and 99 percent produce a finite release period. A value of 100 percent can keep released notes active, so use **Space**, reduce sustain, or select **All Notes OFF** when notes should stop immediately.

After a MIDI sustain-pedal message is received, the hardware pedal controls sustain instead of the automatic percentage. With **Hold Space for sustain** enabled, holding Space also holds the pedal down. **All Notes OFF** clears sounding notes when needed.

## Live statistics

The statistics bar reports the current performance state:

- **Volume** is the master output percentage.
- **Sustain** shows whether sustain is active and its effective percentage.
- **KPS** is the number of note attacks during the most recent one second window.
- **Held Keys** counts notes that still have an active input source.
- **Polyphony** counts all sounding notes, including notes continuing under sustain.
- **Transpose** is the active pitch shift in semitones.

The statistics bar can be hidden without changing playback.

## If a note remains active

Select **All Notes OFF** in the Controls panel. This clears held and sustained notes, releases the audio engine, and resets the visual key state.

[Back to Home](Home)
