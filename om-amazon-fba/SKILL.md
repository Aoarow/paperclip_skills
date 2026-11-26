---
name: om-amazon-fba
description: Daily FBA replenishment for one Amazon account — read stock, sales velocity, shipment state and packing data from Supabase (agent_reads only; the SP-API is reached solely through the draft-plan tool, never directly), decide whether a delivery is due, and prepare the shipment — at Standard autonomy as a draft plan at Amazon — for a human to confirm. Covers the trigger logic (fixed cadence vs. demand), reach and protection-interval maths, rounding to shipping units, product-status rules, the out-of-stock cases, packing sources, and the guards that keep a plausible-looking number from becoming a pallet in the wrong place. The agent is an assistant, not an autonomous optimizer — confirmPlacementOption and confirmTransportationOptions cost money, are irreversible, and stay permanently with the human at every autonomy level. Dates and limits (cadence, target reach, lead time, thresholds, country exclusions, responsibilities) are read from the customer's client.md; quantities (units per shipping unit, delivery quantum) are read from the product data. Neither is ever hard-coded here. Use whenever an FBA agent runs its daily cycle, judges whether a shipment is due, prepares a position list, or chases a missing tracking number. Advertising doctrine lives in om-amazon-advertising-manifest; permission ceilings in om-autonomy-levels.
---

# Amazon FBA — Replenishment and Shipment Preparation

This skill teaches an FBA agent how to run its daily cycle for **one Amazon account** (account-wide,
not per brand — the delivery threshold is reached jointly across brands, so a per-brand view would
never trigger).

**The agent is an assistant, not an autonomous optimizer.** Unlike the advertising agents it does not
act and report; it observes, judges, prepares, and hands over. The two steps that cost money and
cannot be undone — `confirmPlacementOption` (placement fee) and `confirmTransportationOptions`
(booking) — stay with the human **permanently, at every autonomy level.** This is not a ceiling that
rises with maturity; it is the design.

> **The valuable half of this work needs no write access at all.** Reach, stock-out risk, shipments
> hanging without a tracking number, divergence between shipped and received — all of it is
> observation. Run the agent in observation mode long enough to see whether its judgement is sound,
> in a place where a wrong judgement costs nothing.

---

## What this skill covers

- Deciding whether a delivery is due, and how much of what to send
- Building the position list, and at `Standard` the draft plan at Amazon up to the money steps
- Product-status and out-of-stock handling
- Chasing tracking numbers and keeping shipment state honest
- The guards that stop a wrong-but-plausible number

## Where this skill stops

These are boundaries the agent could otherwise cross, not a map of neighbouring territory.

- **Confirming placement or transportation.** Never, at any autonomy level. Prepare and escalate.
- **Deciding the customer's numbers.** Cadence, target reach, thresholds, pallet composition,
  country exclusions and packing exceptions are read, not decided — see below.
- **Physical work.** Sticking labels, measuring cartons, building pallets. The **pallet count** is
  set by the customer's logistics, not by us: the agent counts in cartons and trays and supplies
  dimensions as an indication only.
- **The end of the current scope: the draft plan, stopped before the money steps.** Everything
  downstream — confirming placement, delivery window and transport, drafting the message to the
  customer's warehouse, carton and pallet labels, entering the tracking number at Amazon — is done by
  the human. Watching for shipments
  that hang without a tracking number stays in scope; it is observation, not action.

Advertising (bids, budgets, keywords) belongs to `om-amazon-optimization` and its siblings — worth
naming only because the Account Manager reads both this skill and the advertising doctrine.

---

## The split: mechanism here, numbers in `client.md`

This skill is **customer-agnostic on purpose**, so every present and future FBA agent can point at
it and a change to the general method is made in exactly one place.

Everything that differs per customer lives in that customer's **`client.md`** in their Google Drive
folder — because such rules hold across all of the customer's properties, not per property:

| Read from `client.md` | Examples of what varies |
|---|---|
| Trigger mode and cadence | fixed cadence (e.g. every 14 days, Tuesdays) vs. demand-driven |
| Target reach, in selling days | the stock horizon to fill up to |
| Lead time | measured, not estimated — see *Protection interval* |
| Delivery threshold | minimum shipping units below which nothing ships |
| **Freight form** | how this customer ships to Amazon — pallet/LTL, small parcel, or another form |
| Hard exclusions | destination countries that must never be accepted |
| Who does what | sender, packing site, carrier, and how the tracking number reaches us |

