# ChessCore

**Windows 10/11 x64 · Stockfish 19 · English & Türkçe · Owner approval required from v4.0.3**

ChessCore is a desktop chess analysis app for bot games, puzzles, and post-game review. It reads a visible board from your screen, shows candidate moves as arrows, and lets you play through two possible continuations side by side. You can also load a FEN position or a PGN game without opening a browser.

[Download the Windows installer](https://github.com/HLR111/ChessCore/releases) · [Quick start](#quick-start) · [Troubleshooting](#troubleshooting) · [Report an issue](https://github.com/HLR111/ChessCore/issues)

> Use ChessCore only where engine assistance is allowed. Move and premove arrows are visual suggestions. ChessCore never clicks or plays moves in the watched window.

## Account access and language

**Starting with v4.0.3, you need an approved ChessCore account and an internet connection at every launch.** Contact [HLR111](https://github.com/HLR111) to request a username and a personal access key. Do not enter your GitHub password or post your key in an issue.

ChessCore downloads the owner's approval list from GitHub before opening the analysis window. It compares a digest of your username and key locally. Only digests are published. If the list cannot be retrieved or your credentials are not approved, the app stays locked. Changes take effect the next time the app retrieves the updated list at sign-in. This check runs in the desktop client and does not affect older releases.

English is the default. Select **Türkçe** on the sign-in screen to switch immediately. You can also set the language for the next launch under **Settings → Language**.

## Installation

1. Open [Releases](https://github.com/HLR111/ChessCore/releases) and download `ChessCore-Setup-x64.msi` from **Assets**.
2. Run the installer and launch **ChessCore** from the Start menu.
3. Sign in with your ChessCore username and key. Stockfish 19 is included. No separate Python or engine installation is required.

The v4.0.3 installer is unsigned. If you installed an earlier MSI, back up your games under **Archive → Create local backup** and uninstall the previous version before upgrading.

## Quick start

### Follow a bot game or puzzle

1. Open Chess.com in Opera and keep the entire board visible. You can join a game already in progress.
2. Launch ChessCore. It waits for a visible Chess.com tab and connects automatically when there is one matching Opera window. With two monitors, ChessCore opens on the secondary display.
3. Look for **Live** in the status bar. Select a candidate move to see its continuation, or press **Ctrl+D** to compare two lines. The comparison stays on the position you opened, even as the tracked game advances.

For another window, choose **Select app**. To select the board manually, use **Select area** on the primary monitor and drag around the 8×8 grid. Automatic connection can be disabled under **Settings → System**.

### Review a saved game

Stop tracking with **Stop tracking**. Open **FEN / PGN** and paste a position or load a game. Use **Moves** to navigate the moves, then **Review → Review game** to generate an evaluation graph and a move-by-move report. Choose **Save PDF** to export it.

## Reading the analysis

| Feature | What it shows |
| --- | --- |
| Candidate moves | Ranked Stockfish lines, search depth, and an evaluation from White’s perspective. Positive scores favor White. |
| Premove preview | A possible opponent move and a suggested reply. A 2/3 match means the reply was legal and passed basic risk checks in two of three lines. |
| Forced mate | The fastest mate found. Numbered green arrows show attacking moves and orange arrows show the only legal replies. |
| Position map | Blue squares favor White’s control. Coral squares favor Black’s. The **Position** panel also compares material, pawn structure, and king safety. |
| Engine settings | Adjust analysis time, depth, threads, memory, and candidate count. Bot Elo controls the local bot separately. |

## Troubleshooting

| Problem | What to try |
| --- | --- |
| No board detected | Keep the board uncovered, press **F5**, or use **Select area**. |
| Wrong piece or board orientation | Press **Ctrl+E** to compare the captured image with the detected position. Drag pieces, right-click to remove one, or add one from the palette. Confirm with **Use position**. |
| Unclear side to move | Choose **Side and turn** or wait for the next move. |
| Tracking falls behind after fast premoves | Let the animation finish. ChessCore checks legal continuations and can rebuild from a stable frame. If the position still looks wrong, press **F5** and check it with **Ctrl+E**. |

A single image may not reveal castling rights, en passant availability, or repetition history. If ChessCore cannot verify earlier moves, it starts a new segment from the recognized position. Import the full PGN when move history matters.

## Keyboard shortcuts

These shortcuts work while ChessCore has focus.

| Shortcut | Action |
| --- | --- |
| **Ctrl+Shift+U** | Select a window |
| **F5** | Rescan the board |
| **Ctrl+E** | Edit the position |
| **Ctrl+D** | Compare continuations |
| **Ctrl+R** / **Ctrl+P** | Toggle arrows / premove previews |
| **Ctrl+T** | Open tactics |
| **Ctrl+,** | Open settings |
| **F11** | Toggle full screen |

## Local data and engine

ChessCore processes board images in memory. Games, settings, review results, and learned piece silhouettes are stored locally. Personal backups include your games and settings.

Analysis runs locally using [Stockfish 19](https://github.com/official-stockfish/Stockfish/tree/sf_19), distributed under the GNU GPL v3. The installation includes source files and license notices in `Sources.zip`. Optional Syzygy tablebases must be supplied separately.
