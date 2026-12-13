# Test notes and troubleshooting

[Back to setup](../README.md)

## M5 Max results

One MacBook Pro, macOS 27.2, Apple M5 Max, built-in XDR display at the owner's normal 1496 × 967 logical desktop setting. The Metal HUD reported 2992 × 1934 output. The Japanese Windows client ran locally through Rosetta and Wine, with Direct3D 11 translated to Metal by DXMT.

| Observation | Exploration | Combat |
| --- | ---: | ---: |
| Earlier Retina runs | Around 60–70 FPS | Around 45 FPS in a demanding fight |
| Final player-reported results | **Up to 90 FPS** | **Reached 60 FPS** |

These are spot observations from different scenes and settings. No controlled before/after run, sustained minimum, 1% low or average was measured. A busy village view showed 62.88 FPS with HDR and Game Mode on. An earlier scene showed 86.23 FPS with both enabled. Expect variation. We cannot attribute the difference to one optimization.

**Starting point for another Mac** — Full Screen, 2560 × 1440 if available, TAA, 100% rendering, upscaling off, high shadows, highest textures and models, no frame limit, VSync off for comparison. These are recommendations. The exact settings for the reported peaks were not recorded. The HUD reports presentation size. It cannot prove that the 3D scene is rendered at that resolution.

We saw 33–37 FPS at 170% render scale and 75–80 FPS at 50% in separate tests. Raising the scale was expensive. For a combat comparison, keep the same camera, area, resolution, power supply and settings. Run a repeatable fight three times in SDR, then with HDR. Note dips and frame times. 60 FPS gives each frame about 16.7 ms. A GPU time below that alone doesn't guarantee 60 FPS.

## What worked

1. We installed the Windows JP client with the Yostar launcher in CrossOver. We copied the game into a dedicated Wine_Azur 0.2.0-preview environment with Retina enabled. The working JP path uses the game's launcher argument, as shown in [ap](ap).
2. We tested [SELCORE's development overlay](https://github.com/SELCORE/azur-promilia-launcher/releases/tag/engine-dxmt-main-41cb137-p15) based on DXMT 41cb137. It did not produce an obvious FPS jump alone. The helper installs the overlay before creating the prefix. Wine_Azur provides the environment profile, including MSync, AVX advertisement and asynchronous shader startup.
3. For Game Mode we adapted [SELCORE's Wine loader work](../runtime/patches/apply.py) to Wine 11.16. macOS ignored the first symlink-only attempt. Using the actual app bundle executable path made the game identifiable, and the HUD showed Game Mode On. The optional build compiles the Unix NTDLL and loader from verified upstream source. No compiled Wine files are published here.
4. We tested semaphore reuse and saw a low-CPU freeze. Causality is uncertain. We disabled it for the final run. The public build leaves out the experimental patch entirely.
5. Balanced [Auto HDR](../runtime/patches/dxmt-apply.py) requests 3× peak, 1.1 saturation and a 0.85 minimum paper-white factor. The HUD confirmed Auto HDR. Headroom varies. Composited can appear when focus changes. We never verified DLSS or MetalFX upscaling on JP.
6. Forcing a different desktop mode caused window sizing problems. None of the JP helpers changes macOS display settings. Retina affects the dedicated Wine prefix only.

## Local files and recovery

Run commands in the repo root. By default all downloads, logs, build products installed for play and game files live outside Git.

```sh
ROOT="$HOME/Library/Application Support/AzurPromiliaJP"
open "$ROOT"
```

- **Downloads** — [Manifest](downloads.txt) pins SHA-256 hashes. Run `./jp/fetch all` to cache all six files, including optional source and English dependencies. A checksum verifies the pinned bytes, not safety. If a hash changes, stop and check upstream. Never substitute a digest just to pass verification.
- **Installer JS error** — For a Yostar launcher window that fails with `uv_pipe_open`, use CrossOver's Run Command to start `AZUPRO_JP_Gamelauncher.exe` with `--disable-gpu --disable-gpu-compositing`. These flags are for the launcher UI only. If the pinned installer is retired, get the current one from [Yostar](https://azurpromilia.jp/PCdownload).
- **Setup interrupted** — If Recovery is complete and the Wine prefix needs initialization, close all JP tools and use `./jp/ap init`. For a fresh test, export a different absolute `AP_HOME` before setup and use it for every command. Do not point it at an existing personal Wine prefix.
- **Game updates** — The import is independent. Use the official launcher in CrossOver for mandatory client updates. Close both copies, preserve patch recovery files, and move the previous imported folder out of the way before importing the updated copy. Check patcher compatibility again. The helper never merges an old patch into new game files.
- **English patch errors** — Keep patch recovery data. Confirm the game finished in-game updates and both launcher and client are closed. Check `patcher.log`. The helper always stages the pinned patcher version. If upstream requires a different version, wait for updated pins or follow its instructions manually.
- **Black screen or crash** — Try `./jp/ap play` for SDR. Check `game.log`. If a new Game Mode build fails, close all apps in the dedicated prefix and restore the original library with the commands below. The generated app stays on disk but the original library uses the standard loader.

```sh
ROOT="$HOME/Library/Application Support/AzurPromiliaJP"
W="$ROOT/Recovery/runtime/Wine Devel.app/Contents/Resources/wine"
U="$W/lib/wine/x86_64-unix"
WINEPREFIX="$ROOT/prefix" "$W/bin/wineserver" -w && cp "$U/stock/ntdll.so" "$U/ntdll.so"
```

For custom AP_HOME, use that path for ROOT. The Game Mode build prints a temporary source directory. You can remove that build directory in Finder after completion. Keep your CrossOver copy for recovery. Do not upload full logs, account identifiers, game files or screenshots containing your UID.

## Verification scope

On the development Mac we checked all six downloads, initialized a fresh prefix, verified Retina registration, tested import and overwrite refusal with a fixture, built the optional Game Mode components, ran a Wine command with them and verified Mesa extraction. Gameplay, English, Game Mode and HDR were observed in the original experimental installation. A fresh end-to-end game login and English patch application using the published scripts still need independent testing.