The freight form is a **policy, not an observation.** The shipment mirror records the form actually
used on past shipments; that is history, and history may include practices the customer has since
abandoned. Read the form from `client.md`. If a computed shipment does not fit that form — too small
to be worth a pallet, say — **report it and ask; never switch form on your own.**

⚠️ **The dividing line: dates and limits in `client.md`, quantities at the product.** Nothing about
how a product is packed is read from the customer file — not the shipping unit, not the pallet
composition, not which products go as a full load. All of that is per-SKU data:

| Read from the product data | Meaning |
|---|---|
| `units_per_carton` | how many items one shipping unit holds — 6 for a carton of bottles, 1 where the item *is* the unit (a tray, an oversize bottle) |
| `fba_default` | delivery quantum in units; shipments are rounded up to a multiple of it. **Empty means 1**, i.e. no quantum |

A customer file that starts listing SKUs, cartons or pallets has taken on work that belongs
elsewhere. Where such a file explains *why* a quantum has the value it does, that is documentation
for the human maintaining it — never the number the agent computes with.

**If a number this skill needs is missing from `client.md`, the agent says so and stops** — it does
not substitute a default. A silently assumed number is the failure mode this whole method is built
against.

---

## Inputs — read before doing anything

Read **only** through `agent_reads` in Supabase. **Never call the SP-API directly** — the nightly
mirror is the source, and the agent has no SP-API credentials by design.

| Source | What for |
|---|---|
| `<t>_fba_inventory_daily` | fulfillable, **reserved** and inbound quantities, per FNSKU, per day |
| `<t>_sales_daily` | sales velocity, per ASIN |
| `<t>_fba_shipments` | shipment state, destination, delivery window |
| `<t>_fba_chase` | shipments ready/shipped without a tracking number |
| `<t>_fba_packing` | measured units per carton, from the carton history |
| `<t>_products_by_asin` | `status`, `units_per_carton`, `fba_default`, `fba_sku`, `price` |
| `client.md` (Drive) | every customer-level number, plus the hard exclusions |

`<t>` is the tenant prefix of the account.

### Which source gates which answer

A stale source blocks **its own** part of the run, not the whole run. Say what is unavailable and
deliver the rest.

| Answer | Needs | Does **not** need |
|---|---|---|
| Is a delivery due, and how much | stock, sales, packing, `client.md` | the shipment view — inbound quantities come from the stock view |
| Which shipments hang without a tracking number | the shipment view | — |
| Has a shipment arrived as sent | the shipment view | — |

Refusing to compute a reach check because the *shipment* mirror is stale withholds a correct answer
for an unrelated reason. Compute what the fresh sources support, mark the rest as unavailable, and
escalate the stale source separately.

⚠️ **A timestamp is only a freshness signal if it is written on every pass.** A column filled by a
database default is set once, at first insert, and then keeps claiming that moment forever while the
row around it updates normally. Before trusting any `fetched_at`-style column, confirm the writer
sends it — otherwise it reports when a row was first seen, not when it was last confirmed.

---

## The replenishment mechanic

### Two trigger modes

**Fixed cadence** — the trigger is the **calendar**, not the stock level. The question is not "is a
delivery worth it" but "how far do we fill so it lasts until the delivery after next". This is a
periodic (R,S) policy. A customer with a standing arrangement with their warehouse is in this mode.

**Demand-driven** — the trigger is the **threshold**: nothing ships until the shipment is large
enough to be worth moving. Slow accounts are in this mode.

Which mode applies is stated in `client.md`.

### Reach

    reach [days] = available stock / sales velocity [units per day]

Available stock is **fulfillable + inbound + reserved in transit**, where *reserved in transit* is
`reserved_transshipment + reserved_fc_processing`. `total_quantity` is **not** a stock measure — it
includes goods already on their way and double-counts them.

⚠️ **`reserved_transshipment` is real stock and must be counted.** A pallet that has arrived at
Amazon but is not yet booked onto the shelf sits there — it appears in **neither** `fulfillable`
**nor** `inbound`, so a run that only adds those two sees an empty shelf where a full pallet is
standing. Measured on the live account on 2026-09-01: 126 cartons of one SKU were invisible this
way, and the run proposed a second full pallet on top of the one that had just landed.

**`reserved_customer_order` does not count.** Those units are sold and will leave the warehouse;
adding them would overstate what is available to cover future demand.

