# Recording and Export

OpenPiano records performances produced inside the application. Computer keyboard, mouse, and MIDI controller notes can be captured in the same take.

## Recording a take

1. Open **Controls**.
2. Select the SoundFont, bank, and preset in **Controls**. Adjust velocity, transpose, and sustain under **Settings > Sound**.
3. Select **Start Recording**. The timer and recording indicator confirm that capture is active.
4. Play the performance.
5. Select **Stop Recording**.
6. Select **Save recording** and choose a destination and supported format.

Starting a recording while notes are already active adds those sounding notes at the beginning of the take. Stopping closes active notes at the end of the take so the saved performance does not contain unresolved note events.

Starting a new recording replaces the unsaved in memory take. Save the current take before beginning another one if it should be retained.

## What is recorded

The recorder stores note pitch, onset, release, velocity, and sustain/panic events used by the performance. This means:

- computer keyboard notes use the configured velocity and transpose;
- mouse notes use the configured velocity and the visible key pitch;
- MIDI controller notes preserve incoming velocity and use the configured transpose;
- automatic sustain affects saved note durations;
- MIDI-controlled sustain is exported as pedal events (CC64), with note releases and all-sound-off events where needed;
- interface animation and key colors are not part of the recording.

## MIDI export

Choose `.mid` to create an editable Standard MIDI File. The current writer produces one MIDI track at 480 pulses per quarter note and encodes the recorded real time spacing against a 120 BPM timeline.

MIDI export contains note events, recorded sustain-pedal messages (CC64), and All Sound Off messages (CC120) where used. It does not embed the SoundFont or audio, record instrument changes, or copy arbitrary external controller messages. The software playing the MIDI supplies the instrument sound.

MIDI is the appropriate choice when the performance will be edited, orchestrated, quantized, or assigned to another virtual instrument.

## WAV export

Choose `.wav` to render the take through the SoundFont, bank, preset, and master volume selected when you export. The renderer writes stereo PCM audio at 48 kHz and allows final notes to decay. It is not a recording of the live audio stream, so changes to instruments or volume during playing are not reproduced as a sequence of sound changes.

WAV is the appropriate choice when the audible result should be shared without requiring the recipient to own the same SoundFont. A valid SoundFont must be loaded before WAV export can begin.

## MIDI and WAV compared

| Property | MIDI | WAV |
| --- | --- | --- |
| Contains | Notes, timing, velocity, and recorded sustain-pedal events | Rendered stereo audio samples |
| Editable as musical events | Yes | No |
| Depends on a SoundFont during export | No | Yes |
| Can sound different in another player | Yes | No, apart from normal playback processing |
| Typical use | Further editing and arrangement | Listening and direct sharing |

## If a recording cannot be saved

- Stop the recording before selecting **Save recording**.
- Confirm that the take contains at least one note. If it contains only an existing piano tail and MIDI export reports this, save as WAV to preserve that sound.
- For WAV, confirm that a valid SoundFont is selected.
- Choose a folder where the current Windows account can create files.
- If another application has the destination file open, close it or use a different name.

[Back to Home](Home)

