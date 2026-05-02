# Core Simulation

## Simulation Contract

Solaris runs as a real-time-with-pause grand simulation. The player issues orders, policies, development priorities, diplomatic proposals, and military objectives. The simulation resolves those decisions through monthly strategic ticks and shorter route/fleet ticks where needed.

## Time Model

| Layer | Cadence | Used for |
|---|---:|---|
| Moment tick | Seconds | UI updates, fleet movement interpolation, alert refresh |
| Operational tick | Days | route risk, survey progress, battle phases, construction progress |
| Strategic tick | Months | economy, politics, cohort changes, diplomacy drift, research progress |
| Era evaluation | Years | reforms, institutional strain, large shocks, AI strategy review |

The monthly strategic tick is the primary deterministic simulation boundary. Heavy calculations should be cached or distributed across monthly jobs.

## Entity Model

| Entity | Description | Key state |
|---|---|---|
| Civilization | A sovereign political actor | identity modules, institutions, claims, treaties, budgets, legitimacy |
| Region | A connected space or sector grouping | routes, supply, security, trade, governor policy |
| Star system | A node in the galaxy network | bodies, lanes, ownership, hazards, infrastructure |
| Planet | A governable world or habitat | archetype, districts, cohorts, environment, stability, outputs |
| Cohort | Aggregated population group | species form, culture, class, ideology, workforce, loyalty |
| Fleet | A strategic military/logistics grouping | doctrine, readiness, supply, mission, composition |
| Route | A trade, supply, or transit edge | capacity, exposure, hazard, security, throughput |
| Institution | Durable governing structure | mandate, legitimacy effect, unlocked actions, reform pressure |
| Faction | Political constituency | demands, support, radicalization, action hooks |
| Agenda | Long-term research or state project | inputs, discoveries, milestones, unlocks |
| Shock | Procedural disruption | scope, trigger, pressure vector, resolution paths |

## Core State Tags

Tags are the connective tissue for procedural generation, AI reasoning, UI filters, and content activation.

| Tag family | Examples | Used by |
|---|---|---|
| biology | aquatic, crystalline, photosynthetic, synthetic, swarm-bodied | habitability, institutions, diplomacy, research |
| polity | federal, dynastic, consensus, corporate, priesthood, command | factions, reforms, diplomacy, edicts |
| economy | extraction, trade, subsistence, post-scarcity, rationed, cartelized | planet models, routes, budgets |
| ideology | expansionist, isolationist, egalitarian, hierarchy, sacral, utilitarian | faction demands, treaties, doctrines |
| environment | oceanic, irradiated, fungal, high-gravity, artificial, volatile | planet outputs, hazards, migration |
| space | nebular, storm-lane, relic-zone, frontier, contested, fortified | route risk, surveying, war |
| relation | trusted, rival, dependent, feared, contaminated, ancestral | diplomacy and AI |
| pressure | unrest, scarcity, legitimacy-loss, succession, blockade, panic | alerts, shocks, reforms |

## Resource Classes

| Class | Description | UI aggregation |
|---|---|---|
| Staples | Basic life-support and industrial inputs | empire, region, planet |
| Specialists | Higher-tier goods used by advanced systems | empire and region |
| Strategic materials | Rare materials tied to map control | empire, route exposure |
| Political capital | Authority, legitimacy, trust, mandate, coercion | civilization and faction dashboards |
| Knowledge | Research progress, archives, survey data, doctrines | agenda dashboard |
| Attention | Limited command capacity for interventions | top bar and alert queues |

Resource names are final-content decisions. Systems must refer to classes until names pass IP and tone review.

## Action Shape

All player and AI actions use the same contract.

| Field | Required | Description |
|---|---|---|
| id | yes | Stable identifier |
| label | yes | Player-facing name |
| actor_scope | yes | civilization, planet, fleet, region, faction, route |
| prerequisites | yes | tags, resources, state, discoveries, permissions |
| costs | yes | resources, time, attention, risk, diplomatic cost |
| outputs | yes | state changes, unlocks, modifiers, new choices |
| risks | yes | failure modes, opposition, escalation |
| cooldown | no | time before reuse |
| ai_weight | yes | conditions that make AI value the action |
| ui_surface | yes | where the player finds and diagnoses it |

## Strategic Loop

1. Read the map through overlays, alerts, and dashboards.
2. Choose priorities: expand, stabilize, reform, research, fortify, bargain, or exploit.
3. Spend attention and resources on actions.
4. Simulation resolves economy, politics, routes, diplomacy, and military pressure.
5. New constraints and opportunities emerge.
6. Civilization identity is reinforced, challenged, or reformed.

## Save-State Requirements

The save must preserve:

- all entities and stable IDs;
- active actions and remaining time;
- route graph state;
- cohort composition and political alignment;
- faction demands and radicalization;
- AI strategy state and diplomatic memory;
- generator seeds and generated content records;
- player-facing message history required for diagnosis.

## Determinism Requirements

Given the same save, version, and seed, monthly strategic resolution must produce the same result. Non-deterministic UI animation, sound, and camera behavior must not affect simulation.

## Failure Budget

No single monthly tick should depend on unbounded per-pop, per-ship, or per-building loops. Large collections must be aggregated before calculation.

