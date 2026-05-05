# Solaris Design Bible

Solaris is a working-title PC single-player real-time-with-pause 4X and grand-strategy game about building an interstellar civilization whose founding identity changes what the player can do.

The game uses Stellaris as a research reference for genre lessons, not as an IP template. Solaris must use original terminology, factions, resources, lore, user interface framing, and systemic structure where possible.

## Player Promise

Create a civilization with a concrete political, biological, and historical identity. Expand into space, govern worlds, negotiate, fight, trade, reform, fracture, and adapt as that identity collides with the material reality of a living galaxy.

The central promise is not "win the galaxy." The promise is "watch a civilization become something under pressure, and decide what it is allowed to become."

## Core Pillars

| Pillar | Meaning | Design consequence |
|---|---|---|
| Civilization as verbs | Creation modules unlock and restrict actions | Every origin, body plan, ethos, institution, and taboo must change available decisions |
| Open-ended pressure | The campaign has no hard victory race | Internal politics, logistics, diplomacy, and shocks must keep producing hard choices |
| Strategic governance | Planets are governed, not tile-optimized | Population is aggregated into cohorts and managed through development models and interventions |
| Space as routes | Space is a network, not only a map to paint | Exploration, logistics, chokepoints, hazards, trade, and supply are first-class systems |
| Same-rules galaxy | AI civilizations use player-facing systems | AI decisions need readable motives, debug visibility, and coherent personalities |
| Simulation-first emergence | Stories come from interacting systems | Use authored modules and tags to shape emergent outcomes without scripted rails |

## Reading Order

1. [Research Dossier](00-Research-Dossier)
2. [Core Simulation](01-Core-Simulation)
3. [Civilization Creation](02-Civilization-Creation)
4. [Planet Governance](03-Planet-Governance)
5. [Space Layer](04-Space-Layer)
6. [Economy And Progression](05-Economy-And-Progression)
7. [Politics Diplomacy Warfare](06-Politics-Diplomacy-Warfare)
8. [Procedural Generation And AI](07-Procedural-Generation-And-AI)
9. [UI UX](08-UI-UX)
10. [V1 Content Catalogs](09-V1-Content-Catalogs)
11. [Galactic Market](11-Galactic-Market)
12. [Naming Branding IP Review](10-Naming-Branding-IP-Review)
13. [UI Charter](12-UI-Charter)

## Product Shape

| Topic | V1 decision |
|---|---|
| Platform | PC |
| Mode | Single-player |
| Time | Real-time with pause and speed controls |
| Campaign structure | Open-ended simulation |
| Victory condition | No hard victory condition in v1 |
| Primary pressure | Internal politics |
| Supporting pressure | External shocks and player-authored ambitions |
| Population model | Demographic cohorts |
| Economy model | Regional flows plus trade-route logistics |
| Market model | Real commodity exchange with physical delivery, empire currencies, OTC contracts, and no synthetic goods |
| Combat model | Strategic automated battles |
| Interface model | Galaxy map plus dashboards |
| Content model | Data-driven modules, tags, schemas, and generator rules |
| Title status | Solaris is a working title |

## Implementation Notes

This wiki is a design bible, not an engine implementation. It intentionally specifies data shapes, rule contracts, UI behavior, and test cases while leaving engine choice open.

All public-facing names in this wiki are provisional until the naming and IP review is completed.
