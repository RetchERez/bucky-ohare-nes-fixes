# Bucky O’Hare v1.1

[Download the v1.1 BPS](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.1/bucky-ohare-nes-v1.1.bps)

Apply the BPS to a clean, extracted **Bucky O’Hare (USA)** NES ROM with Floating IPS or another BPS patcher. Save the patched ROM under a new filename, then open it in Mesen. Apply v1.1 directly to the clean ROM, even if you already tried an earlier test patch.

| File | Size | CRC32 | SHA-256 |
|---|---:|---|---|
| Clean USA source | 262,160 bytes | `5A270BA6` | `160a5be6bb94d7085386f1e41076f6085f7d26ff49e2a268a3bd9b116ce78989` |
| Patched v1.1 | 393,232 bytes | `9F6B3CEE` | `6743ed74f3b532356c71233340ba9efe8e6524898c7c2d1b507191ce9cd51348` |

## New in v1.1

In Normal mode, the moving Salvage Chute lights reveal a wider oval in Acts 6–8. The mask exposes more of the pipe edges and platforms inside the game’s moving reveal. The orb art and movement, the warning flashes, and the room countdowns follow v1.0. Hard mode keeps the narrow spotlight.

Headless Mesen spot checks exercised all three rooms in both difficulties. Headless FCEU controller replays reached the ending sequence in Normal and Hard. The short gameplay clips deliberately wait for darkness and show the moving lights during jumps. The full Normal replay uses the recorded fast route and clears these rooms before the warning. A slower completion of all three rooms after blackout and physical cartridge hardware remain unverified.

v1.1 increases CHR ROM from 128 KiB to 256 KiB on MMC3 to store separate spotlight artwork. Original-size cartridge boards and flash-cart configurations have not been tested. The file remains a BPS for the same clean USA source and needs no separate v1.0 installation.

## Changes carried forward from v1.0

- **Red Planet Act 3.** The existing lava channels have red edges, broad orange centers and gold highlights. You can follow the hot rock across the shaft before the first surge. The warning is part of the scenery. The chase still uses the original trigger, speed and damage.
- **Blue Planet.** The original stage select leaves crew roles and planet order for you to discover. A warm palette distinguishes the ice snake’s head from its blue body.
- **Yellow Planet.** The minecart keeps its original gold palette. Two short bright yellow streaks flicker at the trailing wheel during the original braking state. Every spark pixel uses the same light yellow swatch. The cart keeps its original three colors and the original brake sound. [Mesen comparison](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.0/yellow-minecart-brake.png)
- **Salvage Chute Acts 6–8.** Normal mode gives you 128 extra frames of full light before the first flash, about 2.1 seconds to see the landing. The warning flashes and moving lights follow the original sequence. Hard mode uses the original countdown.
- **Escape.** Diagonal marks on the moving ends of the shutters show where the gap is closing. They use the stage’s existing warning-stripe motif. The collision and closure timing use the original routines. The transport’s exhaust turns amber during the window when its engine can take damage. Engine destruction ends the fight. Turret damage is optional.
- **Back to the map.** On Green, Red, Blue, or Yellow Planet, press Start to pause and then Select to return to the existing stage select. The current act ends and your lives, crew, completed planets, and earned maximum health carry over. On the tanker, Select keeps the game paused and Start resumes it.
- **Continue.** Continue keeps the maximum health you earned during that run and refills to that capacity. A fresh game and password entry use their original starting health. Crew power continues to work as before.

The patch preserves the original soundtrack and sound effects.

## v1.0 verification

