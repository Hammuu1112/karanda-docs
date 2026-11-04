---
title: Trade Market
permalink: /features/trade-market/
---

# Trade Market

Check Black Desert trade market prices, and use **templates** to see several items' prices and
stock at once while Karanda handles the tedious math — unit prices, totals, and profit.

## What you can do

- Search an item by name to see its price detail (history by enhancement level, order book)
- Watch the registration waiting list update in real time
- Group items into a **template** and let Karanda calculate
  - the cheapest source per unit produced
  - the total cost of buying everything you need
  - profit, comparing material cost against what the results sell for
    (market fee and life skill mastery included)
  - the cost of each crafting method when an item can be made several ways
- Calculate cooking box materials from your contribution points and mastery

## How to use it

### Search and price detail

1. Type an item name on the trade market screen; results appear as you type
   (spaces ignored, partial match).
2. Pick an item to open its detail. You will see the base price, sell stock, cumulative volume,
   **buy orders**, and the **order book by price**.
3. The price chart can be shown over **7 / 30 / 90 days**.
4. Switch enhancement levels to compare prices per level.

### Registration waiting list

1. Tap the "waiting list" card on the trade market screen to open the live list.
2. Changing your region in [Settings](/features/settings/) reconnects the list to that region.

### Templates

The main screen shows Karanda's built-in templates alongside the ones you create.
Tap a card to see the result calculated from live prices.

**There are four kinds.**

| Kind | Use it when you ask |
|---|---|
| Unit price | "What's the cheapest way to get one crystal?" |
| Shopping list | "How much to buy all of this?" |
| Materials to results | "Is there profit in buying these and selling the result?" |
| Method comparison | "Which way of making this is cheapest?" |

**Creating one**

1. Tap the "add template" card at the bottom of the main screen.
2. Name it and pick the kind. The input fields change with the kind.
3. Add items by search. Items you cannot buy on the market are searchable too —
   for those you enter the price yourself.
4. For materials that are not in the item list at all, use "add a non-tradable item"
   and type a name and price.

**Editing a built-in template**

Built-in templates stay read-only. Use the copy button in the top right to
**copy it to your templates**, then edit the copy. The original stays intact, so a game update
that changes it will not touch yours.

### Market fee and mastery

On a profit template, tap the chips above the summary to change the conditions.

- **Fee**: accounts for the Value Pack, Merchant's Ring, Crescent trade pass, and family fame,
  and shows both the before-tax and after-tax amounts.
- **Mastery**: cooking, alchemy, and processing mastery change how many results you get.
  Enter the number and Karanda works out the multiplier.

::: warning They apply differently
**Mastery applies to every template using the same life skill**, while
**the fee applies only to that one template.**
:::

### Method comparison

For items with several crafting methods — Sovereign weapons, for example — Karanda lays the
methods side by side, highlights the cheapest, and shows how much more each other method costs.

Some material slots accept **any item of a kind** ("a Blackstar weapon"). Karanda looks up the
whole category and **picks the cheapest for you** — there is nothing to choose.

### Cooking box

1. Pick the cooking box card on the main screen. There are six boxes to choose from.
2. Enter your contribution points and mastery.
   - **Deliveries = contribution points ÷ 2**, calculated for you.
   - Mastery decides the silver bonus bracket.
3. Materials are sorted by stock first, then by total cost (unit price × required amount).

## Good to know

- The region used for lookups follows your [Settings](/features/settings/).
- On the web, leaving the waiting list screen drops the live connection and returning
  reconnects it (this saves data). The Windows app keeps the connection either way.
- **The cooking box and cooking templates share one mastery value.** Changing it in one place
  changes the other. A mastery you set earlier in the cooking box carries over.
- Items with no stock cannot be bought however cheap they are, so they sink to the bottom
  and are dimmed.
- Items you cannot buy on the market are marked as manually priced. That value is yours, not a
  live price, so it does not update when the in-game price moves.
- Gear with Caphras levels loses them when listed on the market, so it cannot be bought directly.
  Karanda prices it as **the gear plus the Caphras Stones it needs**.
- Delivering one cooking box per 2 contribution points is the game's rule, reflected as is.
