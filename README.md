# Pachi Para 14 (PS2) - English Translation Patch v1.4

English fan translation for **Pachi Para 14: Kaze to Kumo to Super Umi in Okinawa** (パチパラ14 風と雲とスーパー海IN沖縄, PlayStation 2, Irem, `SLPS-25787`): the Super Sea Story in Okinawa pachinko simulator and the story game *Pachi-Pro Chronicles 6: Passion*.

**This is an AI translation (AI + MTL).** The text was translated from the Japanese by an AI and no person has checked every line, so expect some mistakes.

| | |
|---|---|
| ![Pachinko machine settings](screenshots/1-machine-settings.png) | ![Story scene](screenshots/2-story.png) |
| ![Pamphlets](screenshots/4-pamphlets.png) | ![Subtitled video](screenshots/5-video.png) |

## Download

Get `PachiPara14-EN-v1.4.xdelta` from the [releases page](https://github.com/jadekitten/pachi-para-14-en/releases/latest).

## What's translated

- **All text:** story, choices, menus, items, help, name entry and memory card messages (over 23,000 lines).
- **Pictures:** menus, notebooks, signs, maps, help pages, pamphlets, the button guide and the loading screen.
- **All nine videos:** English subtitles for speech, and English titles, captions and staff rolls.
- **Letters that fit:** English letters have natural widths, lines break between words, and long messages continue on a new page.
- **Name entry** opens on the ABC page. A typed name can have up to 4 letters for each part, as in the original.

The Japanese voices are unchanged.

## New in v1.4

Five signs that were upside down or mirrored now read the right way:

- the Yamanoue Inn poster on Amakugi Street and the Massage sign on Onuki Street, both reported by a player
- a "For Rent" sign, a beef skewer sign and a "Traffic" armband, found by checking all the redrawn pictures again for the same mistake

You can carry on from your v1.0, v1.1, v1.2 or v1.3 memory card save.

## New in v1.3

More natural English for some names and signs:

- The pachinko parlor Delking is now **Jackpot King**.
- The grill Hormone King is now **Beef King**. Its food is now called beef instead of offal, and the Tsukanai Hormone Cup is now the Tsukanai Beef Cup.
- The soba sign at Yahara Station now says "Noodles".

You can carry on from your v1.0, v1.1 or v1.2 memory card save.

## New in v1.2

- The price sign at the yo-yo stall (Yahara Shrine festival) is no longer upside down.
- All the redrawn town and shop signs were compared with the Japanese ones again. Four more were upside down or mirrored: a soba sign at Yahara Station, a massage sign, an offal skewer sign and a "for rent" sign. All but the massage sign also had the wrong words.
- Some signs that read from bottom to top now read from top to bottom, one name plate that was too dark to read is fixed, and Delking is spelled the same everywhere.

## New in v1.1

Fixes for problems a player found on a real PlayStation 2, plus others like them:

- The Name, Price, Order and Destination buttons in shops no longer show pieces of the old Japanese.
- The Yahara High School sign and one train plate are no longer upside down.
- Lines on the theater script pages no longer overlap.
- The question when you hand over an item, "Water", some character names and other short texts that were still in Japanese are now in English.

## Hidden test shops

The developers left test shops on the disc, and the finished game never opens them. This patch adds a way in:

| Where | What to do | What opens |
|---|---|---|
| Shop or food counter | Hold **L1** while you start talking | Sample Shop 1 |
| Barber | Hold **L1** while you choose the cut | Sample Shop 2 |
| Car shop | Hold **L1**, **R1**, **L2** or **R2** as it opens | Car Shop Test 0, 1, 2 or 3 |

Save first: these shops were never meant for players. There is also text for a "Nail Edit Menu", but the part of the program that runs it is not on the disc, so it can't be brought back.

## What you need

Your own copy of the Japanese disc as an `.iso`:

| | Size in bytes | MD5 | SHA-256 |
|---|---|---|---|
| Japanese original | 3,712,548,864 | `3772f57c6eb63a065c4455918531c07a` | `15e2c0d0d8bfa35b0828cbf57bfd4519fc170ddfa6c2befe312033e1e99dd319` |
| After patching | 3,712,548,864 | `1a77157f9abdab0eaf7ea02b45263c16` | `9691656cb8339f8607f2957e6c76cdf71fd22d63a976d3270a544519129f6fe0` |

## How to patch

Keep your original file; the patch makes a new one. You need about 4 GB of free space.

- **With a window:** open [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases), choose the Japanese disc as the original file and `PachiPara14-EN-v1.4.xdelta` as the patch, then apply.
- **Command line:**
  ```
  xdelta3 -d -s "Pachi Para 14 - Kaze to Kumo to Super Umi in Okinawa (Japan).iso" "PachiPara14-EN-v1.4.xdelta" "Pachi Para 14 (English) v1.4.iso"
  ```

Start the game from the beginning rather than from an emulator save state made with the Japanese version: save states keep the old text.

## Tested, and not tested

Tested in the PCSX2 emulator, from a fresh start: title screen, main menu, option and extras screens, all videos, the Super Sea pachinko machine with its menus, the pause menu pages, and the story from the character screens to the end of the shower room scene, including a story save loaded again after a restart.

A player also ran v1.0 on a real PlayStation 2 Slim (with OPL) for about three hours without problems, and won the first pachinko match. The same player then carried on for a couple of hours with v1.1 from the v1.0 save.

For v1.1, the shop buttons, two of the script pages and the Water item were checked in the emulator. The school sign, the train plate and the hand-over question were not seen in their own scenes.

The signs changed in v1.2 and v1.3 were compared with the Japanese pictures, but not seen in their own scenes.

For v1.4, all the redrawn pictures were checked again against the Japanese ones. The Massage sign was seen in its own scene in the emulator. The Yamanoue Inn poster was seen there too, but too blurry to read, so its lettering was checked by placing the finished picture on the wall with the game's own map data. The other three signs were compared with the Japanese pictures only.

**Not tested:**

- most of the story after that point, the other chapters and the endings
- pachinko jackpots, and most of the pachinko inside the story
- most shops and minigames as you reach them in normal play. The test shops were opened with a test tool, not by walking into a shop and holding the button
- v1.4 on a real PlayStation 2

## Left in Japanese on purpose

- Small or moving street signs and real shop signs in the videos, and the Mawaskes logo
- The maker's logo, some tiny signs on buildings, small print on a few magazine pages, notices and pamphlets, brush writing on wall hangings, and the real machine's name printed on the pachinko machine

Some staff names in the credits are best guesses, because Japanese names can be read in more than one way.

## Credits

Unofficial and free. The game belongs to its owners. This patch contains no full copy of the game, and you need your own disc to use it. Please don't share the patched `.iso`.
