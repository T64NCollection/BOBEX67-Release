# BOBEX67 Cringe Pedal — Windows x64

BOBEX67 is a high-gain
distortion effect inspired by two DOD Grunge pedal variants. Independent,
not affiliated with DOD or DigiTech. It is not a directly hardware-verified
emulation. See BUILD_INFO.txt in the download for the exact tested milestone.

## Requirements

- Windows x64 and, for the plug-in, a 64-bit VST3-capable DAW.
- Microsoft Visual C++ v14 x64 Redistributable (if not already installed).
  Get it directly from Microsoft:
  https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/
- An appropriate audio interface and guitar input for live playing.
  Start monitoring at low volume.

The Windows archive does not include 32-bit or native ARM binaries, amp/cab
simulation, a runtime installer, third-party NAM captures, or personal guitar
recordings. The test platform is Windows x64; other hosts have not been independently
verified. Binaries are not digitally signed. Windows SmartScreen or antivirus
software may show a warning because the publisher signature cannot be verified.
Download from the official project release page and use your own judgment;
you install and run this software at your own risk.

## VST3 installation

1. Close the DAW and extract the entire ZIP to a normal folder.
2. Copy the complete `VST3/BOBEX67 Cringe Pedal.vst3` **folder** into
   `C:\Program Files\Common Files\VST3\`, or your host's configured
   VST3 scan directory. The system-wide directory may require administrator
   permission. Keep Contents and its two subdirectories intact.
3. Avoid installing a second copy of the same plug-in in another scanned
   directory. For upgrades, back up the previous bundle outside all scan
   paths and replace it only with the DAW closed.
4. Launch the DAW and insert BOBEX67 Cringe Pedal (vendor BOB) as an audio
   effect, before an amp/cab simulator if desired. If it does not appear, use
   your DAW’s normal scan for new or updated plug-ins. A full cache clear is
   not normally needed and may trigger a lengthy scan of other plug-ins.
5. Check the footer against BUILD_INFO.txt. Start with low Loud and low
   monitoring volume. Save your test session before changing versions.

Windows VST3 location reference:
https://steinbergmedia.github.io/vst3_dev_portal/pages/Technical%2BDocumentation/Locations%2BFormat/Plugin%2BLocations.html

## Standalone

Run `Standalone/BOBEX67 Cringe Pedal.exe` from the extracted folder.
Choose the audio interface, guitar input, output, sample rate and buffer size
in the Options dialog. If input is muted for feedback protection, unmute
only after checking routing and monitoring level. Avoid direct monitoring
if you want to hear the processed signal alone. No DAW installation needed.

## Controls

LOUD sets output level, BUTT/LOW and FACE/HIGH shape tone, and CRINGE sets
distortion. The chrome 69/B switch selects the circuit model; the treadle
engages or bypasses the effect and the LED shows its state. All 29 factory
programs work in either circuit; changing a program retains the current
mode, and changing the mode retains knob positions. The DAW exposes the
factory programs; standalone has its own preset selector. REF programs
retain their original 69B calibration names. State restoration retains
the selected mode and values.

There is no output brickwall limiter. Extreme tone boosts with Loud at
maximum can exceed 0 dBFS in the floating-point path: lower Loud or the
following gain stage before monitoring or fixed-point export. Distortion
inside the model is intentional.

## Verify or remove

SHA256SUMS.txt lists the packaged files and their hashes. Compare with
Get-FileHash in PowerShell or sha256sum -c on systems providing that tool.
The SHA-256 of the entire ZIP is supplied separately.

To remove, close the DAW and standalone, remove only this plug-in's copied
bundle from your scan location, and remove the extracted standalone folder.
Do not delete unrelated plug-ins or DAW projects.

## Release status

Version 0.1.0 (M020) passed automated tests, manual REAPER and standalone checks, and user installation and REAPER checks on two Windows computers.
