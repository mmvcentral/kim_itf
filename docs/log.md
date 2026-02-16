# Creator History Logs & Feature Journals

This document consolidates version history, release notes, and feature journals from the original creators.

---

## Original Author: CCIRocky (David Demianoff)

### Release Timeline

| Date | Version | Notes |
|------|---------|------|
| 14/07/2004 | Beta 1 | Initial release |
| 30/08/2004 | Beta 2 | — |
| 04/01/2005 | Beta 3 | AI, HSDM, more EX moves |
| 07/11/2006 | Update | Sparks, hitdef fixes, recovery, KOF XI throw, EX stance |

### What's Done (Beta 3)

- 1 basic intro
- 3 special intros
- 1 win pose per round
- 1 special win pose for 2nd round
- Basics + requireds
- All basic attacks
- Forward + Wkick
- Forward + Wpunch
- All Kim special attacks from KOF98 (some modified)
- Hou ou kyaku DM (mix of 96 and 2K2 style)
- Hou ou kyaku SDM (same as above)
- Hou ou tenbu kyaku DM
- 2 throws

### Update (07/11/2006)

- Sparks added by Dark Saviour
- Stuff fixed in hitdef
- Fixed recovery
- Added fall on head anims
- Added KOF XI throw (kick throw) for normal mode
- Changed 2K2 diagonal followup of San Ran Geki with KOF XI anims
- Changed EX mode stance (KOF XI) and both walk anims

### Later Update

- Zipped character support
- Added turn team mode intro
- Fixed some basic attacks
- Fixed KOF-XI throw in corner

---

## Editor: Mugen ITF

### Credits (from READ ME! - ITF Taekwon-Do Style.txt)

- **Original programmer:** CCIRocky (David Demianoff)
- **Edited by:** Mugen ITF

Mugen ITF chose CCI's Kim for its good programming. New moves were added and old ones improved using existing sprites from the original SFF file.

### ITF Additions (from code comments)

- **Genocide** — F,D,DF + weak kick (var(59) = 0, 1)
- **Teleport** — F,D,DF + Z (forward), B,D,DB + Z (back)
- **Tora Rejong** — F,D,DF + strong kick (var(59) = 0)
- **Dolio Tora Rejong** — D,DF,F + strong kick (var(59) = 1)
- **Yop Joelho + Mega Tora Dolio** — D,DF,F + B (var(59) = 0)
- **Tora Dolio** — Hold back + strong kick (var(59) = 0)
- **Dolio (circular), Ti-Tchagui** — D,DF,F + strong punch (var(59) = 1)
- **Hangetsu Zan EX** — QCB + A/B (var(59) = 1) — states 91200, 91205
- **Miro Tchagui** — Back + Z (var(59) = 1) — state 99286
- **Weak punch (New Jeb)** — state 200
- **Medium punch (New straight)** — state 202
- **Medium punch close (New hook)** — states 3302, 207
- **Strong punch (New cross)** — states 203, 209
- **Neryo front leg** — state 2355
- **New sweep** — state 2285
- **Triple flying kick** — state 9611 (var(59) = 1)
- **Flying strong kick 2** — state 6635
- **Flying strong punch 2** — state 7735
- **Especial fraco (weak special)** — Hou ou hit states 2005, 2405 (var(59) = 0, 1)

---

## Special Thanks (from read!.txt)

- **Misamu** — KOF XI sprite rips
- **Dark Saviour (DS1)** — 4 extra palettes, Kim XI videos
- **Urbanism** — Other extra palettes
- **Shindio** — Random helps and suggestions
- **Sander** — Random helps, debug bios
- **Neogouki** — Joe character (inspired MUGEN interest)
- **Big Eli King** — MUGEN site hosting
- **ShinShadowH, Chloe, @ndroide, Eli** — Site hosting
- **Orochi KOF 97** — Iron Kyo bug reports
- **Rumiko** — Iron Andy review
- **Chloe, Smogon, Dreamslayer, Walt, Sion** — Support
- **Winane, Sinasta1** — Bug reports
- **SNK, Playmore, Eolith** — King of Fighters franchise

---

## EX Mode Info (from EX mode infos.txt)

EX mode is toggled by pressing START during taunt or intro. It provides:

- **Normal mode:** KOF96 stand
- **EX mode:** KOF XI stand

Move changes in EX mode include different versions of throws, basic attacks, Hien Zan, Kusajin, Sanren Geki, Hishou Kyaku, Haki Kyaku, Ryusei Kyaku, Hou ou Tenbu Kyaku, Hou ou Kyaku, Zero Hou ou Kyaku, and Shin Hou ou Kyaku. Hangetsu Zan has no EX version.

---

## Source References

- `read!.txt` — Main readme (CCIRocky)
- `READ ME! - ITF Taekwon-Do Style.txt` — ITF credits
- `EX mode infos.txt` — EX mode behavior
- Comment blocks in `kim.cmd`, `hypers.cns`, `specials.cns`, `attacks.cns`
