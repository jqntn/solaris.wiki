# Research Dossier

## Purpose

This page records the Stellaris research used to inform Solaris. It is not a feature-copy list. The goal is to identify durable genre lessons, known failure modes, and design opportunities for an original systemic space 4X.

## Reference Sources

| Source | Relevant observations |
|---|---|
| [Paradox Stellaris overview](https://www.paradoxinteractive.com/games/stellaris/about?lang=en) | Stellaris presents itself around exploration, advanced diplomacy, interstellar warfare, procedural galaxies, empire customization, and player-directed civilization identity. |
| [Steam store page](https://store.steampowered.com/app/281990/Stellaris/) | Store tags and description reinforce the blend of 4X, grand strategy, real-time with pause, sandbox, simulation, diplomacy, military play, procedural generation, and modding. |
| [Paradox BioGenesis and 4.0 Phoenix release](https://www.paradoxinteractive.com/media/press-releases/press-release/biogenesis-expansion-and-free-4-0-phoenix-update-available-now-for-stellaris) | The 4.0 update focused on core-system refinement, population and trade performance, and smoother large-galaxy play. |
| [Steam Dev Diary 370 mirror](https://store.steampowered.com/news/posts/?appids=281990&enddate=1742558420&feed=steam_community_announcements) | Stellaris 4.0 moved toward grouped population and workforce to reduce late-game calculation pressure and streamline planetary management. |
| [Stellaris Dev Diary 410 discussion](https://www.reddit.com/r/Stellaris/comments/1qwjfh7/stellaris_dev_diary_410_43_performance_comparisons/) | Later performance discussion highlights the long-term risk of per-unit population, planet, ship, and economy simulation at galaxy scale. |

## Stellaris Strengths To Learn From

| Strength | Why it works | Solaris response |
|---|---|---|
| Strong empire fantasy | The player starts by defining species, ideology, government, and origin | Civilization creation must be the main action generator |
| Early exploration | Science ships, anomalies, first contacts, and ruins make the early game feel authored inside a procedural galaxy | Solaris space exploration must produce new capabilities, dilemmas, and politics hooks |
| Procedural replayability | Different starts, neighbors, discoveries, and galaxy layouts change campaign texture | Solaris generators must combine systemic tags rather than only random rewards |
| Grand-strategy layering | Economy, diplomacy, war, internal management, and technology all interact | Solaris systems must share common state instead of living as isolated minigames |
| Moddable data | Long-term replayability benefits from extensible content structures | Solaris content should use declarative data shapes and readable tags |

## Stellaris Friction To Design Against

| Friction | Risk | Solaris rule |
|---|---|---|
| Late-game micromanagement | Many worlds and populations can turn decisions into repetitive maintenance | Use cohort population, planet development models, batch decisions, and automation boundaries |
| Midgame stagnation | Once expansion slows, the player can wait for numbers to rise | Internal politics, trade exposure, faction demands, and reform pressure must intensify |
| Performance scaling | Per-pop, per-job, per-ship, and per-planet calculations become expensive | Simulate at cohort, route, fleet, and regional levels by default |
| Modifier opacity | Stacked bonuses can hide causality | UI must expose "why" chains for unrest, production, loyalty, route failure, and diplomatic behavior |
| Identity drift into bonuses | Civics and ethics can become optimization picks instead of living constraints | Every identity module must unlock actions, create forbidden moves, or change pressure sources |

## Design Opportunity

Solaris can differentiate itself by making civilization identity active over the full campaign. Instead of empire creation being mostly a start screen, the chosen origin, body form, governing ethos, institutions, and taboos should continue producing:

- available actions;
- unavailable actions;
- political constituencies;
- diplomatic assumptions;
- research agendas;
- planetary development models;
- military doctrine preferences;
- reform conflicts.

## IP Guardrails

Solaris must not reuse Stellaris-specific names, lore, species categories, resource names, event chains, factions, UI page structures, crisis concepts, or ship-component terminology. Genre-standard language such as "colony", "fleet", "treaty", "trade", "survey", and "war" is acceptable, but public-facing Solaris terms should be reviewed for distinctiveness.

## Derived Design Rules

| Rule | Design impact |
|---|---|
| Scale is a first-order design problem | No system may require individual-pop or individual-building management to remain fun |
| The map must keep changing in meaning | Routes, claims, hazards, cultures, and alliances must alter the value of space over time |
| Politics must be mechanical | Factions, institutions, legitimacy, and reforms must change actions and constraints |
| Discovery must alter the state machine | Anomalies and ruins should add capabilities, liabilities, and new agendas |
| AI must be inspectable | Same-rules AI requires clear intent labels, budget traces, and diplomatic motive summaries |