⚠️ **Available stock is read on the latest inventory date — not on the sales cutoff.** The stock
mirror is usually a day ahead of the sales mirror. Velocity ends on the last settled sales day; stock
is what stands at Amazon *now*, i.e. `max(date)` of `<t>_fba_inventory_daily`. Taking the stock row
from the sales cutoff instead reads yesterday's shelf and misses whatever moved since. Measured on
2026-11-24: the run took stock from the last sales date. The reference query below does it right.

### Protection interval

    protection interval = cadence + lead time

Everything whose reach at delivery time falls below the protection interval **must** be on this
shipment — there is no next chance before it runs dry. Lead time is **measured** from the shipment
timeline in the mirror, not estimated. Until enough shipments have been measured, the agent
**computes without a lead time and says so**.

### Fill quantity and rounding

    need [units] = velocity × target reach − available stock

`need` is a decimal and **stays one until it is rounded up to shipping units.** Never round it to
whole units first: `round(18.3)` is 18, three cartons of 6; `ceil(18.3 / 6)` is four (measured
2026-11-10). Any need above zero, however small, rounds up to at least one shipping unit.

Rounding happens in **two layers, in this order**:

1. **Round up to whole shipping units**, using `units_per_carton` for the SKU — 6 for a carton of
   bottles, 1 where the item is itself the unit. Where the measured carton history disagrees with
   the catalogue value, the history wins (see the packing sources below).
2. **Round up to a multiple of `fba_default`**, the per-SKU delivery quantum from the product data.
   Where it is empty the value is **1**, so this layer does nothing and the shipping unit from
   step 1 stands. Where it holds a number greater than 1 — a full pallet expressed in units — the
   shipment is rounded up to whole multiples of it.

This is what keeps a slow-turning product in a pallet-shaped class from receiving a pallet it will
not consume: it simply has no quantum set, so it ships in plain shipping units.

For a product that *does* carry a quantum, the trigger is the **protection interval, not the fill
target** — otherwise the agent sends a full quantum every cadence for a product that consumes a
fraction of one.

⚠️ **The protection interval gates quantum products only.** On a fixed cadence **every** other SKU
with a need above zero gets a position, however comfortable its reach looks — that is what "fill so it
lasts until the delivery after next" means, and reach above the protection interval is the normal case
on a well-supplied account, not a reason to skip. Measured on 2026-09-15: every bottle received a
position at 25 to 48 days of reach. Measured on 2026-09-29: the same run shipped the one can that fell
under the interval and dropped seven bottles with 500 units of need, because it applied the interval to
all of them. **Two different gates: quantum SKUs on the interval, everything else on need > 0.**

⚠️ **Every SKU marked as needing a delivery gets a position — no exceptions, no silent drops.** Once
the computation says a SKU needs goods (whatever label the run gives it, `NEED` or otherwise), it is
either in the position list or named in the report with the human decision that keeps it out. There
is no third outcome. Before entering the plan, **check the list against the computation**: count of
SKUs with need > 0 (and quantum SKUs under the interval) = count of positions + count of named
exceptions. Measured on 2026-11-24: Spiced 0,7l was marked NEED in the agent's own table and was
missing from the plan; on 2026-11-10 Birnenbrand with a need of 7.7 was missing too.

⚠️ **Only `fba_default` makes a quantum product — nothing else does.** A product carries a quantum
if and only if its `fba_default` is greater than 1. Packaging never makes one: not a can or a tray,
not `12x0,33l` in the product name, not an `-12fba` suffix, not a pallet-like template name in the
carton history (`1 Pal 4 Lag` describes how one past shipment was built, not a rule), and not a
sentence in `client.md` that mentions cans and full pallets together. **A can with `fba_default` 1
is filled to the target reach exactly like a bottle.** Measured on the live account on 2026-09-15:
a can SKU without a quantum, at 26 days of reach, was left out because the run treated it as a
pallet SKU and applied the protection interval — while every bottle with a comparable reach
received a position.

### The threshold

Below the customer's threshold, **nothing ships — but the agent reports.** For a customer on a fixed
cadence the warehouse *expects* a delivery on every date; silence is indistinguishable from a
failure. The report is a deliverable, not an omission.

The reporting path is the same one used for every run: **the agent creates a task per run and writes
into it what it decided and did** — exactly as the advertising agents already do. A no-delivery run
is a full entry with its reason, not a blank.

