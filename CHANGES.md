# CL0N3 changes

## Unreleased

## 1.5
- Windows: the open window needs less CPU, at rest and while something moves. It looks the same as before. <!-- no-announce -->
- Windows: dragging the window's corner only stretches the picture, and it is drawn sharp again the moment you stop. <!-- no-announce -->

## 1.4
- New: INPUT picks the interface input your synth is plugged into, right in the app (stereo pair or a single mono input, plus the audio device settings). As a plugin it shows that the track's input is used.
- The input meter says NO SIGNAL when nothing comes in, and the hint below tells you where to look (on a Mac also the microphone permission).

## 1.3.1
- New: a small Ko-fi button above TEST NOTE. <!-- no-announce -->

## 1.3.0
- New format: Korg KMP/KSF (Kronos, Nautilus, Triton, M3): one mono 16-bit sample per note with its loop, and the keyboard map, in the folder layout the Kronos saves itself.

## 1.2.0
<!-- no-announce -->

- **New look:** dark glass panels with glowing edges and lit dot-matrix headings, the same style as the other SWTD AUDIO tools.

## 1.1.0
- New format: Bitwig multisample - every layer and round robin with its loop in one .multisample file, ready to drag onto a track in Bitwig Studio

## 1.0.0
- Plays every note of your synth in up to 8 velocity layers and 4 round robins, records it and cuts it by itself: latency gone, tail ends in the noise, fade-out.
- Seamless sustain loops with crossfade, so held notes last as long as you like.
- Builds SFZ, Decent Sampler (with attack, release, tone and reverb knobs), MPC keygroup programs and Digitakt one-shots.
- Keep dynamics or normalise every sample; the synth's own release time goes into the instrument.
- Notes go straight to a MIDI port, or out of the plugin into your DAW; bank select and program change before sampling.
- Takes the port, channel and program from BR41NROD's rig and current song.
- Stop any time and go on later; add layers or notes without recording the rest again; record single notes again with a right-click.
- Shows every take (recorded, silent, clipped, looped) and its waveform with loop and note-off.
