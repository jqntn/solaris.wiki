# Economy And Progression

## Economy Goal

The Solaris economy must be readable at empire scale and meaningful at route scale. Players should make strategic choices about regions, flows, exposure, and resilience instead of managing individual jobs.

## Resource Model

| Resource class | Function | Storage |
|---|---|---|
| Food staples | biological upkeep and stability | regional and planet |
| Industrial mass | construction, repair, fleet hulls | regional |
| Energy supply | infrastructure, ships, high-tech systems | regional and empire |
| Volatiles | advanced industry and weapons | strategic stockpile |
| Rare substrates | special habitats, species needs, research | strategic stockpile |
| Civic trust | diplomacy, reforms, emergency compliance | civilization |
| Coercive capacity | enforcement, occupation, suppression | civilization and region |
| Research evidence | agenda progress and unlocks | agenda |
| Cultural memory | legitimacy, identity, faction claims | civilization and planet |

Final names can change during naming review.

## Regional Flows

Resources are produced locally, pooled regionally, and moved through routes when demand exceeds local capacity.

| Flow state | Meaning | Player response |
|---|---|---|
| surplus | region produces more than it consumes | export, store, invest, tax |
| balanced | stable local economy | maintain or specialize |
| import-dependent | needs external support | secure routes, diversify, stockpile |
| bottlenecked | production exists but throughput fails | build route capacity or reroute |
| exposed | route works but is vulnerable | patrol, treaty, fortify, insure |
| collapsing | critical needs unmet | emergency action |

## Trade Routes

Trade routes are economic, diplomatic, and military objects.

| Route stat | Meaning |
|---|---|
| capacity | maximum flow per tick |
| reliability | chance of normal operation |
| exposure | vulnerability to piracy, war, hazards, politics |
| toll pressure | cost imposed by owners or intermediaries |
| dependency | percentage of a region's needs carried through route |
| substitution | how easily flow can reroute |

## Market Behavior

Solaris should not rely on a magic global market as the default solution. The full [Galactic Market](11-Galactic-Market) is a real resource exchange: every filled physical order must be backed by stored goods, and purchased goods must move through routes before they become usable in the buyer's regional stockpile.

| Market type | Scope | Risk |
|---|---|---|
| central exchange | recognized market participants | currency risk, delivery risk, manipulation |
| local exchange | planet or region | limited variety and local capture |
| route market | connected regions | piracy, tolls, blockades, freight shortages |
| treaty market | partner civilizations | diplomatic leverage and sanctions |
| OTC contract | direct bilateral agreement | secrecy, default, scandal, enforcement |
| emergency market | crisis procurement | debt, corruption, legitimacy loss |
| black market | illegal flow | crime, sanctions evasion, faction capture |

The exchange may create prices, contracts, debt, risk, and delivery obligations. It may not create commodities.

## Progression Model

Progression uses research agendas, not a fixed tech tree. Agendas are shaped by civilization identity, discoveries, needs, institutions, and crises.

## Agenda Structure

| Field | Description |
|---|---|
| agenda_id | stable ID |
| domain | biology, governance, logistics, military, industry, culture, physics |
| premise | why this civilization can pursue it |
| inputs | research evidence, resources, discoveries, specialists |
| milestones | partial unlocks |
| breakthrough | major unlock |
| risks | ethical conflict, accident, faction response |
| repeatable | yes or no |

## Agenda Examples

| Agenda | Trigger | Unlocks |
|---|---|---|
| Frontier Autonomy Protocols | distant colonies with unrest | autonomy charters, local militias, reduced command cost |
| High-Reliability Convoys | repeated route attrition | convoy doctrine, route insurance, depot upgrades |
| Adaptive Habitat Forms | harsh-world settlement pressure | habitat retrofits, species adaptation debates |
| Civic Memory Networks | legitimacy loss | archive projects, mandate review, propaganda risk |
| Non-Lethal Pacification | taboo against first strikes or coercion | unrest tools with lower casualty risk |
| Deep Hazard Cartography | repeated anomaly hazards | safe survey methods and hazard exploitation |

## Breakthrough Rules

Breakthroughs should unlock actions and system interactions. A breakthrough that only grants a percentage modifier is weak.

Good breakthrough:

- new route type;
- new planet development model;
- new diplomatic instrument;
- new reform path;
- new fleet doctrine;
- new way to satisfy a taboo under pressure.

Weak breakthrough:

- +5 percent generic output with no behavior change.

## Scarcity And Resilience

Scarcity should create political choices, not only production penalties.

| Scarcity | Possible pressures |
|---|---|
| staples | rationing, migration, unrest, humanitarian treaties |
| energy | fleet limits, infrastructure brownouts, industrial slowdown |
| industrial mass | construction triage, repair delays, military procurement conflict |
| trust | reform resistance, treaty failure, protest movements |
| route capacity | regional inequality, piracy leverage, border disputes |
| attention | ignored alerts, delayed interventions, automation pressure |
