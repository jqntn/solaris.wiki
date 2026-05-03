# Galactic Market

## Goal

The Solaris galactic market is a real resource market, not a magic conversion screen. It creates prices, liquidity, contracts, risk, debt, and delivery obligations. It does not create physical commodities.

Every unit of a physical resource that trades on the market must come from production and storage owned by a civilization, region, institution, corporation, trade house, or other licensed market actor.

## Reference Frame

| Reference | Lesson for Solaris |
|---|---|
| [EVE Online buy and sell orders](https://support.eveonline.com/hc/en-us/articles/203218932-Buy-and-Sell-Orders) | Order books, brokered matching, buy/sell order distinction, location-aware trade, and partial fills are useful models. |
| [EVE Online broker fee and sales tax](https://support.eveonline.com/hc/en-us/articles/203218962-Broker-Fee-and-Sales-Tax) | Fees should be explicit and should enrich or fund specific actors instead of vanishing silently. |
| [Stellaris overview](https://www.paradoxinteractive.com/games/stellaris/about?lang=en) | Solaris keeps the grand-strategy context of exploration, diplomacy, war, and empire identity, but rejects an abstract global market as the main economic model. |

## Core Rules

| Rule | Meaning |
|---|---|
| real inventory | a sell order can only list goods that exist in storage |
| escrowed payment | a buy order reserves currency or collateral before it can clear |
| physical delivery | cleared goods must move through civilian route capacity unless the buyer accepts origin pickup |
| no synthetic goods | the exchange never creates commodities to fill unmet demand |
| local consequences | shortages, route failures, sanctions, and blockades affect prices and availability |
| inspectable pricing | the player can see which pressures moved prices |
| sovereign role | the player uses policy, reserves, orders, debt, sanctions, and infrastructure instead of day-trading every item |

## Data Entities

| Entity | Required state |
|---|---|
| `MarketOrder` | resource, quantity, price, currency, actor, delivery term, duration, visibility, collateral |
| `TradeExecution` | matched orders, clearing price, buyer, seller, FX conversion, fees, tax, delivery obligation |
| `DeliveryObligation` | origin, destination, carrier, route, capacity used, ETA, risk owner, insurance, disruption state |
| `Currency` | issuer, supply, reserves, debt, inflation pressure, confidence, convertibility, sanctions |
| `FXPair` | base currency, quote currency, book depth or reference rate, spread, confidence, restrictions |
| `OTCContract` | parties, resource, quantity, price formula, delivery schedule, secrecy, collateral, breach terms |
| `MarketActor` | actor type, licenses, storage access, currency holdings, credit, risk appetite, legal status |
| `ExchangeGovernance` | decentralized status, host candidates, hosting score, charter rules, courts, member rights |

## Market Structure

Solaris uses a central exchange for price discovery and matching, plus direct over-the-counter contracts between civilizations and licensed actors.

The central exchange begins as a decentralized network of interoperable ledgers, market halls, brokers, and route authorities. Later, an empire can become the exchange host by earning enough market gravity and ratifying a host charter.

## Exchange Access

An actor can trade through the central exchange only if all required access conditions are met.

| Access condition | Requirement |
|---|---|
| recognition | parties have formal diplomatic contact or brokered recognition |
| market rights | treaties or domestic law permit exchange participation |
| price-data access | actor can read current or delayed market data |
| currency convertibility | buyer currency is accepted directly or through FX conversion |
| delivery feasibility | goods can be picked up or shipped through viable routes |
| legal standing | actor is not banned, sanctioned, insolvent, or under exchange suspension |

Access can be partial. An empire may see prices but not trade, trade only through brokers, buy but not sell strategic resources, or trade only under sanctions limits.

## Market Actors

| Actor | Role | Inventory source |
|---|---|---|
| sovereign treasury | strategic procurement, reserves, emergency sales | state stockpiles |
| regional authority | local balancing and export policy | regional storage |
| institution | mission-specific buying and selling | institutional budget and stores |
| chartered corporation | production, speculation, freight, insurance | licensed storage and contracts |
| trade house | brokerage and market making | owned inventory and credit |
| carrier | freight and delivery obligations | route capacity |
| insurer | delivery and default coverage | reserves and premiums |
| market maker | liquidity for selected goods | real stockpiles and credit lines |
| black-market broker | illegal or sanctioned trade | hidden storage and covert routes |

Licensed actors are not free resource generators. Their balance sheets must trace to production, storage, debt, or prior trade.

## Instruments

| Instrument | Description | Physical backing |
|---|---|---|
| spot commodity order | buy or sell a physical resource at the next clearing tick | required for sell side |
| freight contract | pay a carrier to move goods between nodes or regions | route capacity |
| insurance contract | cover delivery loss, seizure, spoilage, or default | insurer reserves |
| futures contract | lock future delivery or price for a resource | margin and delivery capacity |
| debt instrument | borrow or lend empire currency | issuer credit and collateral |
| reserve call | emergency request for real stored goods | public or private reserves |
| OTC contract | bilateral resource, freight, finance, or supply agreement | contract-specific |

Political resources such as legitimacy, trust, coercive capacity, and cultural memory are not directly tradable. They affect credit, sanctions, premiums, access, unrest, and treaty reliability.

## Order Types

| Order type | Use |
|---|---|
| limit buy | buy up to a maximum price |
| limit sell | sell at or above a minimum price |
| market buy | buy at the next clearing price using available depth |
| market sell | sell into available demand at the next clearing price |
| stop order | activate when a price threshold is crossed |
| standing order | recurring procurement or sale rule |
| reserve order | only executes during declared shortage or crisis |
| hidden order | conceals size or actor at higher fees and legal risk |

Players should mostly use standing orders, reserve rules, and strategic interventions. Manual order placement exists for high-stakes play.

## Batch Clearing

Orders can be placed at any time. Markets clear through daily or weekly batch auctions.

Clearing sequence:

1. Validate access, inventory, escrow, sanctions, and route feasibility.
2. Convert eligible bids into a common quote through FX books or reference rates.
3. Rank buy and sell interest using price-time priority.
4. Determine clearing price and matched quantities.
5. Create trade executions, fee records, FX conversions, and delivery obligations.
6. Update market data, reserves, shortages, volatility, and actor balance sheets.
7. Trigger alerts for failed fills, shortages, suspicious concentration, or route stress.

Batch clearing keeps the system readable and performant while preserving order-book dynamics.

## Delivery Terms

| Term | Ownership transfer | Shipping responsibility | Risk bearer |
|---|---|---|---|
| origin pickup | seller storage node | buyer | buyer after clearing |
| delivered-to-hub | agreed market hub | seller or contracted carrier | seller until hub delivery |
| delivered-to-region | buyer-designated region | seller or contracted carrier | seller until regional delivery |

Delivery terms determine freight cost, insurance need, ETA, route exposure, and dispute handling.

## Delivery Obligations

A cleared trade creates a delivery obligation unless the buyer accepts origin pickup.

| Field | Description |
|---|---|
| origin | storage node where goods exist |
| destination | hub or region where delivery is due |
| carrier | actor responsible for movement |
| route | planned path and fallback paths |
| capacity_used | civilian route capacity reserved |
| eta | expected arrival tick |
| risk_owner | actor responsible for loss before delivery point |
| insurance | coverage and exclusions |
| disruption_state | normal, delayed, rerouted, interdicted, seized, lost |

Purchased goods do not enter the buyer's usable regional stockpile until delivered or manually picked up.

## Fees And Recipients

| Fee | Paid by | Recipient | Purpose |
|---|---|---|---|
| broker fee | order placer | exchange operator or host | listing and matching |
| sales tax | seller | selling jurisdiction | public revenue |
| tariff | importer or exporter | border or treaty authority | trade policy |
| toll | shipper | route owner | route access |
| freight fee | shipping customer | carrier | movement service |
| insurance premium | insured party | insurer | loss coverage |
| FX spread | converting party | FX market maker | currency liquidity |
| audit fee | investigated actor | exchange court or regulator | enforcement |
| emergency surcharge | crisis buyer | reserve owner or carrier | scarce capacity |

Some operational cost can be a sink, but most fees should create visible winners and political interests.

## Empire Currencies

Solaris uses empire currencies rather than one neutral galactic credit. Cross-border trade therefore has currency risk.

| Currency field | Description |
|---|---|
| issuer | empire or recognized currency bloc |
| supply | state-controlled circulating money measure |
| reserves | foreign currency, strategic goods, or collateral backing confidence |
| debt | outstanding obligations |
| inflation_pressure | domestic price instability |
| confidence | market belief in future value and convertibility |
| convertibility | open, restricted, emergency-only, suspended |
| sanctions | legal restrictions on holding or using the currency |

## Hybrid FX

Major currencies and currency blocs trade through explicit FX order books. Thin pairs use reference rates derived from real flows and risk.

FX rates respond to:

- commodity trade balances;
- reserve levels;
- debt and default risk;
- war and blockade risk;
- sanctions;
- inflation pressure;
- host and exchange governance trust;
- currency controls;
- market manipulation;
- diplomatic confidence.

## Monetary Policy

The market connects to a strategic macro model, not a full consumer banking simulation.

| Lever | Effect | Risk |
|---|---|---|
| issue debt | raises currency now | future interest and confidence loss |
| spend reserves | supports imports or FX defense | reserve depletion |
| capital controls | slows currency attack | trade friction and diplomatic anger |
| emergency tariffs | protects domestic supply | retaliation and price rises |
| rationing | reduces import demand | unrest and legitimacy loss |
| currency defense | buys own currency or sells reserves | expensive and temporary |
| debt restructuring | avoids immediate collapse | trust damage and sanctions |

No household accounts, consumer banking, or sectoral balance sheets are required for v1.

## OTC Contracts

Over-the-counter contracts are private by default but discoverable.

| Field | Description |
|---|---|
| parties | buyer, seller, broker, guarantor |
| resource | physical good, freight, insurance, or finance item |
| quantity | amount and schedule |
| price_formula | fixed, indexed, currency-linked, or barter-linked |
| delivery_schedule | dates, hubs, routes, and terms |
| secrecy | public, registered, private, covert |
| collateral | funds, goods, territory, treaty concession |
| breach_terms | penalties, arbitration, retaliation rights |

Contracts can be discovered through intelligence, audits, leaks, suspicious price movement, route anomalies, or captured records.

## Market Manipulation

Manipulation is valid gameplay when it is legible and risky.

| Manipulation | Method | Possible response |
|---|---|---|
| cornering | buy or lock a scarce resource | audits, reserve release, sanctions |
| hoarding | withhold critical goods | price spike, unrest, legal action |
| predatory pricing | sell below cost to bankrupt rivals | anti-dumping claims |
| currency attack | short or dump a vulnerable currency | capital controls, retaliation |
| sanctions evasion | hide trade through OTC or proxies | scandal, fines, war goal |
| insider-style trade | exploit secret war, shock, or discovery data | faction backlash and exchange ban |
| freight squeeze | reserve route capacity to starve rivals | toll regulation or blockade claims |

The UI should show concentration, suspicious volume, abnormal spreads, and known beneficiaries when intelligence allows.

## Exchange Governance

The central exchange starts decentralized. Hosting is a later political achievement.

| Hosting score component | Meaning |
|---|---|
| trade volume | share of cleared exchange value |
| route centrality | number and importance of routes through controlled space |
| legal trust | reliability of courts and contract enforcement |
| security | low piracy, low seizure risk, stable hubs |
| currency strength | convertible and widely accepted currency |
| diplomatic recognition | number and weight of market participants accepting host role |
| manipulation risk | low evidence of host abuse |
| infrastructure | market halls, ledgers, ports, relays, data networks |

When a candidate passes the threshold, members can ratify a host charter. Rivals can subsidize alternative hubs, challenge legitimacy, expose manipulation, build parallel liquidity, or use diplomacy and war goals to prevent capture.

## Market Crises

Crises can be severe, but they must be readable.

| Crisis | Cause | Recovery levers |
|---|---|---|
| commodity squeeze | low supply, hoarding, route failure | reserves, rationing, imports, forced sale, substitution |
| currency collapse | debt, inflation, war, lost reserves | capital controls, reserve defense, restructuring |
| delivery freeze | blockade, piracy, hazard, carrier insolvency | escorts, alternate routes, emergency convoy |
| exchange halt | fraud, war, host crisis, data failure | circuit breaker, manual auction, alternate hub |
| debt panic | default risk and rising yields | guarantee, austerity, restructuring, bailout |
| insurance spiral | repeated losses and underpriced risk | premium reset, public guarantee, route security |
| sanctions shock | market access removed | diplomacy, evasion, domestic substitution |

Circuit breakers pause matching in affected markets, publish causes, update margin requirements, and allow emergency policy actions.

## AI Behavior

AI civilizations should use the market through strategic policies.

| AI behavior | Conditions |
|---|---|
| build reserves | high import dependence, war risk, unstable routes |
| standing procurement | predictable deficit or fleet buildup |
| export surplus | stable surplus and safe routes |
| defend currency | falling confidence and adequate reserves |
| impose controls | crisis, sanctions, manipulation, reserve depletion |
| manipulate market | high coercion, secrecy, or mercantile personality |
| seek host charter | high hosting score and diplomatic ambition |
| use OTC | secrecy need, sanctions, strategic dependency |

AI market actions must be explainable through visible goals, fears, shortages, and balance-sheet pressure.

## UI Requirements

The market UI must answer:

1. Why did this price move?
2. Who is buying and selling, if known?
3. How deep is the market?
4. What currency risk exists?
5. Where are purchased goods physically located?
6. What route must deliver them?
7. Who earns the fees?
8. What happens if I do nothing?

Required panels:

- commodity order book;
- price history and volume;
- market depth and spread;
- delivery obligations;
- route exposure;
- FX dashboard;
- reserves and debt;
- OTC contract registry and intelligence findings;
- host candidacy and governance;
- crisis diagnostics.

## Acceptance Tests

| Test | Pass condition |
|---|---|
| real inventory | no commodity order fills without real stored seller goods |
| physical delivery | purchased goods are unusable until delivered or picked up |
| blockade | blockade raises freight cost, delays delivery, changes prices, and causes shortages |
| currency crisis | debt, inflation, reserve loss, and sanctions weaken currency and raise import costs |
| OTC secrecy | hidden contract can be exposed by intelligence, audit, leak, or anomaly |
| market host | hosting eligibility follows volume, route centrality, security, trust, currency, and diplomacy |
| manipulation | cornering creates profit and political danger |
| fee trace | player can identify who received broker, tax, toll, freight, insurance, and FX fees |
| UI diagnosis | player can explain price spike, failed delivery, and route-driven shortage |
