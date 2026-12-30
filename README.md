# Bucky O’Hare Redone v1.4

[Download the v1.4 BPS](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.4/bucky-ohare-redone-v1.4.bps)

Apply the patch to a clean **Bucky O’Hare (USA)** NES ROM with CRC32 `5A270BA6`. The patched ROM has CRC32 `3663B57C` and SHA-256 `b1ee50309f4aa4799a27ed4b8f83b5b0d14942eb2d9212bca1c849ef7cbc2973`.

## Blue Planet

The ice snake’s head stays amber when you switch crew members. The head uses a stage palette, its own art tiles, and the original outline. The body and pickups keep their original colors. In these rooms the ice chips use white and the stage’s darker blue so they retain an icy look. The snake-head sprites used in later stages once again use their original palette.

Headless WSL tests used controller-driven Select presses while the snake was on screen in all three Blue Planet snake acts. The check covered all five crew members, turning animations, the seeded damage-flash timer, and a room restart.

A pixel comparison sampled 603 frames across those rooms. The visible changes in that run were the warmer heads and the blue shade on brief ice chips.

## Regression checks

The Red Planet warning, Yellow Planet brake sparks in both directions, Salvage Chute spotlights in both difficulties, and Escape engine warning matched the previous release in targeted headless fixtures. Normal and Hard controller replays reached the ending. Physical hardware remains unverified.

## Gameplay and screenshots

The 12-second GIF shows the dim-to-bright lava warning, the Blue Planet character swaps, Yellow Planet, Salvage Chute, and Escape. It runs at 15 fps and 512 × 480, taking every other frame of 30 fps gameplay captures.

![Five-area gameplay montage](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.4/bucky-ohare-redone-v1.4-gameplay.gif)

[Original NES, v1.3, and v1.4 comparison](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.4/blue-planet-palette-comparison.png) · [All five crew members](https://github.com/RetchERez/bucky-ohare-nes-readability/releases/download/v1.4/blue-planet-all-five-characters.png)

## ROM hack compatibility

The released BPS checks the entire source file. Applying it to an already modified ROM fails the source checksum. Supporting a combination requires a verified combined BPS built for the specific version. No third-party combination has been verified.

| ROM or patch | v1.4 status | Integration notes |
|---|---|---|
| Clean USA ROM with CRC32 `5A270BA6` | **Verified** | Apply v1.4 directly. |
| Other USA headers and headerless dumps | **Different full-file checksum rejected** | Check the PRG+CHR hash and header format before preparing another source target. |
| Earlier releases and test patches | **Superseded** | Apply v1.4 to the clean USA source ROM. |
| Red Planet Act 3 Lava Warning prototype | **Superseded** | It edits the same Red Planet palette. Apply only v1.4 to the clean ROM. |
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

