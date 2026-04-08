# VGC Team Report Template — Pokemon Tournament Team Submission Guide

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Last Commit](https://img.shields.io/github/last-commit/twjojo/vgc-team-report-template)
![Stars](https://img.shields.io/github/stars/twjojo/vgc-team-report-template)

A standardized template and writing guide for **VGC team reports** — the written documents competitive Pokémon players submit to explain their team's strategy, EV spreads, and tournament decisions. Covers Regulation G (2025 season).

---

## What Is a VGC Team Report?

A team report is a written breakdown of your tournament team. Players submit these to:
- **Major tournament coverage** (Nugget Bridge, Pokémon Underground, Limitless)
- **Community sharing** (Reddit r/VGC, Discord servers)
- **Personal documentation** after significant placements

A strong team report documents not just *what* your team is, but *why* each choice was made — EV benchmark reasoning, lead combinations, match-up plans against specific meta threats.

---

## Template Structure

```
/team-report-template/
├── TEMPLATE.md          ← Full blank team report template
├── EXAMPLE.md           ← Filled example using a Regulation G team
├── ev-benchmark-guide.md ← How to explain EV spread choices
├── matchup-table.md     ← Matchup grid template
└── README.md
```

---

## Full Team Report Template (`TEMPLATE.md`)

```markdown
# [Team Name] — VGC [Year] Team Report
**Tournament:** [Event Name, e.g., NAIC 2025]
**Final Record:** [e.g., 7-2, Top 16]
**Format:** Regulation G (Double Battles, Level 50)
**Author:** [Your name / handle]
**Date:** [YYYY-MM-DD]

---

## Team at a Glance

| Pokémon | Item | Ability | Tera Type | Nature | EVs |
|---------|------|---------|-----------|--------|-----|
| [Name] | [Item] | [Ability] | [Type] | [Nature] | [HP/Atk/Def/SpA/SpD/Spe] |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |

---

## Team Building Process

### Step 1 — Core Concept
[Explain the central strategy: what win condition you built around, and why you chose it for this specific tournament/meta.]

### Step 2 — Restricted Choice
[Why did you choose this restricted Pokémon? What does it enable that others don't?]

### Step 3 — Support Structure
[How did you build around the core? What roles were you looking to fill?]

### Step 4 — Final Adjustments
[What last-minute changes did you make before the tournament?]

---

## Pokémon Breakdown

### [Pokémon Name] @ [Item]
**Ability:** [Ability] | **Tera Type:** [Type] | **Nature:** [Nature]
**EVs:** [HP] HP / [Atk] Atk / [Def] Def / [SpA] SpA / [SpD] SpD / [Spe] Spe

**Moves:**
- Move 1
- Move 2
- Move 3
- Move 4

**EV Spread Reasoning:**
[Explain each benchmark the spread is targeting. Be specific — e.g., "252 HP / 132 Def to survive Adamant Koraidon's Collision Course from full HP"]

**Role on the team:**
[What does this Pokémon do? What leads does it pair with?]

**Tera Type Reasoning:**
[When do you Terastallize? What does it enable defensively or offensively?]

---

*(Repeat the above block for all 6 Pokémon)*

---

## Lead Combinations

### Primary Lead: [Pokémon A] + [Pokémon B]
**When to lead this:** [Describe the game state where this lead is correct]
**Turn 1 plan:** [What are you doing on turn 1?]
**Win condition:** [How does this lead win the game?]

### Secondary Lead: [Pokémon C] + [Pokémon D]
[Same format]

---

## Matchup Chart

| Opponent Team / Archetype | Favored / Even / Unfavored | Key Leads | Strategy Notes |
|--------------------------|---------------------------|-----------|----------------|
| Miraidon Electric Terrain | Favored | | |
| Koraidon Sun Tailwind | Even | | |
| Kyogre Rain | Unfavored | | |
| Trick Room Ursaluna | Favored | | |
| Calyrex-Shadow Offense | Even | | |

---

## Tournament Report

### Round 1 — vs [Opponent] ([W/L])
[Brief description of the game, key turn decisions, what went right/wrong]

*(Repeat for each round)*

---

## Closing Thoughts

**What worked:** [Honest assessment of team strengths]
**What I'd change:** [Specific improvements for future tournaments]
**Credits:** [Teammates, testers, inspiration sources]
```

---

## EV Benchmark Explanation Guide

Good team reports explain *why* each EV number exists. Use this framework:

### Offensive Benchmarks (attacking EVs)
```markdown
"[EV] Attack EVs with [Nature] to guarantee OHKO on [Target] at full HP"
"[EV] SpA EVs to 2HKO [Target] through [Item] after [Chip condition]"
```

### Defensive Benchmarks (bulk EVs)
```markdown
"[EV] HP / [EV] Def to survive [Attacker]'s [Move] from full HP"
"[EV] HP / [EV] SpD to survive Modest Kyogre's Water Spout at full HP in Rain"
"[EV] HP to maximize Sitrus Berry recovery (divisible by 4, odd HP total)"
```

### Speed Benchmarks
```markdown
"[EV] Speed EVs to outspeed max Speed [Target] (reaches [X] Speed at Lv50)"
"0 Speed EVs / 0 IV to move first under Trick Room (reaches [X] Speed)"
"[EV] Speed EVs to speed creep standard [X] EV [Nature] [Target]"
```

---

## Example Report Excerpt (`EXAMPLE.md`)

### Koraidon @ Life Orb
**Ability:** Orichalcum Pulse | **Tera Type:** Fire | **Nature:** Adamant
**EVs:** 4 HP / 252 Atk / 252 Spe

**EV Spread Reasoning:**
- 252 Atk / Adamant: Guarantees OHKO on 252 HP Amoonguss with Collision Course under sun (calculates to 114–135%)
- 252 Spe: Outspeeds everything up to base 135 unboosted. Ties with opposing Koraidon.
- 4 HP: Filler — no specific bulk benchmark targeted with this spread.

**Tera Type Reasoning:**
Tera Fire under sun turns Flare Blitz into a 2× STAB move, reaching 270 effective BP with Life Orb and sun. Used primarily against Fairy-heavy teams or when needing guaranteed fire coverage vs. Amoonguss.

---

## How to Submit Your Report

### Option A — Fork This Repo
1. Fork `vgc-team-report-template`
2. Copy `TEMPLATE.md` → rename to `[your-team-name].md`
3. Fill in all sections
4. Submit a PR to add to the community reports directory

### Option B — Community Platforms
- **r/VGC** — Post with flair "Team Report"
- **Nugget Bridge** — Submit via the forum team report section
- **Pokémon Underground Discord** — #team-reports channel
- **Limitless VGC** — Submit after placing Top 8+ at a major

---

## Related Resources

- [VGC competitive strategy guides and EV calculators](https://pokestats.cc/guides) — Use the EV optimizer and damage calculator to verify your spread benchmarks before writing them into your report
- [Smogon Damage Calculator](https://calc.pokemonshowdown.com) — Cross-check damage calcs referenced in your report

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to improve the template, add example reports, or contribute translated versions.

---

## License

MIT License. All contributed team reports remain the intellectual property of their authors.
