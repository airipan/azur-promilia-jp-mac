# Azur Promilia JP on Apple Silicon

**Up to 90 FPS exploring and 60 FPS in fights** on one M5 Max MacBook Pro, running the Japanese Windows PC client locally. English text, macOS Game Mode and Auto HDR worked together. These are player observations, not guaranteed minimums.

[Install](#install-the-japanese-pc-client) · [Create an account](#create-or-link-a-jp-account) · [English patch](#play-in-english) · [Game Mode and HDR](#game-mode-and-auto-hdr) · [Benchmarks](jp/NOTES.md) · [Original Korean guide](README.ko.md)

This is an unofficial JP fork of [SELCORE's Korean launcher](https://github.com/SELCORE/azur-promilia-launcher). The JP commands live under **jp/**. The inherited Korean app, builds and Nexon instructions are for a different service. Skip them for JP.

> [!WARNING]
> Yostar provides the [official Windows launcher](https://azurpromilia.jp/PCdownload). Wine, custom runtimes and the optional fan translation are community tools. Playing or modifying files can carry account and security risks. Check the publisher's terms before proceeding. The scripts run third-party code with your macOS user's permissions. No game data, login credentials or prebuilt patched game are included.

## Before you start

- Apple Silicon, macOS 26 or later per [Wine_Azur](https://github.com/xichangyue/Wine_Azur), Rosetta 2 and a working internet connection. Our test system ran macOS 27.2. Accept Apple's Rosetta prompt if shown.
- The tested install route uses [CrossOver](https://www.codeweavers.com/crossover) for the official JP download. If you already have an up-to-date JP Windows installation you can import it directly.
- Plan space for the game and a second working copy. APFS cloning can save space on the same volume. Updates and patching can increase usage.
- Install Apple's Command Line Tools with `xcode-select --install` if Git is missing. Open Terminal and run the commands below from the same folder.

```sh
git clone --branch jp-mac https://github.com/airipan/azur-promilia-jp-mac.git
cd azur-promilia-jp-mac
```

Prefer a ZIP? [Download the JP branch](https://github.com/airipan/azur-promilia-jp-mac/archive/refs/heads/jp-mac.zip), unpack it, type `cd ` in Terminal, drag the extracted folder into Terminal and press Return.

## Install the Japanese PC client

1. Run the following to download and verify the official Yostar installer. Open the printed downloads folder in Finder.

   ```sh
   ./jp/ap installer
   open "$HOME/Library/Application Support/AzurPromiliaJP/downloads"
   ```

2. In CrossOver create a Windows 10 64-bit bottle called **AzurPromiliaJP**. Use **Run Command → Browse** to select the downloaded setup EXE. Review the terms yourself. **インストール** means Install.
3. Start Yostar's launcher, download the full JP game and keep the default game path `C:\YostarGames\AZUPRO_JP`. Wait until the download and verification finish. Close the launcher and exit the bottle.
4. Run these one at a time. Setup downloads and verifies Wine_Azur and SELCORE DXMT, extracts them in a dedicated folder and initializes Wine. Import copies the game, leaving your CrossOver installation intact.

   ```sh
   ./jp/ap setup
   ./jp/ap import
   ./jp/ap check
   ./jp/ap play
   ```

   For an existing installation elsewhere replace the import command with `./jp/ap import "/absolute/path/to/AZUPRO_JP"`. Pick the folder containing **AzurPromiliaJP.exe**. The script refuses to overwrite a previous import.

5. Leave Terminal open. Let the game download its own updates. If it closes after an update, run `./jp/ap play` again. Wait for shader compilation. Reach the world in Japanese at least once before adding English.

## Create or link a JP account

1. Open the JP game. At the title screen choose **ログイン** (sign in). If you already have JP progress, use the same sign-in method and account. See the [official JP launch FAQ](https://home.azurpromilia.jp/news/5190).
2. For a new account choose the Yostar ID email option when offered. Select **新規登録** (register) if shown. Enter an email address you control under **メールアドレス**.
3. Request the email code with **送信** (send). Enter it under **認証コード** (verification code) in the official dialog. Follow the prompts, review the terms and confirm with **確定**. Labels may vary between launcher and game.
4. If you started with another sign-in method, verify you're on the correct character before linking. The [official JP linking page](https://accountbind.azurpromilia.jp/) describes signing into the game account first and verifying your email. Linking and starting a fresh character are separate actions.

Never send a login code, a Wine prefix or unredacted logs to anyone. This repo does not create accounts or automate verification.

## Play in English

**Optional.** Close the game, Yostar launcher and any older patcher. Keep a clean copy and the patcher's recovery files. Read the [CPDD release notes](https://github.com/Lani27/azur-promilia-english-patch/releases/tag/patcher-v0.6.36) and confirm compatibility with your client version.

```sh
./jp/ap english
```

1. The helper downloads Lani27's patcher and Mesa, verifies both, and puts software OpenGL libraries next to the patcher only. It takes the compiler DLL from your own JP installation. Gameplay still uses Metal.
2. Verify the target is **C:\YostarGames\AZUPRO_JP** in this prefix. If asked, select that folder. Click **Apply English** or **Apply translation** once. Leave optional mods off for the first run.
3. Wait for success, close the patcher, then run `./jp/ap play`. Check the settings menu for English. If patching fails, keep the recovery files and review the [upstream instructions](https://github.com/Lani27/azur-promilia-english-patch) before retrying.

## Game Mode and Auto HDR

These work independently. For HDR, run `./jp/ap hdr` instead of `./jp/ap play`. Balanced Auto HDR expands SDR highlights on supported displays. Look for **Auto HDR room** under Custom Metrics. Available brightness changes with your display. This is a DXMT effect, not native game HDR.

For Game Mode, close the game and patcher. The optional local build requires Xcode Command Line Tools, Python 3 and Bison 3. With [Homebrew](https://brew.sh/) installed, run once:

```sh
brew install bison
./jp/game-mode
```

Then use `./jp/ap hdr` for both features. Select Full Screen in-game, focus the window and look for **Game Mode On** in the Metal HUD. macOS decides whether it activates. The scripts leave desktop resolution alone. The [technical notes](jp/NOTES.md) cover the build, rollback, game updates and diagnostics.

## Credits and scope

- [SELCORE](https://github.com/SELCORE/azur-promilia-launcher) for the launcher, Game Mode work, Auto HDR and development DXMT package. The original [MIT license](LICENSE) remains in this fork.
- [Wine_Azur](https://github.com/xichangyue/Wine_Azur/releases/tag/v0.2.0-preview), [Wine](https://www.winehq.org/), [DXMT](https://github.com/3Shain/dxmt) and [Mesa for Windows](https://github.com/pal1000/mesa-dist-win) for compatibility and graphics.
- [Lani27 and CPDD](https://github.com/Lani27/azur-promilia-english-patch) for the optional English translation. Downloaded components retain their own licenses. No affiliation with Manjuu, Yostar, Apple or CodeWeavers.