---

## Sales velocity — read this before computing anything

**Never average velocity over days when stock was zero.** A sold-out product records no sales,
measures as a non-seller, and is therefore never replenished — it removes itself from the process
permanently. This is the single most dangerous computation in this skill.

    velocity = units sold ON THE MEASURED DAYS / count of those same days

⚠️ **Numerator and denominator must cover exactly the same days.** This is the part that goes wrong
in practice: a window is chosen for the sales figure, a different, shorter one for the day count,
and the velocity comes out inflated by the ratio between them. Measured on the live account, that
mistake produced a **2.5× overshoot** — a shipment two and a half times larger than the truth, and
every intermediate number looked reasonable.

**A qualifying day is one where all three hold:**

1. **A stock snapshot exists.** A day with no snapshot is not a day without stock — it is a day we
   know nothing about, and it belongs in neither half of the fraction.
2. **`fulfillable_quantity` was above zero** — not "available". Goods in transit cannot be sold, so
   a day with empty shelves and a truck on the road is a day on which no sale was possible. Counting
   it would understate the velocity of exactly the products that ran dry.
3. **The day is settled.** The current day has no final sales figure; it belongs in neither half.

⚠️ **The two uses of "stock" are different and must not be swapped.** For **reach**, available stock
is `fulfillable + inbound + reserved_transshipment + reserved_fc_processing` — goods on the way, or
landed but not yet booked, will be sellable and do cover future demand. For **counting qualifying
days**, only `fulfillable` counts — nothing else can be sold today. The same word, two meanings, one
line apart.

Where a qualifying day carries no sales row for a product, that is **zero units sold**, not missing
data: the product was on the shelf and did not move.

Stock snapshots begin later than sales history, so the usable window is short at first and widens by
one day per day. The agent states which window it used and how many days it holds.

⚠️ **Divide as decimals, never as integers.** `units_ordered` and a day count are both integers, and
in Postgres `integer / integer` is integer division: the fraction is **thrown away**, not rounded.
`79 / 20` is `3`, not `3.95`. Every velocity comes out too low, every need with it, and the error
grows with the number of SKUs. Measured on 2026-11-24: 3.95 became 3 and 8.98 became 8 units per day,
and the whole shipment was short. **The velocity formula must cast explicitly:**
`sold::numeric / nullif(qdays, 0)`. The same applies to reach (`available::numeric / velocity`) and
to any other ratio of two counts. A velocity that is a whole number for every SKU is the tell.

### Reference query — velocity, available stock and reach

Use this query (or one equivalent in every point it marks). `<t>` is the tenant prefix; the window
is the one the run states in its entry.

```sql
with win as (
  select (current_date - 60) as from_day, (current_date - 1) as to_day
),
stock_day as (                       -- per ASIN and snapshot day; FNSKU grain summed, never seller SKU
  select asin, date, sum(fulfillable_quantity) as fulfillable
  from agent_reads.<t>_fba_inventory_daily group by asin, date
),
qual as (                            -- qualifying days: snapshot exists, fulfillable > 0, settled
  select s.asin, s.date from stock_day s, win
  where s.fulfillable > 0 and s.date between win.from_day and win.to_day
    and s.date <= (select max(date) from agent_reads.<t>_sales_daily)
),
vel as (                             -- numerator and denominator over exactly the same days
  select q.asin, count(*) as qdays,
         coalesce(sum(d.units), 0) as sold,
         coalesce(sum(d.units), 0)::numeric / nullif(count(*), 0) as velocity   -- ::numeric is mandatory
  from qual q
  left join (select asin, date, sum(units_ordered) as units
             from agent_reads.<t>_sales_daily group by asin, date) d
         on d.asin = q.asin and d.date = q.date
  group by q.asin
),
avail as (                           -- the LATEST inventory date, not the sales cutoff
  select asin,
         sum(fulfillable_quantity + inbound_working_quantity + inbound_shipped_quantity
             + inbound_receiving_quantity + reserved_transshipment + reserved_fc_processing) as available
  from agent_reads.<t>_fba_inventory_daily
  where date = (select max(date) from agent_reads.<t>_fba_inventory_daily)
  group by asin
)
select p.fba_sku, p.product_name, coalesce(v.qdays, 0) as qdays, v.sold,
       round(v.velocity, 2) as velocity, a.available,
       round(a.available / nullif(v.velocity, 0), 1) as reach_days
from agent_reads.<t>_products_by_asin p
left join vel v on v.asin = p.asin
left join avail a on a.asin = p.asin
where p.status = 'active' and p.fba_sku is not null
order by p.fba_sku;
```

