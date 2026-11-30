<div align="center">

# 🎚️ Audified U78 Saturator — Warmth & Grit Tone Shaper — Video Tool

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://narkumar10.github.io/audified-u78-saturator/)

[![pulls](https://img.shields.io/badge/Pulls-3.4K-14b8a6?style=plastic&labelColor=0d1117)]() [![release](https://img.shields.io/badge/Release-Released-2ea44f?style=plastic&labelColor=0d1117)]() [![win](https://img.shields.io/badge/Win-Windows-2dd4bf?style=plastic&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-Installer-0d9488?style=plastic&labelColor=0d1117)]()

</div>

---

Audified U78 Saturator paints vocal and instrument tracks with tube-style harmonic color, letting you push warmth, grit, and presence straight into your mix without leaving the session. It ships as a VST3, VST2, and AAX bundle paired with a host-independent wrapper, so the same saturation curve travels from a single vocal chain to a full mix bus. Think of it as an accessible coloring box for Windows DAWs — dial in the triode-style drive, shape the post-stage tone network, and keep the dry path blended to taste. The pages ahead walk through configuration paths, engine modes, shortcuts, and the fixes that keep your workflow moving.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Triode Transfer Modeling** — sculpts asymmetric tube-style clipping across three bias presets, each with its own knee character, so vocals bloom and drums bite exactly where you want them.
- **Oversampling Control** — glide between 1x, 2x, 4x and 8x internal rates; keep aliasing at bay on the grittiest settings while watching your CPU meter breathe.
- **Parallel Mix** — a linear-domain blend lets you lay the saturated signal against the dry input, from a whisper of harmonic shimmer to full-on tube soak.
- **Tone Network** — a post-stage low and high shelf pair with fixed musical corner frequencies, tuned to shape presence and weight without fiddling.
- **Auto-Gain Compensation** — normalizes perceived loudness as drive moves, so every A/B comparison stays honest and your ears never get fooled.
- **Preset Browser** — organizes factory and user presets by source type right inside the host menu, keeping your go-to vocal chain one click away.
- **Offline Batch Render** — drives preset application and file rendering from the bundled helper binary, turning long late-night coloration passes into a queue you can walk away from.
- **Metering Panel** — reads input, output and gain reduction in true peak and RMS simultaneously, giving you a visual anchor while you dial in warmth, grit and presence.

## Workflow

Start by placing an instance directly on the track you want to color: vocals, a DI guitar, a drum bus, or the full mix. Begin with a factory preset matched to the source, then let the visual feedback guide you as you shape the drive.

- **Dial the input stage first.** Push the drive control until the waveform display shows the upper and lower halves of the signal bending differently. That asymmetry is where tube character begins, and the bias presets let you shift where the bend starts.
- **Blend, don't flood.** Pull the parallel mix control back toward dry and listen for the moment the saturated path adds body without swallowing the transient. For vocals, small blends often win; for drums, a bolder blend can add snap.
- **Sculpt with the tone network.** Use the post-stage shelves to lift air or weight after the harmonics are set. Make tonal moves second so the drive decision stays honest.
- **Watch the meters, not just your ears.** The input, output, and gain-reduction readouts keep the picture clear. With auto-gain engaged, drive changes stay loudness-matched so comparisons reveal color rather than volume.
- **Choose the oversampling to fit the job.** Keep 4x as a default and reserve 8x for the mix bus, where aliasing matters most. On dense sessions, freeze finished tracks before stacking more instances.
- **Try it on a group before committing.** Parallel instances across a vocal comp or a bus can glue the parts together with shared harmonic color, then a single mix-bus instance ties the whole arrangement together.
- **Sweep with shortcuts while you listen.** Step through presets to hear variations, and bypass the plugin to check the dry signal. The contrast between wet and dry keeps the decision grounded.
- **Save what works.** Once a setting sits right, store it to the user bank and tag it by source type so the browser surfaces it next session. Clip-level snapshots travel with the host project; bank presets travel with you.

## How It Works

Think of the signal path as a short assembly line. Audio enters, meets a triode-style transfer stage, gets reshaped by a tone network, and exits with more weight and texture than it went in.

1. **Drive and bias** set how hard the tube curve leans into its nonlinear region. Lower drive keeps things linear and open; higher drive pushes the curve into asymmetric clipping that reads as grit and presence.

2. **Oversampling** runs the nonlinear math at a higher internal rate (1x through 8x), then filters back down. This keeps aliasing artifacts out of the audible range when the drive knob travels deep into saturation territory.

3. **The tone network** follows the saturation stage: a paired low and high shelf with fixed musical corners that sculpt the coloration after the harmonics are generated, not before.

4. **Auto-Gain compensation** watches output level and nudges it back toward the input reference as drive changes, so A/B listening stays honest.

5. **Parallel mix** blends the saturated path against the untouched dry signal in the linear domain, letting you keep transient snap intact on drums or dial back the color on a vocal.

A typical pass looks like this: drop the instance on a vocal or instrument track, nudge drive until the meter shows the harmonic activity you want, set oversampling to 4x, blend the mix control to taste, then audition with bypass (`Ctrl` + `B`) to confirm the saturation is doing useful work. On buses, start gentler and let the tone shelves carry more of the character.

For offline work, the bundled `u78ctl` helper applies a preset, engine mode, oversampling and mix value to source files in batch, so a whole folder of tracks can inherit the same coloration without opening a DAW.

## FAQ

### Can I run several instances with different oversampling settings in one project?
Yes. Oversampling lives per plugin instance inside the host session, so a mix bus can sit at 8x while individual vocal tracks stay at 4x. The only shared value is the per-user default written into `plugin.cfg`, which seeds each freshly created instance.

### Does copying settings between tracks disturb the host's undo history?
No. `Ctrl` + `Shift` + `C` and `Ctrl` + `Shift` + `V` pass a parameter snapshot through the Windows clipboard, and the paste lands in the host as an ordinary parameter change. Undo behaves exactly as it would after any manual knob move.

### How does `u78ctl` treat presets saved after a batch job starts?
Every `u78ctl` invocation reloads the preset bank from disk before it runs. A preset saved in the GUI while a job waits in the queue will be picked up by the next CLI call, but jobs already in flight keep the bank they loaded at launch.

### Where should the tone network sit relative to my compressor in the chain?
The post-stage shelf pair behaves best when it directly follows saturation and precedes dynamics. Dropping a compressor ahead of U78 Saturator lets the tube curve react to an already-evened signal, which keeps grit consistent; placing the compressor after lets the saturated peaks drive it harder.

### What is the quickest way to audition engines without losing my place in the mix?
Bind `Ctrl` + `B` for a dry/wet bypass and rely on Auto-Gain to keep perceived loudness matched while you step through Clean, Warm, Classic, Aggressive and Mastering. Step presets with `]` and `[` so your eyes stay on the meter panel rather than the browser.

### Can I share a preset folder across several DAWs on the same machine?
Yes. Point `Preset Sync` at a single shared directory and every host that reads `%APPDATA%\Audified\U78Saturator\presets\` will see the same `.u78p` bank. Close all DAWs before copying files in, so nothing holds the folder open mid-write.

### Why does the meter panel show different true-peak and RMS readings after a drive change?
The two meters answer different questions: true peak catches inter-sample overshoot introduced by the triode knee, while RMS describes sustained energy. A drive increase often lifts true peak faster than RMS, which is your visual cue to trim output or lean on Auto-Gain.

### Does the ARA cache need to be rebuilt after moving a project between drives?
Only when the source audio paths change. Clear the cached analysis under `%LOCALAPPDATA%\Audified\U78Saturator\cache\waveforms\` and let the host re-scan on next open; leaving stale cache entries behind is the usual cause of misaligned waveform overlays.

### What is the most reliable way to A/B a saturated vocal against the dry take?
Duplicate the track, insert one instance per copy, and flip `Ctrl` + `B` on the wet copy while both feed the same bus. Keeping Auto-Gain on for the wet instance preserves level parity so the comparison stays honest about harmonics rather than loudness.

## License

Audified U78 Saturator is released under the MIT License — an open, permissive license that keeps the workflow transparent for every engineer who patches it into a session. In practice, that means you can drop the plugin into personal mixes, client projects, or commercial releases without asking permission first, and you can read the source, adapt the harmonic curve, or reshape the tone network to fit your own signal chain.

The license travels with the software: keep the copyright notice and the permission text intact whenever you redistribute the plugin or a modified build, whether you are sharing a custom preset pack with a collaborator or baking the saturator into a template for your studio. Attribution is appreciated but never required — the point is to keep the color flowing, not to build walls around it.

If you fork the code for your own tube stage experiments, the MIT terms carry over to your derivative: same permissions, same notice, same spirit. Modified versions do not need to be published or shared, so your private signal-chain tweaks stay private if you prefer.

The software is provided as-is, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use — so audition every render before you commit it to a master.

For the full legal text, refer to the LICENSE file shipped alongside the plugin.