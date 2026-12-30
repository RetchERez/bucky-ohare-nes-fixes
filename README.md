# Bucky O’Hare NES v1.2

[Download the v1.2 BPS](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.2/bucky-ohare-nes-v1.2.bps)

Apply the BPS to a clean, extracted **Bucky O’Hare (USA)** NES ROM using Floating IPS or a compatible patcher. This patch includes the earlier releases’ gameplay changes.

| File | Size | CRC32 | SHA-256 |
|---|---:|---|---|
| Clean USA source | 262,160 bytes | `5A270BA6` | `160a5be6bb94d7085386f1e41076f6085f7d26ff49e2a268a3bd9b116ce78989` |
| Patched v1.2 | 393,232 bytes | `368F2059` | `e9d719b9a959f2840c444d560d2436d0381748c9a4cb651277272720a07ff213` |

## Round spotlights

Normal mode’s moving lights in Salvage Chute Acts 6–8 use a circular aperture 37 native pixels across. The taller opening exposes more of the room when a light passes over a pipe or landing. Hard mode uses its original spotlight. The orb movement, flashes, blackout timing, and collision follow v1.1.

The v1.2 ROM uses the same 256 KiB MMC3 CHR layout as v1.1. Physical hardware and flash-cart configurations remain unverified.

## Gameplay and verification

Headless FCEU in WSL replayed a continuous Normal-mode clear of all three rooms after full blackout with no deaths. The comparison uses identical controller inputs on v1.1 and v1.2. It includes a deliberate 96-frame wait in Act 7 to give the moving light time to sweep across the landing. Wider coverage was clearest at selected Act 7 and Act 8 landings. The platform can still be dark when the light passes elsewhere. Separate cold-boot controller replays of v1.2 reached the ending in Normal and Hard. [Genisto’s Normal recording](https://tasvideos.org/472M), [AnS’s Hard recording](https://tasvideos.org/991M)

- [v1.1 and v1.2 side-by-side video](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.2/salvage-chute-side-by-side.mp4), 15.3 seconds at 30 fps, covering all three clears from the moving-light phase through each exit.
- [v1.2 gameplay GIF](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.2/bucky-ohare-v1.2-gameplay.gif) features Red Planet’s lava chase, Blue Planet’s ice snake, Yellow Planet’s asteroid field, Salvage Chute’s round spotlight, and the Escape transport. It runs for 12 seconds at 15 fps and 512 × 480, sampling every other frame of a 30 fps capture.

![v1.2 gameplay across five areas](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.2/bucky-ohare-v1.2-gameplay.gif)

| Stage | v1.2 screenshots |
|---|---|
| Salvage Chute Act 6 | [First jump](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.2/v1.2-salvage-act-6-1.png) · [Moving spotlight](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.2/v1.2-salvage-act-6-2.png) |
| Salvage Chute Act 7 | [Pipe landing](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.2/v1.2-salvage-act-7-1.png) · [Final approach](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.2/v1.2-salvage-act-7-2.png) |
| Salvage Chute Act 8 | [Platform approach](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.2/v1.2-salvage-act-8-1.png) · [Water below](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.2/v1.2-salvage-act-8-2.png) |

## Changes carried forward

- **Red Planet Act 3.** The existing lava channels have red edges, broad orange centers and gold highlights. You can follow the hot rock across the shaft before the first surge. The warning is part of the scenery. The chase still uses the original trigger, speed and damage.
- **Blue Planet.** The original stage select leaves crew roles and planet order for you to discover. A warm palette distinguishes the ice snake’s head from its blue body.
- **Yellow Planet.** The minecart keeps its original gold palette. Two short bright yellow streaks flicker at the trailing wheel during the original braking state. Every spark pixel uses the same light yellow swatch. The cart keeps its original three colors and the original brake sound.
- **Salvage Chute Acts 6–8.** Normal mode gives you 128 extra frames of full light before the first flash, about 2.1 seconds to see the landing. The warning flashes and moving lights follow the original sequence. Hard mode uses the original countdown.
- **Escape.** Diagonal marks on the moving ends of the shutters show where the gap is closing. They use the stage’s existing warning-stripe motif. The collision and closure timing use the original routines. The transport’s exhaust turns amber during the window when its engine can take damage. Engine destruction ends the fight. Turret damage is optional.
- **Back to the map.** On Green, Red, Blue, or Yellow Planet, press Start to pause and then Select to return to the existing stage select. The current act ends and your lives, crew, completed planets, and earned maximum health carry over. On the tanker, Select keeps the game paused and Start resumes it.
- **Continue.** Continue keeps the maximum health you earned during that run and refills to that capacity. A fresh game and password entry use their original starting health. Crew power continues to work as before.

The patch preserves the original soundtrack and sound effects.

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

| ROM or patch | v1.2 status | Integration notes |
|---|---|---|
| Clean USA ROM with CRC32 `5A270BA6` | **Verified** | Apply v1.2 directly. |
| Other USA headers and headerless dumps | **Different full-file checksum rejected** | Check the PRG+CHR hash and header format before preparing another source target. |
| v1.0, v1.1, and earlier test patches | **Superseded** | Apply the v1.2 BPS to the clean USA source ROM. |
| Red Planet Act 3 Lava Warning prototype | **Superseded** | It edits the same Red Planet palette. Apply only v1.2 to the clean ROM. |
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

