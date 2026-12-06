# Space Rangers HD Android port research

Date: 2026-12-06

## Question

Is there a real Android port of Space Rangers HD that could be relevant as a platform reference for Children of Eltan?

## Finding

**Yes.** The public `pakompom/SpaceRangersHD_FPC` project publishes an Android ARM64 build. Its README identifies Android ARM64 (Android 8.0+) as a supported platform and links downloadable builds. The project is described as an experimental Free Pascal port based on the recovered Delphi source of Space Rangers HD: A War Apart.

This is a port of the **HD game**, not an Android port of the Children of Eltan mod itself. Compatibility of the mod's package, scripts, data and launcher workflow with this port has not been tested by this repository.

## Related projects

1. **SpaceRangersHD_decomp** — independent recovery of the game's Delphi source. The project states that the recovered source builds a `Rangers.exe` that is byte-for-byte identical to the target executable. It is a decompilation/reconstruction project, not the Android application.
   - Repository: https://github.com/pakompom/SpaceRangersHD_decomp
   - The README identifies the project as unofficial and not affiliated with the game's developer or publisher.

2. **SpaceRangersHD_FPC** — experimental Free Pascal port based on the recovered source, with platform-specific adapters.
   - Repository: https://github.com/pakompom/SpaceRangersHD_FPC
   - README lists Android ARM64 (8.0+) and documents an Android platform layer under `platform/android/`.
   - The port requires the user to provide their own game data.

3. **okgf** — portable C reimplementation of the game's `okgf.dll`, used as a graphics/resource compatibility component by the port.
   - Repository: https://github.com/pakompom/okgf

4. **matrixgame-bgfx** — modified MatrixGame planetary-battle engine project. Its repository currently describes Windows and Linux support; it does not establish Android planetary-battle support.
   - Repository: https://github.com/giantplaceholder/matrixgame-bgfx

## Android build observed

Latest GitHub release returned by the repository's Releases API at the time of this note:

- Release: `build-20261015-163828-1d1835a1e6b3`
- Published: 2026-10-15 16:44 UTC
- Asset: `SpaceRangersHD-Android-arm64.apk`
- Asset size: 5,383,985 bytes
- SHA-256: `dae57c4e2640ebee346a0f86244bbeda61078000d4ef273990f04ca52c31214d`
- Download: https://github.com/pakompom/SpaceRangersHD_FPC/releases/download/build-20261015-163828-1d1835a1e6b3/SpaceRangersHD-Android-arm64.apk
- Release page: https://github.com/pakompom/SpaceRangersHD_FPC/releases/tag/build-20261015-163828-1d1835a1e6b3

The release history also includes an Android-specific keyboard fix in build `f80d40053922` (2026-10-15).

## Known limitations stated by the port

- Some Android screens and controls remain rough or out of place because the original interface uses fixed desktop layouts and bitmap artwork; touchscreen adaptation is still in progress.
- The robot/planetary battle engine is not integrated. Planetary battles automatically count as victories and grant the normal rewards.
- The port requires the user's own game data. The APK should not be treated as a self-contained copy of the commercial game.

## Relevance to Children of Eltan

- Record this as a **possible secondary runtime/platform reference**, not as a change to the canonical product.
- The canonical product remains the Space Rangers 2 / Space Rangers HD mod. The project's primary release remains an installable mod package, not an APK or standalone game port.
- Do not assume that a mod package which works in the original Windows game will work unchanged in the FPC Android port. Validate actual mod loading, resource paths, save behavior, UI/input constraints and any platform-specific hooks before claiming compatibility.
- Do not make Android support a release blocker for the main mod until the team explicitly adopts Android as a supported target.

## Next verification tasks

1. Install the published APK on an ARM64 Android 8.0+ device and verify first launch with legally obtained game data.
2. Record the exact game-data import procedure and the FPC build/release used.
3. Test whether a minimal, legally distributable Children of Eltan test module loads in the port. Do not copy proprietary game files into this repository.
4. Exercise touch controls, dialogs, saves/loads, resource paths and performance.
5. Keep planetary battles marked unsupported until a real battle-engine integration is demonstrated.

## Evidence and provenance

- FPC README and platform list: https://github.com/pakompom/SpaceRangersHD_FPC
- FPC releases: https://github.com/pakompom/SpaceRangersHD_FPC/releases
- Decompilation README: https://github.com/pakompom/SpaceRangersHD_decomp
- OKGF implementation: https://github.com/pakompom/okgf
- MatrixGame BGFX project: https://github.com/giantplaceholder/matrixgame-bgfx

This note records public project documentation and release metadata only. No game executable, proprietary source asset, or game data is copied into this repository.


## Combined-port architecture hypothesis

The projects above suggest a plausible route toward a more complete cross-platform Space Rangers HD runtime by combining their responsibilities. This is an **integration hypothesis**, not a claim that a finished unified port already exists.

| Component | Intended responsibility | Current evidence / caveat |
|---|---|---|
| `SpaceRangersHD_decomp` | Recovered Delphi game source and behavioral reference | The project reports a byte-identical rebuilt Windows executable; this does not itself provide Android support. |
| `SpaceRangersHD_FPC` | Cross-platform game runtime and platform adapters | Android ARM64 build exists; mod compatibility and full feature parity remain unverified. |
| `okgf` | Portable replacement for the legacy `okgf.dll` graphics/resource layer | Used by the FPC port; integration and rendering behavior must be tested per target. |
| `matrixgame-bgfx` | Modernized planetary/robot battle renderer and engine path | Current documented targets are Windows/Linux; Android support is not established. |
| `spacerangershd-fpc-fixes` | Integration bridge/fixes expected by the MatrixGame BGFX path | Treat as a specific integration dependency to inspect and pin to a tested revision, not as proof of a completed merge. |

### What “combine them” means

A working port would require more than placing repositories side by side. The team would need to:

1. Select and pin compatible revisions of the recovered game source, FPC runtime, OKGF layer, MatrixGame BGFX engine and its FPC integration fixes.
2. Define stable interfaces between the game runtime, graphics/resource layer, platform adapters and planetary-battle subsystem.
3. Build and test each target separately. A Windows/Linux battle-engine build does not imply an Android build.
4. Verify gameplay parity: launch, galaxy map, quests/events, dialogs, equipment, saves/loads, space combat and planetary/robot battles.
5. Test the Children of Eltan mod as a separate compatibility layer, including its data package, resource paths, scripts/hooks and save behavior. Do not assume compatibility from the base game launching.

### Current conclusion

The combined project set is a credible **technical foundation and roadmap candidate** for a fuller Space Rangers HD port. The Android FPC build demonstrates that the game runtime has reached Android ARM64, while the separate MatrixGame BGFX work addresses a major missing gameplay subsystem on its currently documented desktop targets.

It is therefore reasonable to investigate a unified port, but it is premature to label the combination a complete, working Android port of KR2 or Children of Eltan. In particular, planetary battles on Android, end-to-end integration, and Children of Eltan mod compatibility remain unverified. The mod-first release strategy in the project constitution and roadmap remains unchanged.

### Follow-up engineering tasks

- Create a dependency/revision matrix for all repositories, including the exact FPC fixes branch/commit required by MatrixGame BGFX.
- Build a reproducible desktop integration first, then assess what must change to compile and run the battle subsystem on Android ARM64.
- Add a small, legally distributable integration test module for Children of Eltan and verify it against the original supported game environment before testing the FPC port.
- Track Android battle-engine support and mod compatibility as explicit experiments, not assumed capabilities.