- The stock and patched Red Planet recordings had identical tracked gameplay state on all 313 active frames, including the first surge, death and transition into the restart. The comparison PNG shows the exact frame before the first surge.
- Stage select was exercised through its normal controls. It matched stock at the tested highlights, and the Blue screen matched pixel for pixel. A test fixture toggled rescue state and seeded upgraded health before exercising the Continue and End options. Stock Continue dropped the seeded maximum from 36 to 20. v1.0 kept and refilled 36. A new game reset the maximum to 20.
- Direct-to-act checks covered the first Blue ice snake and Escape shutters on the release build. A separate fixture exercised the original cart brake in both directions. The gold cart sprite entries, movement and deceleration matched stock frame by frame around braking. Frame comparison confirmed that every added spark pixel is the same light yellow in both directions.
- Normal-mode Mesen fixtures confirmed 128 extra lit frames in all three blackout rooms and the stock countdown in Hard mode. They also exercised pause-to-map, retained crew and health, and re-entered a planet through the normal map controls. Escape fixtures used one test shot against the vulnerable engine and reached the defeat phase with all four turret HP values intact.
- Title-menu entry for the four late-game practice passwords and `HARD!` reached the same starting states as stock.
- A continuous replay on headless FCEU 0.98.16 in WSL booted both ROMs, loaded the same Hard-mode controller inputs, and reached the credits on frame 83,502 in both runs. The earlier sprite-rendering experiment desynchronized in Escape. The final effect runs inside the minecart routine. [AnS controller recording](https://tasvideos.org/991M)
- A cold-boot replay on headless FCEU 0.98.16 in WSL completed the updated ROM in Normal mode and reached the ending at frame 93,633. The recorded route cleared Salvage Chute Acts 6–8 before the first warning flash and destroyed the transport engine on the second vulnerable pass. Separate delayed replays reached the moving-light phase in all three rooms. Those replays did not establish a clear after full blackout. [Genisto controller recording](https://tasvideos.org/472M)
- Linux Floating IPS recreated the verified v1.0 ROM from the BPS and rejected a different header. An independent first-time Normal-mode playtest and physical NES hardware remain unverified.

## Late-game practice

These passwords work through the stock password menu on the original game and this release. They start with the encoded crew upgrades.

| Password | Start |
|---|---|
| `MRM2H` | Cell |
| `MRM6H` | Salvage Chute |
| `MRM2R` | Center of the Magma Core |
| `MRM6R` | Escape |
| `HARD!` | New game in hard mode |

## ROM hack compatibility

The released BPS checks the entire source file. Applying it to an already modified ROM fails the source checksum. Supporting a combination requires a verified combined BPS built for the specific version. No third-party combination has been verified.

| ROM or patch | v1.1 status | Integration notes |
|---|---|---|
| Clean USA ROM with CRC32 `5A270BA6` | **Verified** | Apply v1.1 directly. |
| Other USA headers and headerless dumps | **Different full-file checksum rejected** | Check the PRG+CHR hash and header format before preparing another source target. |
| v1.0 and earlier test patches | **Superseded** | Apply the v1.1 BPS to the clean USA source ROM. |
| Red Planet Act 3 Lava Warning prototype | **Superseded** | It edits the same Red Planet palette. Apply only v1.1 to the clean ROM. |
| Fixed Sprites 1.0 | **Unverified** | Exact patch unavailable during testing. Compare CHR and sprite edits before merging. [Fixed Sprites](https://retro-replay.com/romhacking/hacks/bucky-ohare-fixed-sprites/) |
| Enemy Colors 1.0 | **Unverified** | Exact patch unavailable during testing. Check palette tables and verify crew colors together with the lava, snake and cart cues. [Enemy Colors](https://retro-replay.com/romhacking/hacks/bucky-ohare-enemy-colors/) |
| Special Edition | **Unverified** | Includes Fixed Sprites. Audit sprite lookup, graphics, palettes and the HUD in the specific release. [Special Edition](https://romhackplaza.org/romhacks/bucky-ohare-special-edition-nes/) |
| Doomguard45’s 2014 gameplay hack | **Unverified** | The original patch was unavailable during testing. Check its reported health and palette edits against Continue and Red Planet. [Release announcement](https://romhacking.ru/news/korrektirujushhij_khak_bucky_o_hare_nes/2014-11-26-2861) |
| French and Brazilian Portuguese v1.0 | **Unverified** | Different published source CRCs. Check header, graphics and the revision’s sprite tables. [French release](https://traf.romhack.org/?p=patchs&pid=1050), [Brazilian Portuguese release](https://joao13traducoes.com/2021/06/nes-bucky-o-hare-monkey-traducoes/) |
| Finnish, Indonesian, Spanish, Swedish and Swedish addendum | **Unverified** | Verify each specific patch, including the addendum’s prerequisites and any shared graphics or sprite tables. [Patch catalog](https://retro-replay.com/romhacking/games/bucky-ohare-nes/) |
| Polish and Russian translations | **Unverified** | Identify the exact patch and region before porting. [ROM variants](https://retroachievements.org/game/2360/hashes) |
| bohed-expanded ROMs | **Stock BPS unsupported** | The editor expands PRG and relocates data on save. Port against the specific expanded build. [Editor source](https://github.com/loginsinex/bohed/blob/master/bohed/cpp/NES/CNesEditor.cpp#L555) |
| Japan and Europe stock ROMs | **Outside the verified target** | These require regional ports and separate tests, including PAL timing on Europe. [Regional disassembly](https://github.com/Yoshimaster96/bucky-disasm#versions) |

The build uses labels and data layout from the [Bucky O’Hare disassembly](https://github.com/Yoshimaster96/bucky-disasm).

## Salvage Chute footage

The new GIF contains four seconds from each of Acts 6, 7, and 8 in order. It keeps every other frame of a 30 fps capture for 180 frames over 12 seconds at 512 × 480, with 2× nearest-neighbor scaling.

![v1.1 moving lights across three Normal-mode rooms](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.1/salvage-chute-v1.1.gif)

- [Matched v1.0 and v1.1 comparison](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.1/salvage-spotlight-comparison.png)
- [Act 6](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.1/salvage-act-6.png)
- [Act 7](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.1/salvage-act-7.png)
- [Act 8](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.1/salvage-act-8.png)
