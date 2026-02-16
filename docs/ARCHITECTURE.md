# Kim ITF — System Architecture Analysis

This document provides a detailed analysis of the character's fight mode system, skills, and animation architecture.

---

## 1. Fight Mode System

### 1.1 Mode Toggle (var(59))

| var(59) | Mode | Stand Animation | Description |
|---------|------|-----------------|-------------|
| 0 | Normal | Anim 0 (KOF96 style) | Classic Kim stance |
| 1 | EX Mode | Anim 1 (KOF XI style) | Alternate stance, different move properties |

**Toggle:** Press START during taunt or intro to switch modes. Mode persists per fight (not per round).

### 1.2 State File Layout

| File | Purpose |
|------|---------|
| `kim.cns` | Core states: stand, jump, run, intros, taunt, dodges |
| `attacks.cns` | Basic attacks, normals, combos |
| `specials.cns` | Special moves (Hien Zan, Hangetsu Zan, etc.) |
| `hypers.cns` | Desperation/Super moves (Hou ou Kyaku, etc.) |
| `misc.cns` | Throws, power charge, hit states, AI helpers |
| `common1.cns` | Guard, hit, recovery, common MUGEN states |

---

## 2. Core State Architecture

### 2.1 Movement States (kim.cns)

| State | Name | Type | Notes |
|-------|------|------|-------|
| 0 | Stand | S | var(59) switches anim 0/1 |
| 40 | Jump Start | S | Long jump input handling |
| 50 | Jump Up | A | Air physics |
| 950 | Short Jump | A | Hold up during jump |
| 52 | Jump Land | S | Landing recovery |
| 100–102 | Run | S | Forward run cycle |
| 105–106 | Run Back | A→S | Back hop |
| 15 | Crouch Walk | C | Hold down+forward |

### 2.2 Intro States

| State | Opponent Trigger | Animation |
|-------|------------------|-----------|
| 191 | Default | Basic intro |
| 192 | Iori, Yamazaki, Kusanagi, Geese, Billy | Rival intro |
| 193 | Eiji, Jin Chonshu, Jin Chonrei, K9999 | Rival intro 2 |
| 194 | Ryo, Takuma, Laurent, Kim (team) | Friendly intro |
| 195 | Taunt | Taunt anim |
| 196 | Default (timeout) | Taunt anim |

### 2.3 Dodge States (KOF98 style)

| State | Direction | Notes |
|-------|-----------|-------|
| 360 | Backward | NotHitBy AA, AP; PowerAdd on counter |
| 361 | Forward | VelSet x=5; AfterImage |

---

## 3. Special Move Architecture

### 3.1 Special Move State Mapping

| Move (JP) | Command | State (Normal) | State (EX) | Notes |
|-----------|---------|----------------|------------|-------|
| Hien Zan | Hold D, U + A/B | 1000 / 1005 | 1020 / 1025 | Anti-air somersault |
| Hangetsu Zan | QCB + A/B | 1200 / 1205 | 91200 / 91205 | Moon kick |
| Hishou Kyaku | (air) QCF + A/B | 1300 / 1305 | 1380 / 1385 | Flying kick |
| Ryusei Kyaku | Hold B, F + A/B | 1600 / 1605 | 1650 | Slice to axe kick |
| Kuusajin | DPF + X/Y | 1100 / 1105 | — | Spin kick |
| Haki Kyaku | D,D + A/B | 1500 / 1501 | — | Low kick, cancelable |
| Sanren Geki | QCB + X/Y | 1400 / 1450 | 1499 | Chain combo |
| Genocide Cutter | F,D,DF + A | 991030 | 992030 | ITF-added |
| Teleport | F,D,DF + Z / B,D,DB + Z | 9999 / 8888 | — | ITF-added |
| Tora Rejong | F,D,DF + B | 2412 | 99230 | ITF-added |
| Yop Joelho + Tora Dolio | D,DF,F + B | 5555 | — | ITF-added |
| Tora Dolio | Hold B + B | 2311 | — | ITF-added |
| Dolio (circular) | D,DF,F + Y | — | 2312 | ITF-added |
| Nelio Chagi | F + A | 241 | — | Overhead |

### 3.2 Counter-Party States (Opponent Hit Reactions)

| p1 State | p2 State | Description |
|----------|----------|-------------|
| 2005, 2205, 2305, 2405, 2505 | 2050 | Hou ou Kyaku hit (standing) |
| — | 2051 | Hou ou Kyaku hit (stagger) |
| — | 2052–2055 | Hou ou variants |
| 810–816 | 815–816 | Throw A (Kubikime Otoshi) |
| 820–826 | 825–826 | Throw B (Sakkyaku Nage) |

