# ChessCore

**Windows 10/11 x64 · Stockfish 19 · Turkish interface**

ChessCore is a desktop chess analysis app for bot games, puzzles, and post-game review. It reads a visible board from your screen, shows candidate moves as arrows, and lets you play through two possible continuations side by side. You can also load a FEN position or a PGN game without opening a browser.

[Download the Windows installer](https://github.com/HLR111/ChessCore/releases) · [Quick start](#quick-start) · [Troubleshooting](#troubleshooting) · [Report an issue](https://github.com/HLR111/ChessCore/issues)

> Use ChessCore only where engine assistance is allowed. Move and premove arrows are visual suggestions. ChessCore never clicks or plays moves in the watched window.

## Installation

1. Open [Releases](https://github.com/HLR111/ChessCore/releases) and download `ChessCore-Setup-x64.msi` from **Assets**.
2. Run the installer and launch **ChessCore** from the Start menu.
3. Stockfish 19 is included. No separate Python or engine installation is required.

The v4.0.2 installer is unsigned. If you installed an earlier MSI, back up your games under **Arşiv → Yerel yedek oluştur** and uninstall the previous version before upgrading.

## Quick start

### Follow a bot game or puzzle

1. Open Chess.com in Opera and keep the entire board visible. You can join a game already in progress.
2. Launch ChessCore. It waits for a visible Chess.com tab and connects automatically when there is one matching Opera window. With two monitors, ChessCore opens on the secondary display.
3. Look for **Canlı** in the status bar. Select a candidate move to see its continuation, or press **Ctrl+D** to compare two lines. The comparison stays on the position you opened, even as the tracked game advances.

For another window, choose **Uygulama seç**. To select the board manually, use **Alan seç** on the primary monitor and drag around the 8×8 grid. Automatic connection can be disabled under **Ayarlar → Sistem**.

### Review a saved game

Stop tracking with **İzlemeyi durdur**. Open **FEN / PGN** and paste a position or load a game. Use **Hamleler** to navigate the moves, then **İnceleme → Partiyi incele** to generate an evaluation graph and a move-by-move report. Choose **PDF kaydet** to export it.

## Reading the analysis

| Feature | What it shows |
| --- | --- |
| Candidate moves | Ranked Stockfish lines, search depth, and an evaluation from White’s perspective. Positive scores favor White. |
| Premove preview | A possible opponent move and a suggested reply. A 2/3 match means the reply was legal and passed basic risk checks in two of three lines. |
| Forced mate | The fastest mate found. Numbered green arrows show attacking moves and orange arrows show the only legal replies. |
| Position map | Blue squares favor White’s control. Coral squares favor Black’s. The **Konum** panel also compares material, pawn structure, and king safety. |
| Engine settings | Adjust analysis time, depth, threads, memory, and candidate count. Bot Elo controls the local bot separately. |

## Troubleshooting

| Problem | What to try |
| --- | --- |
| No board detected | Keep the board uncovered, press **F5**, or use **Alan seç**. |
| Wrong piece or board orientation | Press **Ctrl+E** to compare the captured image with the detected position. Drag pieces, right-click to remove one, or add one from the palette. Confirm with **Konumu kullan**. |
| Unclear side to move | Choose **Yön ve sıra** or wait for the next move. |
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
