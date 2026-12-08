# Persona 4 for PSP

> **Looking for Persona4 PORTABLE?** The public Alpha 1 release (v0.1.0-alpha.1, runtime b651) and the current Windows builder are available in the separate [Persona4 PORTABLE release repository](https://github.com/MeMeNT0xMoRii/persona4-portable-psp). Start with the [Alpha 1 release page](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/releases/tag/v0.1.0-alpha.1) and [installation guide](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/blob/main/docs/installation.md). Report Alpha 1 issues in the [new repository](https://github.com/MeMeNT0xMoRii/persona4-portable-psp/issues/new/choose).
>
> The development notes and b176 instructions below are historical and do not describe the current Alpha 1 builder.

## Current fork development — 21 November 2026

**Persona4-PORTABLE is still an experimental work in progress.** The fork's most recent documented test baseline is **v0.27-dev-perf06** (based on the later b249 code lineage). The next planned development candidate is **v0.27-dev-RESONANCE01**, focusing on PSP Go stability, GE/rendering safety, diagnostic logging, performance and selective 16:9 UI corrections. **RESONANCE01 has not been built, validated or released.** Hardware results from older builds should not be interpreted as measurements of this candidate.

Active fork development and QA documentation: **[dev/v0.27-perf06](https://github.com/MeMeNT0xMoRii/persona4-portable/tree/dev/v0.27-perf06)** · [current QA/status notes](https://github.com/MeMeNT0xMoRii/persona4-portable/blob/dev/v0.27-perf06/docs/qa03/README.md).

**Important:** The default-branch instructions below describe the older **b176 upstream-era source snapshot**. The linked b176 preparation download builds that upstream version, **not the current Persona4-PORTABLE fork**. For later fork code and its separate build requirements, consult the development branch. Do not treat this repository as offering a new public RESONANCE01 binary.

An experimental native PSP port of **Shin Megami Tensei: Persona 4** (PlayStation 2, USA, `SLUS_217.82`). The port combines recovered C, locally translated retail routines and PSP implementations of graphics, input, files, saves, audio and movie playback.

You must supply your own legally obtained USA disc image. Game executables, archives, music, voices, movies and generated game data are not included in the source repository.

## Windows preparation tool

Use the **source-build** preparation package: extract the entire archive, run `Prepare P4.exe`, select your original USA ISO and an output folder, then copy the resulting `P4` folder to `PSP/GAME/` on your memory card. The utility downloads the PSP compiler on the first build; no separate Python or PSPDEV setup is needed. See [the preparation guide](docs/prepare_game.md) for building the package and using it.

**Historical upstream b176 preparation package (not the current fork):** Download **P4-PSP-b176-windows-x64.zip** from the [b176 pre-release](https://github.com/dreikk91/persona4-psp/releases/tag/b176). The utility compiles EBOOT and matching data locally from your ISO and pinned upstream sources. It needs Internet access for the first upstream download, or a verified offline source ZIP. The older prebuilt-EBOOT b164 download was withdrawn.

## Build and install

- **Compile EBOOT.PBP from source:** follow [Building from source](docs/building.md), including the pinned decompilation revision and Windows PSP toolchain requirements.
- **Prepare resources and install:** the same guide covers extraction, audio/movie conversion and copying the complete installation to `PSP/GAME/P4`.
- **Windows preparation utility:** [Build and prepare](docs/prepare_game.md) describes the source-build GUI/CLI. Frozen source packages include the compiler and build EBOOT locally.

The b176 utility was checked by a clean `--build-only` build from the release package; the build tool reports when your EBOOT matches that host build. b176 profiling builds were tested on a PSP in selected scenes (see Status); the release EBOOT from the utility has not been run on a PSP yet.

The [source-build utility validation](docs/source_build_validation_b164.md) also covers the frozen Windows runtime, build caching and hidden compiler processes.

The default-branch source snapshot here is **b176**, not the later perf06 fork baseline. The source build currently targets Windows and a Windows PSPSDK toolchain. A PSP with 64 MB RAM and firmware capable of running homebrew is required; PSP-1000 support is not established.

## Historical b176 status (default branch)

The observations in this section concern earlier b176-era development; they are **not** RESONANCE01 results. This is a work in progress, with hardware testing of selected scenes, saves, battles and movie transitions. It has not been validated through a complete playthrough.

- Graphics run through PSP GU/GE, with clipping, mesh caches, hardware skinning and widescreen adaptations.
- Some scenes, including Dojima's room, have reached about 30 FPS on hardware at 333 MHz. Heavy scenes remain slower. Frameskip aims to keep the game clock near real time; this does not mean 30 displayed frames per second everywhere.
- Audio uses PSP SAS and streamed resources converted from the disc. Some sequenced sound behavior still needs fidelity checks.
- All 23 movies can be converted for hardware AVC playback, with separate PCM audio and movie skipping.
- Known issue (b176): after about 10 minutes of play with sound, the next movie can hang inside `sceMpeg`. Creating an empty file `PSP/GAME/P4/NOSOUND` disables the SAS player and avoids the hang (movies decoded fine after 42 minutes). A fix is in progress.
- b166-b176 performance work: about 50 ms a frame in Heaven and the classroom (was over 100 ms in profiling builds), cheaper skinning and guard checks, far-distance animation LOD for still characters, movie buffers in volatile memory.

Hardware measurements and remaining issues are recorded in [development notes](docs/next_steps_b112.md), [audio notes](docs/audio_resources.md) and [video notes](docs/video_resources.md). Historical build numbers in these notes describe particular experiments.

The [earlier development history](docs/development_history.md) preserves the milestones and subjects of 68 local commits preceding this public source snapshot.

## Credits and upstream

This port depends on **[Raikaru/Persona4-Decompilation](https://github.com/Raikaru/Persona4-Decompilation)** and its contributors' matching decompilation, recovered names, types and address maps. Their work provides the foundation for compiling the game code for PSP. This repository is a separate port; the upstream project targets the original PS2 executable.

The reference checkout is pinned to [`363eab8a966d60a9773b45f330f2344329ec4f0a`](https://github.com/Raikaru/Persona4-Decompilation/tree/363eab8a966d60a9773b45f330f2344329ec4f0a). Fetch it separately into `ext/Persona4-Decompilation`; its files are not vendored here.

Additional dependencies include [PSPDEV](https://github.com/pspdev), [PSPSDK](https://github.com/pspdev/pspsdk), [FFmpeg](https://ffmpeg.org/), [PyAV](https://github.com/PyAV-Org/PyAV), [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg) and [vgmstream](https://github.com/vgmstream/vgmstream). Widescreen adaptations in the census script also credit the PCSX2 SLUS-21782 patch by pavachan / nemesis2000.

## License and distribution

Original contributions owned by this project's contributors are available under the [MIT License](LICENSE), subject to the [license scope and third-party notices](THIRD_PARTY.md). This license does not grant rights to Persona 4, upstream decompiled code, retail assembly, SDKs, middleware or game assets.

The inspected upstream revision has no repository-wide license. A public repository and attribution alone do not grant permission to redistribute or relicense its contents. Keep the upstream checkout external and resolve applicable permissions before distributing derived material.

Publish source tooling separately from locally generated game artifacts. **Generated EBOOT.PBP contains game-derived code**, including translated retail routines. The source-build utility generates these locally from the user's disc instead of bundling the game executable. The project license covers only our original contributions. See [publication notes](docs/publishing.md) for the packaging boundaries.

Persona 4 and associated names and assets belong to their respective rights holders. This is an unofficial project with no affiliation with or endorsement by Atlus, Sega or Sony.
