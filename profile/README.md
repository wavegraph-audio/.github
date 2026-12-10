# WaveGraph

WaveGraph is a collection of open-source music apps, instruments and audio tools
written in Rust. Its Pure Data-inspired patch language connects synths, drum
machines, mixers and effects. The DSP engine runs those patches on desktop
computers and embedded music hardware.

[DSP engine][dsp] · [WaveGraph Language reference][wgl] · [Instrument crates][instruments] · [Source code][source]

## [WG-338][wg338]

WG-338 puts two 303 bass lines, an 808 and a 909 in one ReBirth-inspired desktop
rack. Program accents and slides on the bass lines, build a beat on the drum
grids, and queue a new pattern for any instrument on the next bar.

[Download WG-338][wg338-releases]

![WG-338 playing a pattern with both silver 303s, the 808 and 909 step grids, and the master effects in view.](screenshots/wg-338.png)

## [WaveGraph DJ][dj]

Load two tracks from your music library and line up their kicks on the stacked
waveforms. Each deck has key lock and beat-synced effects. Mix with the on-screen
crossfader or plug in a Hercules DJControl Mix Ultra over USB.

![WaveGraph DJ mixing Acid Groove and Rhythm Dub at 122 BPM, with both waveforms aligned to a common playhead above the track library.](screenshots/wavegraph-dj.png)

## [WaveGraph FM-1][fm1]

WaveGraph turns the M-VAVE FM-1 into a four-channel groovebox. Its factory rack
pairs two 303s with 808 and 909 drums. Swap any channel for a sampler, a wavetable
synth or an M1-style organ, then record a pattern from the panel keys.

[Play the browser emulator][fm1-play] · [Install on an FM-1][fm1-install]

![The FM-1 emulator playing the TB-303 Pump Panel preset, with D3 lit on the keyboard and its waveform on the oscilloscope.](screenshots/wavegraph-fm1.png)

## [WaveGraph VIBEFM][vibefm]

WaveGraph 303 is a monophonic bass synth for VIBE FM. Overlapping notes slide,
and higher velocities add an accent. Four encoders shape the sound above
a live oscilloscope. Enable pitch CV and gate to play an external analog synth
from the same keys.

[Build the Wasm instrument][vibe-build] · [Open the VIBE FM Playground][vibe-play]

![The VIBE FM display with cutoff, resonance, envelope modulation and decay above the waveform of a held G2. Pitch CV and gate are enabled.](screenshots/wavegraph-vibefm.png)

## [WaveGraph CLI][host]

Run `wavegraph` to hear the bundled 3389 rack, or pass it a `.wg` file to play
your own patch. On Unix, the `wr` client can inspect the running graph,
play notes and change instrument settings from a second terminal.

[Explore the wr client][wr] · [Embed the host in Ruby][ruby]

![A terminal showing a .wg patch that mixes a 303 and a 909. The wavegraph --check command reports two native nodes.](screenshots/wavegraph-cli.png)

[dsp]: https://github.com/wavegraph-audio/wavegraph/tree/main/wavegraph-dsp
[wgl]: https://github.com/wavegraph-audio/wavegraph/blob/main/wavegraph-compiler/README.md#language
[instruments]: https://github.com/wavegraph-audio/wavegraph/tree/main/instruments
[source]: https://github.com/wavegraph-audio/wavegraph
[wg338]: https://github.com/wavegraph-audio/wavegraph/tree/main/wg338
[wg338-releases]: https://github.com/wavegraph-audio/wavegraph/releases?q=WG-338
[dj]: https://github.com/wavegraph-audio/wavegraph/tree/main/wavegraph-dj
[fm1]: https://github.com/wavegraph-audio/wavegraph/tree/main/wavegraph-fm1
[fm1-play]: https://wavegraph.org/fm1/
[fm1-install]: https://thefirmwarehub.com/firmware/wavegraphfm1/
[vibefm]: https://github.com/wavegraph-audio/wavegraph/tree/main/wavegraph-vibefm
[vibe-build]: https://github.com/wavegraph-audio/wavegraph/blob/main/wavegraph-vibefm/README.md#build
[vibe-play]: https://play.thefirmwarehub.com/
[host]: https://github.com/wavegraph-audio/wavegraph/tree/main/wavegraph
[wr]: https://github.com/wavegraph-audio/wavegraph/tree/main/wavegraph-remote
[ruby]: https://github.com/wavegraph-audio/wavegraph/tree/main/wavegraph-ruby
