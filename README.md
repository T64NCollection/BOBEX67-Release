# BOBEX67 Cringe Pedal

A high-gain guitar distortion effect inspired by the character of the DOD FX69 Grunge, with an original BOB EX-series identity. Independent project; not affiliated with DOD or DigiTech. Free-to-download release; not a circuit-verified emulation.

| Original 69 mode | Later 69B mode |
| :---: | :---: |
| <img src="Assets/CringePedal-69.webp" alt="Cringe Pedal M018 in 69 mode: Loud, Butt, Face, Cringe" width="350"> | <img src="Assets/CringePedal-69B.webp" alt="Cringe Pedal M018 in 69B mode: Loud, Low, High, Cringe" width="350"> |

*Actual M018 development screenshots showing both switch positions.*

## Download

**Version 0.1.0 (M020)** — Windows and macOS release.

| Platform | Format | Test status |
| :--- | :--- | :--- |
| Windows x64 | VST3 and standalone | Automated regression tests and manual REAPER / standalone testing passed |
| macOS Apple Silicon (macOS 15+) | Audio Unit (AUv2) | Automated tests and Apple AU validation passed; working Mac test reported |

Download **[v0.1.0](https://github.com/T64NCollection/BOBEX67-Release/releases/tag/v0.1.0)** from GitHub Releases. Choose the ZIP for your platform; separate SHA-256 checksum files are provided. Intel Macs and macOS VST3 are not included.

Start at low monitoring volume. No amp or cabinet simulation is included. Use an amp/cab simulator after the pedal if desired.

**Windows note:** Cringe is unsigned, so Windows SmartScreen or antivirus software may show a warning. Please download it from this official release page and use it at your own risk.

**Mac note:** The Audio Unit is not notarized, so macOS may show a warning or block it. See the [short Mac installation guide](MACOS_INSTALL.md).

See [Windows installation](WINDOWS_INSTALL.md). Please report reproducible bugs through [Issues](https://github.com/T64NCollection/BOBEX67-Release/issues), including OS, DAW, version, and steps to reproduce. Do not share personal recordings without permission.

## Controls

- **Loud** – output level, legacy parameter range -40 to +6 dB; calibrated internal level taper.
- **Butt / Low** – original 69 mode uses a bounded A3-inspired resonant bass network; 69B uses its calibrated low shelf (180 Hz).
- **Face / High** – original 69 shares the interacting A3 tone network; 69B uses its calibrated high shelf (2.8 kHz).
- **Cringe** (previously Scream) – pre-clipping gain, legacy parameter range 1–50; distinct gain curves in the two modes. The printed parameter values are control positions, not measurements of physical gain.
- **69/B switch** – changes circuit and the printed control labels: LOUD / BUTT / FACE / CRINGE in 69 mode, LOUD / LOW / HIGH / CRINGE in 69B mode.
- **Stomp switch** – bypass with a red status LED.

29 factory programs: 20 musical voicings (including the original 12) and nine 69B reference settings. The 20 musical voicings appear first, followed by all nine reference settings. All 29 presets are shared between both modes: selecting one retains the current 69/B switch position, and switching circuits retains the four knob positions. The reference names describe their 69B calibration origins, not a restriction on which mode can use them. Saved plugin chunks from earlier builds migrate their selected preset and retain saved parameter values. Sound can change across DSP revisions; B-mode calibration is deliberately preserved from M016 onward. Listening tests and further independent references will guide tuning.

New voicings: Bedroom Practice Amp, Shoegaze Wash, Nu-Metal Bounce, Bass Dirt Box, Lo-Fi Megaphone, Industrial Clang, Amp Pusher Boost, and Maximum Cringe.

## How we modeled our Grunge tribute

Cringe started with a simple goal: bring back the unapologetically high-gain, abrasive character of the original Grunge pedal in a native guitar plugin. We didn't have a physical FX69 or FX69B on our test bench, so we took two complementary approaches:

- **Circuit research:** We studied the [March 1993 FX69 revision A3 schematic](https://www.synthxl.com/wp-content/uploads/2020/04/DOD-FX-69-Schematic.pdf) and a [later FX69B schematic redraw](https://americaspedals.net/fx69bSchematic.png). Cascaded gain stages, diode clipping, frequency-selective filtering and interacting tone controls informed our own C++ DSP.
- **Hardware-capture references:** We used nine isolated FX69B Neural Amp Modeler captures from [markswarbrick's TONE3000 reference set](https://www.tone3000.com/tones/dod-fx69b-grunge-pedal-v3-4724) as external benchmarks. With NAM Gateway in REAPER, we rendered the exact same clean guitar recording through each capture and successive versions of Cringe, without an amp or cabinet simulation. We compared waveforms, output levels, frequency spectra, saturation and quiet-note dynamics, then revised the model and repeated the tests with a Seymour Duncan JB bridge humbucker and a Wilkinson single coil.
- **Our own DSP:** Cringe is not a NAM model loader and does not embed or distribute the reference captures. It uses its own native, oversampled distortion engine and two separately tuned circuit modes.

The **69B** mode is capture-calibrated, retaining the M016 dynamics and voicing. The **69** mode has its own gain law, post-distortion resonance and circuit-derived tone network informed by the 1993 schematic. We still lack independently verified pedal-only recordings of an original FX69, so this mode is schematic-informed, not a measured reproduction. Neither mode is claimed to be a component-exact or directly hardware-verified emulation.

Automated tests passed on Windows and macOS. The Windows release was manually tested in REAPER and standalone on two Windows computers. The Apple Silicon Audio Unit passed Apple’s automated AU validation, and a working Mac test was reported.

## Help us out — for science! 🥬

If anyone out there has an original DOD FX69 Grunge (especially the non-B version) or an FX69B and would like to donate one to the project for science, we'd love to put it on the test bench! A loan or independent pedal-only recordings would also be a huge help. Direct hardware measurements would let us refine both circuit modes and check our assumptions against the real thing.

If you already own one and can make recordings, see our [reference capture protocol](REFERENCE_CAPTURE.md). No need to buy or disassemble a pedal just to help.

## Credits and development transparency

BOBEX67 Cringe Pedal was developed with substantial AI-assisted coding. The project began with Gemini and continued with ChatGPT, with AI contributing extensively to implementation, DSP research, debugging and automated testing. The project's creative direction, guitar recordings, listening tests, design decisions and manual validation were guided by its human creator.

## Third-party notices

Built with C++17 and [JUCE 8.0.12](https://github.com/juce-framework/JUCE/tree/29396c22c93392d6738e021b83196283d6e4d850). See [third-party notices](ThirdPartyNotices/README.md).
