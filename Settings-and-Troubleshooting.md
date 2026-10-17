# Settings and Troubleshooting

OpenPiano stores user preferences locally and restores them the next time the application starts. Use **Reset to Defaults** when the complete configuration should return to its original state.

## Settings reference

### Sound

- **Volume** controls the FluidSynth master level.
- **Velocity** controls computer keyboard and mouse note attacks.
- **Transpose** changes computer keyboard and MIDI controller pitch.
- **Sustain %** sets the release duration.
- **Sustain Fade** changes the transition speed of the Space sustain gate.

### Keyboard

- **61 Keys** and **88 Keys** select the visible and playable note range.
- **Hold Space for sustain** chooses whether Space enables or disables sustain while held.
- **Keyboard key labels** displays the active input mapping.
- **Note labels** displays note names.
- **Change Keybinds** opens focused key assignment mode.
- **Change Layout** switches between fixed QWERTY and the current Windows keyboard layout.

### Interface

- **UI Size** scales the application from 75 to 200 percent.
- **Piano Style** selects Premium, Classic, or Effects presentation.
- **Key backlight fade** changes how quickly pressed key highlights disappear.
- **Key Colors** customizes normal and pressed white and black keys.
- **Automatic Update** enables or disables startup update checks.
- **Check for Updates now** performs a requested check immediately.

Theme, statistics visibility, Controls panel state, selected instrument, bank, preset, MIDI input, window position, mappings, and the settings above are retained locally.

## Local files and network access

The main settings file is:

```text
%LOCALAPPDATA%\OpenPiano\OpenPiano_config.json
```

Custom SoundFonts are discovered in:

```text
%LOCALAPPDATA%\OpenPiano\soundfonts
```

Playing, synthesizer output, MIDI input, settings, and recording remain on the computer. OpenPiano has no account or telemetry workflow. Network access is used for enabled or requested update operations, the optional Steinway D-274 Hi-Fi SoundFont download, and links that the user chooses to open.

The standalone app uses these same settings and SoundFont folders. Moving its executable does not move that data. Recordings are saved to the destination you choose.

## Common questions

### Why is there no sound?

Confirm that Windows audio output works, raise OpenPiano's Volume control, select the built in default instrument, and try **All Notes OFF** before playing again. If the application reports that FluidSynth or its audio driver could not start, reinstall from an official package or verify the source environment dependencies.

### Why do the key labels not match my keyboard language?

Open **Settings > Keyboard > Change Layout**. Select **Current Keyboard Layout** to follow the active Windows layout, or **QWERTY Layout** to keep the standard QWERTY pattern.

### Why does my sustain pedal not affect OpenPiano?

OpenPiano supports MIDI sustain-pedal messages (CC64). Select the correct **MIDI In** device and confirm that the controller sends CC64 on its MIDI input. After a pedal message arrives, hardware sustain replaces the automatic Sustain % release. If notes remain sounding, use **All Notes OFF**. Other continuous controllers are not generally supported.

### Why does Windows display a security warning?

Windows SmartScreen can warn about a newer or unsigned build that has not accumulated reputation. Download OpenPiano only from the [official project page](https://www.justagwas.com/projects/openpiano/download), [GitHub Releases](https://github.com/Justagwas/OpenPiano/releases), or the project's [SourceForge page](https://sourceforge.net/projects/openpiano/). Release specific scan information is published on the official download page.

### Does OpenPiano work offline?

Yes. Playing, MIDI input, SoundFont playback, settings, and recording work without an internet connection after the required application files and desired SoundFonts are present. Automatic update checks can be disabled in Settings.

### Where should bugs and feature requests go?

Use [GitHub Issues](https://github.com/Justagwas/OpenPiano/issues). Include the OpenPiano version, Windows version, input method, selected SoundFont, and steps that reproduce the behavior.

## Resetting the configuration manually

Close OpenPiano, then rename or remove `OpenPiano_config.json` from the local application data folder. OpenPiano creates default settings the next time it starts. Custom SoundFont files in the adjacent `soundfonts` folder are separate and are not removed by resetting the configuration.

[Back to Home](Home)
