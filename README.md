# Bucky O’Hare Fixes v1.5

[Download the v1.5 BPS](https://github.com/RetchERez/bucky-ohare-nes-fixes/releases/download/v1.5/bucky-ohare-fixes-v1.5.bps)

Apply the patch to a clean **Bucky O’Hare (USA)** NES ROM with CRC32 `5A270BA6`. The patched ROM has CRC32 `263E81E5` and SHA-256 `97411427103a2489e504a291ecfd3f2a11551106b453bbf0e8ba7d1172802bc1`.

## Blue Planet

Ice chips use the original light blue and white. Snake heads stay amber through character switches, damage flashes, and room restarts. The affected pickups keep their original sprites and colors on screen, including the black outline.

## Verification

Headless Linux emulators in WSL verified all five crew members in the three Blue Planet snake acts. Across 1,183 sampled frames from Normal and Hard, the only pixel changes from the original palette were in the snake heads. Both controller replays reached the ending on the same frames as v1.4. All 9,826 sampled frames outside the affected rooms matched v1.4, including the minecarts. A separate Normal controller replay cleared all three Salvage Chute rooms after blackout without losing a life and reproduced the v1.4 captures. Physical NES hardware remains untested.

## Gameplay and screenshots

The 12-second, 15 fps GIF shows the Red Planet lava warning, Blue Planet character swaps and ice chips, Yellow Planet, Salvage Chute, and Escape at 512 × 480.

![Gameplay across five areas](https://github.com/RetchERez/bucky-ohare-nes-fixes/releases/download/v1.5/bucky-ohare-fixes-v1.5-gameplay.gif)

[Ice chips before and after](https://github.com/RetchERez/bucky-ohare-nes-fixes/releases/download/v1.5/blue-planet-ice-chip-comparison.png) · [All five crew members](https://github.com/RetchERez/bucky-ohare-nes-fixes/releases/download/v1.5/blue-planet-all-five-characters.png) · [Blue Planet gameplay screenshot](https://github.com/RetchERez/bucky-ohare-nes-fixes/releases/download/v1.5/blue-planet-ice-chips.png)

[Original NES vs. Fixes v1.5 in Mesen](https://github.com/RetchERez/bucky-ohare-nes-fixes/releases/download/v1.5/mesen-original-vs-fixes-v1.5.gif) · [Ice chips and pickup close-up](https://github.com/RetchERez/bucky-ohare-nes-fixes/releases/download/v1.5/mesen-ice-chips-and-pickup-comparison.png)

## ROM hack compatibility

The released BPS checks the entire source file. Applying it to an already modified ROM fails the source checksum. Supporting a combination requires a verified combined BPS built for the specific version. No third-party combination has been verified.

| ROM or patch | v1.5 status | Integration notes |
|---|---|---|
| Clean USA ROM with CRC32 `5A270BA6` | **Verified** | Apply v1.5 directly. |
| Other USA headers and headerless dumps | **Different full-file checksum rejected** | Check the PRG+CHR hash and header format before preparing another source target. |
| Earlier releases and test patches | **Superseded** | Apply v1.5 to the clean USA source ROM. |
| Red Planet Act 3 Lava Warning prototype | **Superseded** | It edits the same Red Planet palette. Apply only v1.5 to the clean ROM. |
| Fixed Sprites 1.0 | **Unverified** | Exact patch unavailable during testing. Compare CHR and sprite edits before merging. [Fixed Sprites](https://retro-replay.com/romhacking/hacks/bucky-ohare-fixed-sprites/) |
| Enemy Colors 1.0 | **Unverified** | Exact patch unavailable during testing. Check palette tables and verify crew colors together with the lava, snake and cart cues. [Enemy Colors](https://retro-replay.com/romhacking/hacks/bucky-ohare-enemy-colors/) |
| Special Edition | **Unverified** | Includes Fixed Sprites. Audit sprite lookup, graphics, palettes and the HUD in the specific release. [Special Edition](https://romhackplaza.org/romhacks/bucky-ohare-special-edition-nes/) |
| Doomguard45â€™s 2014 gameplay hack | **Unverified** | The original patch was unavailable during testing. Check its reported health and palette edits against Continue and Red Planet. [Release announcement](https://romhacking.ru/news/korrektirujushhij_khak_bucky_o_hare_nes/2014-11-26-2861) |
| French and Brazilian Portuguese v1.0 | **Unverified** | Different published source CRCs. Check header, graphics and the revisionâ€™s sprite tables. [French release](https://traf.romhack.org/?p=patchs&pid=1050), [Brazilian Portuguese release](https://joao13traducoes.com/2021/06/nes-bucky-o-hare-monkey-traducoes/) |
| Finnish, Indonesian, Spanish, Swedish and Swedish addendum | **Unverified** | Verify each specific patch, including the addendumâ€™s prerequisites and any shared graphics or sprite tables. [Patch catalog](https://retro-replay.com/romhacking/games/bucky-ohare-nes/) |
| Polish and Russian translations | **Unverified** | Identify the exact patch and region before porting. [ROM variants](https://retroachievements.org/game/2360/hashes) |
| bohed-expanded ROMs | **Stock BPS unsupported** | The editor expands PRG and relocates data on save. Port against the specific expanded build. [Editor source](https://github.com/loginsinex/bohed/blob/master/bohed/cpp/NES/CNesEditor.cpp#L555) |
| Japan and Europe stock ROMs | **Outside the verified target** | These require regional ports and separate tests, including PAL timing on Europe. [Regional disassembly](https://github.com/Yoshimaster96/bucky-disasm#versions) |

The build uses labels and data layout from the [Bucky Oâ€™Hare disassembly](https://github.com/Yoshimaster96/bucky-disasm).

See the [legal notice](LEGAL.md).