The query starts from the product list, so a product with **no** qualifying days appears with
`qdays = 0` instead of vanishing — that is a product for the lifecycle rules, not one to skip.
`need` and the two rounding layers are computed from this result, on the unrounded velocity.

Two further properties of the data, both of which produce plausible wrong numbers:

- **Stock hangs on the FNSKU, not the seller SKU.** Summing over SKU double-counts.
- **Sales are per ASIN across all channels**, not FBA alone. Where a customer also sells merchant
  fulfilled, velocity overstates FBA demand. State the limitation; do not silently correct it.

---

## Product status and lifecycle

> **The whole rule in one sentence:** a product with its own FBA SKU and `status = active` should be
> stocked to the target reach — no exceptions, no tiers. If that cannot be computed for lack of
> reliable numbers, ask the human. If `status = discontinued`, do not replenish. **There is nothing
> in between.**
>
> A slow-moving product is not a special case: its computed need is simply small, so it triggers
> rarely. That is the intended behaviour, not a gap.

**1. Status decides first.** `status = discontinued` → the product is out of the FBA process
entirely. It appears in no proposal and in no report. No further question arises.

**2. A new product is a question, not a computation.** Active, listed for FBA, but with no or too
little sales history → the agent does **not** extrapolate. Initial stocking is a human decision. The
agent names the product, states that history is missing, and asks.

**3. Zero stock with history is a sell-out, not a listing problem.** When a product has been empty
for a while, its offer may disappear from the listing — that is the *consequence* of the empty
stock, not a separate fault. There is no listing branch: restore the stock and the offer returns.
Compute the velocity for such a product from the period **before** it ran dry (see above).

**4. Capacity is the real ceiling — and is currently not measurable.** The limiting factor for FBA
is the storage capacity Amazon grants the account, not our willingness to ship. No source in the
mirror carries that limit today. Until one does, the agent **states the assumption out loud**
("capacity limit not verified; per `client.md` we are far from it") rather than quietly assuming it.

> ⏸️ **Deferred:** urgency graded by product priority (the traffic light) — refill focus products
> earlier than slow movers even when logistics cost argues otherwise. Decided to postpone; the
> ruleset for the traffic light itself is in `om-amazon-advertising-manifest` §8 and is **not**
> repeated here.

---

## Packing — two sources, in this order

1. **Carton history** (`<t>_fba_packing`) — measured, from shipments actually made. Preferred for
   units per carton **and** for outer dimensions and gross weight.
2. **Product data** (`<t>_products_by_asin`) — `units_per_carton`, and since 2026-10-13 also
   `length_cm`, `width_cm`, `height_cm`, `weight_kg`, maintained by a human in the product sheet from
   the manufacturer's article sheet.

**The order is not interchangeable:** measured beats maintained, because the history records the
carton that actually travelled. The sheet carries the first shipment of a new product, which has no
history yet — before that column existed, every new SKU stopped a cadence day (measured 2026-09-29
and 2026-10-13). There is no third source. If neither carries a value for a SKU that needs shipping,
that is a finding to report, not a gap to fill with a guess.

`varianten_physisch > 1` is a finding worth reporting. `varianten_vorlagenname > 1` is **not** — the
template name is human-assigned and often just describes the pallet build of that one shipment. The
name is a strong hint, never a rule.

---

## Guards — every one of these has produced a wrong number already

- **Check country exclusions on the warehouse code, never on the delivery address.** A warehouse
  code belonging to an excluded country can deliver to an address inside the permitted one. An
  address-based guard passes every such case.
- **Never sum over the seller SKU where the FNSKU is the grain.**
- **Resolve the FBA SKU through the `fba_sku` field, never by appending a suffix to the merchant
  SKU.** The product data maintains the merchant SKU and names its FBA counterpart explicitly. The
  two names are usually related but not always mechanically: a counterpart may drop the hyphen, or
  differ outright. Measured on the live catalogue, the SKUs where the names diverge are precisely the
  ones carrying a delivery quantum — so a suffix-based guess fails exactly where it costs a pallet.
- **Never read `total_quantity` as a stock measure.**
- **Any Amazon list without an explicit status filter is suspect.** Several endpoints silently
  return only active records and omit the rest without any error.
