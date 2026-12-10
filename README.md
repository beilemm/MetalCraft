# MetalCraft iOS

Experimental iOS port of [Im-Fran/MetalCraft](https://github.com/Im-Fran/MetalCraft), a Fabric mod that replaces Minecraft's OpenGL renderer with a native Metal backend.

> **Status: experimental.** It renders and is playable on an A17 Pro iPhone, but memory use is still being worked on. Expect rough edges and crashes.

## What this fork changes

- **iOS native layer.** `metalcraft.mm` builds for iOS (UIKit instead of Cocoa) as well as macOS.
- **Window handling.** On iOS the GLFW handle is ignored. The Metal layer is added to the key window, directly above the launcher's `GameSurfaceView` and below its controls and HUD.
- **CI build.** `codemagic.yaml` builds `libmetalcraft.dylib` for iOS arm64 and packs it into `metalcraft-ios.jar`.
- **Memory fixes and diagnostics.** Every JNI entry point runs inside an `@autoreleasepool` (the game's render thread on iOS has no run loop to drain it), and `UploadRing` returns spare chunks to the system. The log prints `[MetalCraft] mem ...` lines.

## Requirements

- iPhone or iPad with an Apple GPU, iOS 16 or newer
- A launcher that can run Minecraft Java Edition on iOS and load Fabric mods
- Minecraft **1.21.11**, Fabric Loader **0.19.5+**, Fabric API, and Sodium (the version the upstream mod targets)
- Java 21

## Install

1. Run the Codemagic workflow `metalcraft-ios-dylib` (see below) and download `metalcraft-ios.jar` from the artifacts.
2. Put it in the `mods` folder of your 1.21.11 Fabric instance, next to Fabric API and Sodium.
3. Launch the game. In `latest.log` you should see `MetalCraft native loaded` and `placed above launcher game layer`.

## Build

The build runs on Codemagic (macOS machine with Xcode):

1. Fork this repo and add it as an application in Codemagic, with `codemagic.yaml` as the configuration.
2. Start a build of branch `dev` with workflow `metalcraft-ios-dylib`.
3. It generates the JNI header, compiles the dylib with `xcrun --sdk iphoneos clang++`, runs `./gradlew remapJar -x buildNative -x test`, and writes the dylib into the jar.
4. Artifacts: `build/ios/metalcraft-ios.jar` and `build/native/libmetalcraft.dylib`.

The existing Gradle task `buildNative` is macOS-only and is skipped in this workflow.

## Known issues

- **Memory.** Earlier builds let Metal memory grow into the gigabytes until Sodium failed with `OutOfMemoryError`. The autorelease pool change targets this but is not yet confirmed to fix it. Watch the `[MetalCraft] mem metalAlloc=... appAvail=...` lines in the log.
- **Launcher-specific layer placement.** It looks for a view class named `GameSurfaceView`. With other launchers it falls back to a full-screen layer that has pixel contents, and otherwise to the top of the window, which may hide on-screen controls.
- **Mojang logo.** The log shows `Couldn't find shader source for pipeline minecraft:pipeline/mojang_logo`. It only affects the startup logo.
- **Shader translation natives.** `lwjgl-shaderc` and `lwjgl-spvc` in the jar are macOS arm64 builds. Whether they work on iOS depends on the launcher and is untested here.
- Rendering in the Nether or End, with resource packs, and with other rendering mods is untested (as upstream).

## Reporting bugs

Send the game's `latest.log` (not the launcher startup log). Useful lines start with `[MetalCraft]`, including the `layer` tree dump printed at frame 120.

## Credits and license

All Metal rendering code is from [Im-Fran/MetalCraft](https://github.com/Im-Fran/MetalCraft). This fork only adds the iOS port and build setup. Licensed under **GPL-3.0**, see `LICENSE`. Not affiliated with Mojang, Microsoft, or Apple.
