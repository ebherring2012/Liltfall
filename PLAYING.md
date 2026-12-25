# Playing Liltfall

[Choose your edition](README.md) · [Download files and checksums](https://github.com/ebherring2012/Liltfall/releases/latest)

## Launch

**Windows** — Choose **Extract All** in File Explorer. Open the extracted folder and double-click **Play Liltfall.cmd**. The preview will open in your default browser.

**Mac** — In **About This Mac**, look for an Apple chip or Intel processor. Download the matching ZIP and double-click it in Finder. Open **Liltfall.app** for Two Shores or **Play Liltfall.command** for the Bellwake preview.

The game includes its local server and required runtime. No Unreal Editor, Node installation, account or online connection is needed to play. For Bellwake use a WebGL 2 browser with hardware acceleration.

## Controls

| Action | Key |
| :--- | :--- |
| Choose a courier and start | Left or right, then Enter |
| Move, sprint, jump | WASD, Shift, Space |
| Look around | Mouse in Two Shores, arrow keys in Bellwake |
| Talk, gather, ring the bell | E |
| Blade, heavy strike, Sunbolt | K, X, Q |
| Guard, dodge, heal with starleaf | R, F, 1 |
| Field guide, journal | H, J |
| Toggle sound | M |

In Two Shores, press **B** to switch between quality and performance. Use **Command-Q** to quit the game window.

In Bellwake, keep the text window open. Press **Enter** there to open a second tab and choose another courier to share the valley on the same computer. To finish, type **Q** in the text window and press **Enter**.

## Return to your courier

Your progress saves automatically. Close the game before backing up the save folder or updating. The two editions have independent saves.

| Edition | Local save folder |
| :--- | :--- |
| Two Shores on Mac | `~/Library/Application Support/Liltfall/Two Shores` |
| Bellwake on Mac | `~/Library/Application Support/Liltfall/Bellwake Preview` |
| Bellwake on Windows | `%LOCALAPPDATA%\Liltfall\Bellwake Preview` |

Bellwake also keeps a key in the browser. Return with the **same browser and profile** at `http://127.0.0.1:4286/`. Avoid private windows and keep the site data. Clearing it can break the link to your courier even if you have the database.

## If you get stuck

- **No browser tab** — Look for the ready message in the text window. Open `http://127.0.0.1:4286/` in the same browser. If the port is busy, check whether the game is already running.
- **Missing files** — Extract the entire ZIP again and keep its folders together. A launcher moved out of its folder cannot start the world.
- **Publisher warning** — These early builds have no verified publisher signature. macOS may block the app or script. Leave your protections enabled. Check the source and the [release checksums](https://github.com/ebherring2012/Liltfall/releases/latest/download/SHA256SUMS.txt) before deciding whether to proceed. See [Apple’s guidance on opening apps](https://support.apple.com/en-us/102445).
- **Report an issue** — [Open an issue](https://github.com/ebherring2012/Liltfall/issues/new) with the ZIP name, operating system, browser if applicable and what happened. Remove personal information from screenshots. Keep save files, browser keys and private paths off the public issue tracker.
