# Procedural Generation And AI

## Procedural Philosophy

Solaris is simulation-first. Procedural stories should emerge from interacting systems, not from long scripted chains that ignore the current state.

Authored content still matters. Designers author modules, tags, archetypes, actions, pressures, and response patterns. The generator composes them.

## Generator Layers

| Layer | Generates | Inputs |
|---|---|---|
| galaxy | regions, lanes, hazards, chokepoints | seed, density, pacing targets |
| civilization | AI identities, origins, ambitions | galaxy position, contrast rules |
| planet | archetypes, resource profiles, local tensions | system state, environment tags |
| politics | factions, grievances, reform pressure | cohorts, institutions, history |
| diplomacy | interests, claims, trust networks | AI identity, routes, borders |
| shocks | disruptions and opportunities | pressure budget, neglected risks |
| discoveries | anomalies, ruins, knowledge prompts | survey protocol, region tags |
| market | orders, shortages, currency pressure, contracts | production, reserves, routes, diplomacy |

## Content Module Shape

| Field | Description |
|---|---|
| module_id | stable ID |
| category | origin, faction, shock, anomaly, action, doctrine |
| tags | activation and interaction tags |
| prerequisites | required state |
| blockers | incompatible state |
| weight | generator probability |
| pressure_vector | politics, economy, routes, diplomacy, war, ecology |
| outcomes | possible state changes |
| ai_considerations | how AI evaluates it |
| ui_requirements | alerts, panels, explanations |

## Emergent Event Pattern

An event is a diagnosis plus a decision, not a random story popup.

| Step | Requirement |
|---|---|
| detect pressure | system identifies a meaningful instability |
| select frame | content module gives it name and context |
| expose causes | UI shows why it happened |
| offer responses | actions use normal cost/risk rules |
| resolve into state | outcome changes tags, factions, resources, routes |
| remember | diplomacy and politics retain history |

## Shock Budget

The director may introduce shocks, but it must obey pressure budgets.

| Budget | Purpose |
|---|---|
| internal | faction splits, succession, corruption, reform crisis |
| external | neighbor aggression, migration wave, market disruption |
| spatial | hazard bloom, route collapse, discovery danger |
| economic | scarcity, price spike, trade failure |
| military | raids, border escalation, arms race |

No shock should invalidate the player's previous decisions without readable causes.

## AI Principles

AI civilizations use the same rules as the player.

| Principle | Requirement |
|---|---|
| visible motive | diplomacy shows why an AI wants something |
| bounded competence | AI follows priorities and can make identity-consistent mistakes |
| no hidden economy by default | bonuses are difficulty tuning, not core behavior |
| inspectable plans | debug tools show budgets, goals, fears, and blockers |
| same action contract | AI uses player-facing actions where possible |

## AI Strategic Loop

1. Evaluate survival, legitimacy, routes, economy, threats, ambitions.
2. Choose strategic posture.
3. Allocate attention and budgets.
4. Select actions.
5. Re-evaluate after strategic tick or major event.

## AI Market Behavior

AI civilizations use the [Galactic Market](11-Galactic-Market) as sovereign actors, not as omniscient arbitrage machines.

| Behavior | Trigger | Player-facing explanation |
|---|---|---|
| build reserves | import dependence, war risk, unstable route | "Stockpiling before expected disruption" |
| place standing procurement | recurring deficit or fleet buildup | "Buying to satisfy forecast demand" |
| export surplus | reliable surplus and safe routes | "Selling regional excess" |
| defend currency | falling confidence and available reserves | "Spending reserves to support convertibility" |
| impose capital controls | reserve collapse, sanctions, currency attack | "Restricting exchange access to slow outflows" |
| manipulate market | coercive, mercantile, or secretive personality | "Attempting to corner or distort supply" when detected |
| use OTC | secrecy need, sanctions, strategic dependency | "Bypassing public exchange" when discovered |
| seek host charter | high hosting score and diplomatic ambition | "Competing to host the exchange" |
| crisis intervention | shortage, debt panic, delivery freeze | "Emergency rationing, reserve release, or auction" |

AI market decisions must be traceable to real inventory, route access, currency state, diplomatic access, and risk tolerance.

## AI Personalities

Personalities are weight sets derived from identity modules.

| Personality axis | Low | High |
|---|---|---|
| risk tolerance | consolidates | gambles |
| trust | verifies everything | forms coalitions |
| coercion | avoids force | threatens early |
| expansion | develops core | claims frontier |
| ideology | pragmatic | missionary |
| secrecy | transparent | covert |
| resilience | adapts | doubles down |

## AI Debug Output

Design and QA builds must expose:

- current strategic posture;
- top five goals;
- top five fears;
- route dependencies;
- faction pressures;
- diplomatic memories;
- action candidates rejected and why;
- resource bottlenecks;
- war objective logic.
- market orders, reserves, currency defense, and OTC exposure.

## Procedural Quality Tests

| Test | Pass condition |
|---|---|
| repeatability | same seed and choices produce same generated content |
| variety | neighboring campaigns produce different strategic problems |
| coherence | generated factions and shocks match current state |
| agency | player has at least two viable responses to major pressure |
| traceability | UI can explain generator-selected events |
