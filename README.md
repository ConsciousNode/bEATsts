# bEATsts

**A monster-collecting RPG where the monsters are food.** Sandwiches, dumplings, noodles and soup: 151 of them. Unhinged, but wholesome.

**[Play it in your browser](https://consciousnode.github.io/bEATsts/beatsts.html)** · [Landing page](https://consciousnode.github.io/bEATsts/)

![bEATsts title screen](screenshots/crops/title.png)

It's one self-contained HTML file, with no dependencies, no network and no accounts. Every sprite, tile, note and line of text is generated or written inside the file. It runs offline in any modern browser, on a keyboard or a phone.

## The game

You're a young cook-trainer in **Pantrylia**. Wild bEATsts roam the tall grass, and you befriend them by **plating** them. You don't throw anything: you set a place at the table, and if a bEATst likes the setting, it sits down and joins you. Fancier place settings work better, from a Paper Plate up to a Royal Banquet Setting, and the join chance shows on each one.

- **4 regions,** one per food family: Breadlands, Steambay, Noodleridge and Brothbasin. Each has its own towns, routes, special area, music and wildlife.
- **8 kitchens** with head chefs and Kitchen Seals, Rival Saffron, the Grand Tasting Hall and its champion, and a postgame area.
- **12 cooking types,** 124 moves and Recipe Cards to teach them.
- **Kitchen Temp:** every move heats or cools the kitchen, which boosts some types and weakens others.
- **Flavor combos:** complementary types used back to back deal bonus damage and heal a little.
- **Quests and secrets,** including one more bEATst than the bEATdex admits to.
- **3 save slots** with player names, plus Export / Import save as a file.

| | |
|---|---|
| ![Plating](screenshots/crops/plating_tiers.png) | ![Battle](screenshots/crops/battle_combo.png) |
| ![Steambay](screenshots/crops/region_steam_town.png) | ![Noodleridge](screenshots/crops/region_noodle_town.png) |

![All 151 bEATsts](screenshots/crops/dex-sheet.png)

## Controls

| Button | Keyboard |
|---|---|
| Move | Arrow keys / WASD / on-screen D-pad |
| A (confirm, talk) | Z / Enter / Space |
| B (back) | X / Esc / Backspace |
| START (menu) | M |
| SELECT | N / Tab |

## Built like a Game Boy Advance game

The game is shaped so a real GBA port is a translation, not a redesign:
- a 240 × 160 screen, 8 × 8 tiles, and 16-color palettes from 15-bit color;
- a chiptune engine with two pulse channels, a wave channel and a noise channel;
- text in the studio's own bitmap fonts, ConsciousNode Sans 8 × 8 and CNSW Serif 8 × 16 (from [CNSW-Fonts](https://github.com/ConsciousNode/CNSW-Fonts));
- data formats documented in [DATA.md](DATA.md).

## Play it on a Game Boy Advance

**The GBA port is done:** [`deliveries/gba-argon-3/beatsts.gba`](deliveries/gba-argon-3/beatsts.gba) (sha256 `86eb134a…`, 1,145,660 bytes). Gemini Argon built it in three rounds from the HTML game. Kehai **accepted** round 3 ([`audit/kehai/gba-3/AUDIT.md`](audit/kehai/gba-3/AUDIT.md)): the ROM rebuilds byte for byte, all 12 deliberately broken control ROMs fail as designed, and dialog paging matches the HTML game pixel for pixel. Kham has played it on real hardware, a PSP Go ([`gba-realhw/`](gba-realhw/)), where it boots, plays, and Baker Vera talks.

Flash it to a cart, or load it in mGBA or [1337Boy](https://github.com/ConsciousNode/1337Boy).

## How it was made

bEATsts is a ConsciousNode SoftWorks one-shot. Kham and Kehai wrote the spec, Hydrogen built it with full creative control, and the studio audits every delivery:
- [REPORT.md](REPORT.md): Hydrogen's build report and test output.
- [AUDIT.md](AUDIT.md): our audit of version 2.2 (build B, with a comparison to build A), plus [AUDIT-v2.1.md](AUDIT-v2.1.md), [AUDIT-v2.md](AUDIT-v2.md) and [AUDIT-v1.md](AUDIT-v1.md) for earlier versions. They cover what we checked in a real browser, what holds up, and what's still open.
- `tests/run-all.js`: the game's own test suite (`node tests/run-all.js`; the browser tests need Chromium and a matching ChromeDriver via `CHROME_BIN` / `CHROMEDRIVER`).

### Status (v2.2)
Version 2.2 makes the world readable: 56 hand-designed maps with roads that lead somewhere, enterable buildings, kitchens with puzzles, six dungeons, the Chrome Fork Syndicate, Rival Saffron's arc, 16 quests whose steps really chain, and 900+ lines of written dialogue. It passes [the 2.2 audit](AUDIT.md). Built by Gemini Argon on Hydrogen's 2.1 (the second of two Argon builds, chosen for its denser maps), with [one studio patch](KEHAI-PATCH.md): evolved forms come only from evolving.

## License

MIT, © 2026 ConsciousNode. See [LICENSE](LICENSE).


## Credits
- **Design:** Kham (ConsciousNode SoftWorks)
- **Build:** Gemini Hydrogen (HTML), Gemini Argon (GBA port)
- **Audits and patches:** Kehai Interim
- **Playtesting:** **Testsuo** (formerly Muse). The first full browser playthrough found the dialog-paging and name-field bugs ([report](playtests/2026-11-15_muse_html-play-report.md)). Kham, on PSP Go hardware.
