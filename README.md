# Kim Kaphwan - ITF Taekwon-Do Style

A M.U.G.E.N character based on **Kim Kaphwan** from the King of Fighters series, featuring ITF (International Taekwon-Do Federation) style adaptations and enhancements.

---

## Character Introduction

**Kim Kaphwan** (김갑환) is a virtuous Taekwon-Do master from the Fatal Fury and King of Fighters series. Known for his strict moral code and dedication to justice, he fights to reform criminals through martial arts. This edition presents Kim in an ITF Taekwon-Do style with expanded move sets and EX mode variations.

### Character Storyline (from King of Fighters)

Kim Kaphwan is a renowned Taekwon-Do master who believes in rehabilitating criminals through martial arts rather than punishment. He has appeared in multiple King of Fighters tournaments, often teaming with Chang Koehan and Choi Bounge—two former criminals he took under his wing to reform. His fighting style emphasizes powerful kicks, aerial techniques, and the iconic Phoenix Kick (Hou ou Kyaku) super moves.

---

## Original Creators

| Role | Name | Alias |
|------|------|-------|
| **Original Programmer** | David Demianoff | CCIRocky, Ironmugen |
| **Editor / ITF Edition** | Mugen ITF | — |

The base character was created by CCIRocky (David Demianoff) with solid programming. Mugen ITF selected this version for its quality and added new moves while improving existing ones using sprites from the original SFF file.

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture, fight mode, skills, and animation analysis |
| [docs/TRANSLATION.md](docs/TRANSLATION.md) | Translation table for Portuguese and other non-English comments |
| [docs/log.md](docs/log.md) | Creator history logs and feature journals |
| [movelist.txt](movelist.txt) | Detailed move list with tricks and priority |
| [EX mode infos.txt](EX%20mode%20infos.txt) | EX mode behavior and move changes |

---

## File Structure

```
kim_itf/
├── kim_itf.def          # Character definition (points to coding/)
├── coding/              # Main logic and animation files
│   ├── kim.cns          # Core states, physics, intros
│   ├── kim.cmd          # Commands and input bindings
│   ├── kim.air          # Animation definitions
│   ├── attacks.cns      # Basic and special attacks
│   ├── specials.cns     # Special move states
│   ├── hypers.cns       # Super/Desperation moves
│   ├── misc.cns         # Throws, power charge, misc
│   └── common1.cns      # Common states (guard, hit, etc.)
├── files/               # Sprites, sounds
├── pal/                 # Color palettes
└── docs/                # Documentation
```

---

## Version History

- **Beta 1** — 14/07/2004  
- **Beta 2** — 30/08/2004  
- **Beta 3** — 04/01/2005  
- **Update** — 07/11/2006 (sparks, hitdef fixes, recovery, KOF XI throw, EX mode stance)

---

## License

This character is released under the **Creative Circle License** as an edition from the original author. See the license section at the end of this document.

---

## Creative Circle License

This work is a derivative edition based on the original Kim Kaphwan character by CCIRocky (David Demianoff). The ITF Taekwon-Do style edits and additions are by Mugen ITF.

**Creative Circle License** — This character may be used, modified, and distributed within the M.U.G.E.N community under the terms of the Creative Circle License. Credit must be given to the original author (CCIRocky / David Demianoff) and the editor (Mugen ITF). Commercial use may require additional permissions from the respective creators.

*SNK, Playmore, and Eolith hold rights to the King of Fighters franchise and Kim Kaphwan. This is a fan-made M.U.G.E.N character.*