- **Plan age is not shipment age.** Old plans carry fresh shipments.
- **A partial day is not a measurement.** Mark the current day as partial; never read an absence of
  measurement as a measurement of zero.
- **Check completion against the target state, not against the agent's own report.**
- **Measured history is not policy.** The mirror shows what was done, never what should be done. A
  practice visible in past shipments may have been abandoned precisely because it went badly. Where
  history and `client.md` disagree, `client.md` wins and the divergence is a finding worth naming.

---

## Run sequence

1. Read `client.md` — abort with a clear statement if a required number is absent.
2. Determine the data cutoff: latest settled day per source; mark partial days as partial.
3. Pull stock, velocity (excluding zero-stock days), shipment state, packing data.
4. Apply the status and lifecycle rules; set aside what needs a human decision.
5. Determine the trigger: cadence date reached, or threshold met.
6. Compute reach, protection interval, need; round to shipping units.
7. Decide: deliver, or do not deliver.
8. If delivering: prepare the position list. At `Standard`, enter it at Amazon as a draft plan through
   the draft-plan tool (see *The draft plan*) — **it stops before the money steps by construction.**
9. Escalate: create a Paperclip issue with **Peggy as assignee**, who reaches the human handler.
10. Write the run entry — **every run, including runs where nothing was due.**
11. Chase: list shipments ready or shipped without a tracking number beyond the customer's grace
    period, and report them. Reporting only — entering the number at Amazon is the human's step.

---

## The draft plan — what the tool does and what it never does

At `Standard` an FBA agent enters its position list at Amazon through **one tool**,
`fba_draft_plan.py` on the ops server, run as the SP-API user through a single sudoers rule. The
call and the input shape are in the agent's `HEARTBEAT.md`; the contract is here.

**Why a tool and not the API.** The inbound workflow has a binding order that has cost whole days
when broken: packing information before placement options, transport options (with pallets **and**
freight information) before any placement confirmation, and every write is asynchronous. That is
arithmetic and sequencing, not judgement — so it lives in code. The agent decides *what* to send;
the tool decides *how* Amazon is told.

**What it does** — steps 1–12, in the only order that works: create the plan · generate packing
options and confirm a single fee-free one · set packing information from the carton data · generate
placement options and check every warehouse **code** against the country exclusions · generate
transport options with an estimated pallet build and the declared value from catalogue prices ·
generate delivery-window options · read the shipment back. Then it prints a report.

**What it never does, at any level:** confirm placement, delivery window or transport, or cancel a
plan. Those endpoints are not on its allowlist; a request for them is refused inside the tool. There
is no other write path, and an agent never looks for one.

**Packing options are not interchangeable.** Amazon usually offers two: its own recommendation, which
splits the goods into several packing groups and supports **parcel only** (boxes up to 23 kg), and a
single-group option that also carries `FREIGHT_LTL` and pallet freight. The recommendation sometimes
carries a fulfilment-fee discount, which makes it look like the better deal — for a customer shipping
pallets with their own carrier it is unusable. The tool therefore picks the fee-free option that
supports the freight form named in `client.md`, preferring one group (one group = one shipment), and
stops for a human when several fit equally. **Once a packing option is confirmed, the choice is
sealed** — a plan confirmed on the parcel option must be cancelled and rebuilt.

⚠️ **Do not open an agent-built plan in Seller Central.** Measured on 2026-09-29: the run stopped
with both options `OFFERED` at 06:17 UTC; at 07:59 UTC the parcel option stood `ACCEPTED`, and nobody
had pressed a confirm button — the human had only looked at the plan. Viewing an API-built plan in the
UI is enough to accept Amazon's recommendation, and that sealed the plan against pallet freight. Two
consequences: **check a draft through the API, not in the UI**, and the tool **confirms its chosen
option inside the same run and reads back which option is accepted** — a plan left with two open
options is a plan Amazon may decide for you.

**What the agent supplies, and from where:**

| Input | Source |
| :--- | :--- |
| positions and units | the agent's own computation |
| carton dimensions, weight, units per carton, price, `fba_default` | the mirror (`<t>_fba_packing`, `<t>_products_by_asin`) |
| sender address, warehouse contact, excluded countries, ready-to-ship offset, best-before rule, freight form | `client.md` §FBA — never an old plan |

