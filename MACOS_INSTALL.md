# BOBEX67 Cringe Pedal — Mac installation

Requires an Apple Silicon Mac (M1 or later), macOS 15 or later, and a DAW that supports Audio Units. This download contains the AUv2 plug-in.

1. Close your DAW, then extract the ZIP on your Mac.
2. In Finder, choose Go > Go to Folder and enter:
   ~/Library/Audio/Plug-Ins/Components/
   Create the Components folder if needed.
3. Copy the entire BOBEX67 Cringe Pedal.component into that folder.
4. Reopen your DAW and find BOBEX67 Cringe Pedal in its Audio Units effects. If necessary, use the DAW's normal plug-in rescan.

## macOS note

This build is ad-hoc signed and not notarized, so macOS may show a warning or block it. If offered, System Settings > Privacy & Security > Open Anyway may allow it.

Audio Units do not always offer Open Anyway. If your Mac blocks the plug-in, you trust this official download, and you want to allow this copy, you can open Terminal and run:

    xattr -dr com.apple.quarantine "$HOME/Library/Audio/Plug-Ins/Components/BOBEX67 Cringe Pedal.component"

This removes macOS's quarantine attribute only from this component; it bypasses that check for this copy and does not verify its safety. Close and reopen the DAW afterward. If it still doesn't load, please report the exact warning, macOS version, and DAW.

Start with monitoring volume low. Use at your own risk.
