# NETHUWA FF OPTIMIZER — SwiftUI source

A safe companion app concept for iPhone SE (2nd generation).

## Included
- Crimson/black SwiftUI interface
- Sensitivity sliders (0–200) saved with AppStorage
- Fire-button size preference
- Local drag-target practice screen with a score counter
- iPhone performance and heat-management guide

## Important limitations
This app does not connect to Free Fire internals, inject code, edit game files,
provide regedit, create aimlock, force headshots/red damage, or unlock unsupported
frame rates. The trainer is a standalone practice screen. The sensitivity values
are suggestions that you must enter manually in the game's own settings.

## Build in Xcode
1. On a Mac, open Xcode and create a new iOS App project named `NethuwaFFOptimizer`.
2. Select Swift and SwiftUI for the interface.
3. Set the deployment target to iOS 16.0 or later.
4. Replace the generated app entry file and `ContentView.swift` with the source in
   `NethuwaFFOptimizerApp.swift` (the complete source is in that file).
5. Select an iPhone simulator or your own iPhone SE (2nd generation), then Build.
6. To install on a physical iPhone, sign the app with your own Apple ID / development
   team in Xcode. An IPA export requires valid signing and provisioning.

This ZIP contains source code, not a pre-signed IPA. Building/signing requires Xcode
on macOS and an Apple developer signing identity.