---

## 4. Hyper / Desperation Move Architecture

### 4.1 Hou ou Kyaku Family

| Move | State (Ground) | State (Air) | Power | var(59) |
|------|----------------|-------------|-------|---------|
| Hou ou Kyaku DM | 2000 / 2400 | 2010 / 2410 | 1000 | 0 / 1 |
| Hou ou Kyaku SDM | 2200 / 2500 | 2210 / 2510 | 2000 | 0 / 1 |
| Hou ou Kyaku HSDM | 2300 | — | 3000 | — |
| Hou ou Tenbu Kyaku | 2100 | — | 1000 | — |

### 4.2 State Flow (Hou ou Kyaku DM)

```
2000 (start) → 2001 (air) → 2002 (land) / 2003 (guard)
                ↓
            2005 (hit) → 2006 (air) → 2007 (land)
```

### 4.3 Animation Counter-Parties

| Kim Anim | Opponent Anim | Context |
|----------|---------------|---------|
| 2000–2007 | 5002, 5007, 5012, 5017 | Hou ou DM/SDM hit |
| 2100–2106 | — | Hou ou Tenbu Kyaku |
| 2200–2207 | — | Hou ou SDM |
| 2300–2307 | — | Hou ou HSDM (Real Bout style) |
| 2400–2406 | — | EX Hou ou DM |
| 2500–2506 | — | EX Hou ou SDM |

---

## 5. Basic Attack State Ranges

### 5.1 Standing

| State | Move | var(59) |
|-------|------|---------|
| 200–209 | Punches (weak, medium, strong) | 0/1 |
| 210–241 | Kicks (weak, strong, forward) | 0/1 |
| 245, 247 | Forward + weak punch/kick | — |
| 280–285 | EX standing kicks | 1 |
| 300, 99286 | Standing CD / Miro Tchagui | 0/1 |

### 5.2 Crouching

| State | Move |
|-------|------|
| 400–421 | Crouch punches |
| 410–430 | Crouch kicks |
| 2285 | New sweep (ITF) |

### 5.3 Air

| State | Move | var(59) |
|-------|------|---------|
| 600–620 | Air punches | — |
| 610–635 | Air kicks | — |
| 9611 | Triple flying kick | 1 |
| 6635, 7735 | Strong flying kick/punch | — |

---

## 6. Animation File Structure (kim.air)

### 6.1 Animation Groups

| Range | Purpose |
|-------|---------|
| 0–11 | Stand, turn, crouch |
| 15–21 | Crouch walk, walk |
| 40–47 | Jump, land |
| 100–110 | Run |
| 120–155 | Guard |
| 170–199 | Win, intro, taunt |
| 200–247 | Basic attacks |
| 300–400 | CD, specials |
| 500–520 | Hit/knockdown |
| 600–650 | Air attacks |
| 800–836 | Throws |
| 1000–1650 | Specials |
| 2000–2510 | Hypers |
| 5000–5210 | Hit states |
| 7000+ | Explod/effects |

### 6.2 Clsn2 (Collision) Usage

- `Clsn2default: 1` or `2` — collision box count
- `Clsn2[0]`, `Clsn2[1]` — hit/hurt box coordinates
- Per-action `Clsn2:` overrides for specific frames

---

## 7. Variable Reference

| Variable | Purpose |
|----------|---------|
| var(5) | Long jump flag |
| var(9) | AI active (1=on) |
| var(12) | Projectile hit slowdown |
| var(15) | Enemy detection (rival intros) |
| var(22) | Lock (prevents new moves) |
| var(59) | EX mode / stand (0=normal, 1=EX) |
| sysvar(1) | Jump direction |
| IntPersistIndex | 59 |
| FloatPersistIndex | 40 |

---

## 8. Command → State Priority (kim.cmd)

Commands are evaluated in `[Statedef -1]` order. Higher-priority moves (e.g. HSDM) are checked before DM. Trigger conditions include:

- `statetype` (S/C/A)
- `stateno` (current state)
- `animelem` (animation element)
- `movecontact` / `movehit`
- `power` (meter)
- `var(59)` (EX mode)

---

## 9. Opponent-Specific Behavior

### 9.1 Intro Triggers (p2name / p4name)

- **192:** Iori Yagami, Ryuji Yamazaki, Kusanagi, Geese Howard, Billy Kane
- **193:** Eiji Kisaragi, Jin Chonshu, Jin Chonrei, K9999
- **194:** Ryo Sakazaki, Takuma Sakazaki, Laurent Demianoff, Kim Kaphwan (team)

### 9.2 Enemy Detection (var(15) = 1)

Same list as intro triggers; used for special win pose (state 183).
