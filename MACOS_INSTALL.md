# BOBEX67 Cringe Pedal — macOS Apple Silicon AU

Version 0.1.0 RC1 (M020). Native arm64 AUv2 effect, built on macOS 15.
All four automated regression suites and Apple's Audio Unit validator passed.
Independent Mac DAW testing is pending. Intel Macs, macOS VST3 and standalone
are not included. This candidate is ad-hoc signed and not notarized.

1. Confirm your Mac uses Apple Silicon and your DAW supports AUv2 effects.
2. Close your DAW. Extract the downloaded archive on the Mac. If it contains
   an inner component ZIP, extract that ZIP on the Mac as well.
3. Copy the entire `BOBEX67 Cringe Pedal.component` bundle into
   `~/Library/Audio/Plug-Ins/Components/` (Finder > Go > Go to Folder).
   Create the directory if necessary. Keep the bundle intact and avoid
   duplicate copies in scanned directories.
4. Relaunch the DAW, rescan Audio Units if required, and insert the effect
   on an audio track. Start at low monitoring volume.
5. If macOS security prevents loading, report the exact warning. Do not
   disable system-wide security features.

Test both circuit modes, all four controls, bypass, presets, sample rates,
mono/stereo input and session save/reload. Please include Mac model, macOS
version and DAW/version in any bug report. A successful automated validation
does not guarantee compatibility with every host. To uninstall, close the
DAW and remove only this component bundle from your Components folder.

See the main README for the model's known limitations.
