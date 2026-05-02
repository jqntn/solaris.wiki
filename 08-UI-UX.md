# UI UX

## Interface Philosophy

Solaris is map-first with dashboards. The galaxy map is the primary workspace, but the player needs diagnostic dashboards for planets, politics, routes, diplomacy, warfare, and economy.

The UI must reduce scale fatigue. It should help the player understand causality and act in batches.

## Primary Views

| View | Purpose |
|---|---|
| Galaxy map | movement, ownership, routes, hazards, borders, fleets |
| Empire dashboard | resources, ambitions, mandates, alerts, attention |
| Planet dashboard | development models, cohorts, stability, local actions |
| Route dashboard | trade, supply, exposure, bottlenecks, security |
| Politics dashboard | factions, legitimacy, reforms, taboos, institutions |
| Diplomacy dashboard | relations, treaties, claims, memories, proposals |
| War room | objectives, doctrines, fleets, supply, predictions |
| Agenda dashboard | research agendas, evidence, milestones, risks |

## Map Overlays

| Overlay | Shows |
|---|---|
| ownership | claims, control, occupation, disputed zones |
| route flow | trade, supply, command, migration |
| exposure | piracy, blockade risk, hazards, weak patrols |
| logistics | supply range, depots, route capacity |
| politics | unrest, autonomy pressure, faction geography |
| diplomacy | trust networks, rivals, treaty zones |
| military | fleet posture, war goals, chokepoints |
| discovery | survey level, anomalies, unknown signals |

## Alert Rules

Alerts must be actionable, grouped, and explainable.

| Severity | Meaning | Example |
|---|---|---|
| critical | immediate loss or irreversible escalation | capital route collapse |
| high | major strategic risk | faction preparing revolt |
| medium | meaningful inefficiency or opportunity | trade route exposed |
| low | informational | agenda milestone reached |

Alerts need:

- cause summary;
- affected entities;
- recommended actions;
- dismiss and snooze controls;
- automation eligibility;
- "why now" explanation.

## Diagnosis Pattern

Every major panel must answer:

1. What is happening?
2. Why is it happening?
3. What can I do?
4. What will each option risk?
5. What is the system likely to do if I ignore it?

## Batch Controls

The player must be able to:

- apply a planet development policy to multiple planets;
- assign patrol priorities to multiple routes;
- approve low-risk infrastructure queues;
- set migration posture by region;
- set diplomatic stance by civilization group;
- set fleet rules of engagement by theater;
- filter alerts by system, region, and severity.

## Automation UI

Automation is a contract with visible limits.

| Automation setting | Player control |
|---|---|
| budget cap | max monthly spend |
| taboo protection | never break, ask first, allow |
| risk tolerance | low, medium, high |
| scope | planet, region, route, fleet, faction |
| reporting | silent, summary, every action |

## Accessibility And Readability

| Requirement | Notes |
|---|---|
| pause-friendly | all strategic decisions can be made paused |
| text clarity | avoid unexplained icons for critical state |
| color independence | overlays need shape, labels, or patterns |
| scalable tables | sortable and filterable |
| message history | important causes remain reviewable |
| keyboard navigation | map, panels, alerts, and speed controls |

## UI Acceptance Tests

| Test | Pass condition |
|---|---|
| unstable planet | player can identify top three causes and actions within 30 seconds |
| failing route | player can see source, destination, bottleneck, and exposure |
| radical faction | player can see demand, supporters, leverage, and likely escalation |
| war readiness | player can see supply, doctrine fit, and objective risk |
| automation audit | player can see what automation changed and why |