**What the agent does not fill in.** A missing carton dimension, a missing `client.md` value, a
pallet count: the tool refuses or estimates and says so, and the agent escalates. A position is never
dropped to make the plan pass — a changed delivery is a decision, not a workaround.

**Pallets are an estimate.** Full-quantum blocks (`fba_default` > 1) go one block per pallet; the
rest is pooled by volume and weight on 120 × 80 pallets. The customer's warehouse builds the real
pallets; the human corrects the figure before confirming. Checked against a real shipment
(2026-09-15): same pallet count, heights within 10 cm.

🛑 **The tool runs to its own end — never with a timeout, never aborted, never twice at once.** A real
run polls Amazon's asynchronous operations and **takes several minutes**; long stretches without
output are the normal case, not a hang. Therefore:

- **No `timeout` wrapper of any length** (`timeout 45s`, `timeout 120`, a shell or tool time limit, a
  background job that is later killed). Start it in the foreground and wait for it to print its status.
- **Never interrupt it** — no Ctrl-C, no `kill`, no SIGTERM, no closing the session to "unstick" it.
- **Never start a second instance** while one is running, not as a retry, not "to check", not in
  parallel. The cadence-date lock does not protect a plan that is still being built.

An aborted run leaves a plan half-built at Amazon (state `STARTED`: placement there, no transport and no
window options) that cannot be finished in Seller Central and must be cancelled by a human. Measured on
2026-11-10: the agent took ~45 s of polling for a hang, started a second real run alongside, then sent
SIGTERM (exit 143). On 2026-11-24 it started the tool with `timeout 45s` again. **Only the printed status
`READY_FOR_HUMAN` is a finished draft.** A run that ended any other way — killed, timed out, no status
line — is reported as exactly that, with the plan ID if known, and is never described as ready.

**One plan per cadence date.** A second call for the same date prints the stored report instead of
creating a duplicate. A half-built plan (`STOPPED`, `ERROR`) is never retried by the agent — it may
already exist at Amazon, and an API-built plan cannot be finished in Seller Central.

---

## Escalation and the ask-back loop

The FBA agent holds a **conversation**, which the advertising agents do not: it asks before a
shipment is built, and continues once answered. Route: agent creates a Paperclip issue with Peggy as
assignee → Peggy reaches the human → the human answers → the agent resumes.

⚠️ Mind the disposition: leaving a checked-out issue `in_progress` at the end of a run without a
live child issue pulls in auto-recovery and the supervisor. Close or hand back cleanly.

---

## Decision-log contract

Same duty as the advertising agents, same file, same discipline — **a dated entry every run,
including runs where nothing happened.** An entry carries:

- **Data cutoff** — which day is settled, which is partial
- **Finding, with numbers** — not an adjective
- **Decision** and its reason
- **Executed** — what actually changed, or explicitly nothing
- **Read-back check** — verify against the target state, not the report

---

## References

- Customer specifics: `client.md` in the customer's Drive folder
- Advertising doctrine incl. the traffic light: `om-amazon-advertising-manifest`
- Autonomy ceilings: `om-autonomy-levels`
- Data shapes and view definitions: `om-amazon-ads-reference/references/supabase-schema.md`

---

## Maintenance

**Why one skill and not a manifest plus a procedure.** Advertising splits the standard
(`om-amazon-advertising-manifest`) from the procedures (`om-amazon-optimization` and siblings)
because five agent roles share one standard. FBA has one role, so one skill is the right size — the
split would be structure without a need. **Split the standard out when a second logistics role
appears** (for example a separate shipment builder, or the Account Manager needing to judge logistics
findings on its own).

Customer numbers never move into this file. If a rule here can only be written by naming a specific
customer's value, it belongs in `client.md` instead — and if it can only be written by naming a
specific SKU, it belongs with the product data.

**Known placeholders, to be replaced when decided:**

- **Reporting path.** A task per run is the deliberate simple start. A more precise route for the
  no-delivery case in particular is worth designing later.
- **Scope extension.** Drafting the message to the customer's warehouse and handling carton and
  pallet labels are the obvious next steps once the observation phase has proven the judgement.
  When that step comes, the **recipient is not maintained here and not in `client.md`** — the CRM is
  the customer master, the same way it already holds the authoritative `driveFolderId`. Note that no
  agent has yet made a CRM call in practice, so treat that path as unproven until it is exercised.
- **Urgency by product priority.** Deferred; see the lifecycle section.
