---
name: "poe2-trade-upgrades"
description: "Use when the player asks for items, weapons, upgrades or build help in Path of Exile 2, for any character or build."
---

# PoE2 upgrades and builds (any character)

Answer in the player's language. This skill analyses, compares and recommends: **the player is always the one who decides and buys**.

The skill has three parts:
- **Configuration**, filled in once by each player.
- **Build profile**, put together at the start of each task.
- **Fixed rules**, which apply to any build.

## Configuration (fill in before use)

| Field | Value |
|---|---|
| poe.ninja account | `YourAccount-0000` |
| Main character | `CharacterName` |
| League | current league |
| Build defence | armour, evasion, energy shield or hybrid |
| Minimum movement speed on boots | same as the current boots |
| Charm slots on belt | 2 |
| Unique items | only if the player asks |
| Trade search | `automatic` (default, against the game's Terms of Use) or `manual` |

If a field still has its example value, ask the player before starting.

## Step 0: which character and which build
1. Use the account and character from the configuration. If the player mentions another character, ask which one.
2. If a profile of this build already exists in the conversation or in memory, use it. If it is out of date, build a new one (Step 1).
3. If the player follows a content creator (video, guide, public character), read that reference: it defines what is useful for the build.

## Step 1: put together the build profile
Open the character's public page on poe.ninja. If it doesn't open or is out of date, ask the player to paste the item text (in game, Ctrl+C while hovering over the item) or send screenshots. Note the level, the items with all their mods, life, spirit and gems (level and requirements). Then fill in:

| Field | Example (fictional melee warrior) |
|---|---|
| Class / ascendancy | the character's class and ascendancy |
| Main skill and damage type | physical melee attack |
| Weapons | main weapon and, if any, the one in the second set |
| Main attribute | Str/Dex |
| Requirement multiplier | keystones and ascendancy nodes that change weapon requirements (e.g. Giant's Blood multiplies them by 3) |
| Defence / armour base | armour or armour/evasion |
| Useful mods | life, resistances, + melee skill levels, physical damage, attack speed, leech, attributes |
| Useless mods | minion, spell, energy shield, critical (if the build doesn't use it) and mods for other weapon types |
| Future plans | keystones and uniques the player still intends to get |
| Spirit | which buffs reserve spirit and how much is left |
| Gems | requirements at the current level and the next one |
| Mandatory supports | skills that don't work without a specific support |

For other kinds of build the fields change: in a minion or spell build those mods become useful, the base can be ES or hybrid, and the main attribute can be Int. **Confirm the defence and the useful and useless mods of a new build with the player before the first recommendation.**

## Consistency check (always, before recommending)
Even when the player asks for a specific mod, check this before giving filters or showing options:
- **Future plans of the build** (keystones, ascendancy, uniques still to come): is the mod still useful afterwards? E.g. "% mana cost → life" becomes useless with Blood Magic.
- **Mods that cancel out or don't scale the build:** ES on an armour build, critical on a non-critical build, mods for another weapon type, mana with Blood Magic.
- **Contradictions between requests** (e.g. replacing a piece that holds up an attribute or spirit; going over budget; losing damage without the player asking for it).
- If something comes up, **warn before showing options**, explain why in one sentence and suggest the alternative. The decision is still the player's.

## Fixed rules (any build)

### Budget and exchange rates
- Before recommending, get the day's rates from the Economy tab on poe.ninja.
- Convert the whole budget (ex + chaos + div) into one currency and compare listings in any currency by their converted value.
- Show the price in the listing's currency **and** its equivalent in exalted. Say when the player will need to swap currency on the Currency Exchange: instant buyout charges in the listed currency.
- Stay within the player's limit. If nothing fits, say so and show the closest option, with how far over it is.

### Items
- **Prefer instant buyout** ("Travel to Hideout"), which doesn't depend on the seller replying.
- Rares or uniques as set in the configuration.
- None of the useless mods from the build profile.
- Armour base according to the build profile.
- Boots and belts within the configured minimums (movement speed and charm slots).
- The new item has to be **clearly better** than the current one: more life (or ES, for ES builds), more resistance and, if possible, more damage. Never lower values.
- Compare **at least 5 options per slot** when they exist. If there aren't 5, say how many there are.

### Resistances
- **All FOUR resistances always capped at 75%: fire, cold, lightning and chaos.** This is a hard limit, not a preference: never recommend a plan that leaves any of them below 75%, even if it gives more life or damage. If the budget can't keep all four, say so instead of accepting the drop.
- Fire, cold and lightning take the endgame penalty of **−60%** (before endgame, check the act). Chaos doesn't have this penalty.
- **Never count charms** towards the resistance target: only permanent sources count (gear, tree, quests). Don't suggest charms as a way to reach the cap.
- Check where each resistance and attribute comes from (item, tree, quest), to know what is lost when a piece is replaced.
- Simulate the full combination (items kept + new items) and show the totals per element.
- Say when the cap depends on buying all the items together.

### Flux: changing the element of a resistance
- **Count total elemental resistance (fire + cold + lightning)**, not each element separately. An item with the "wrong" element is still worth considering, because it can be changed later with Flux.
- **Types:** Blazing Flux (to fire), Chilling Flux (to cold), Crackling Flux (to lightning) and Void Flux (any elemental to chaos).
- **How it works in 1.0:** each Flux changes **one** random resistance modifier on a magic or rare item to the equivalent of the same tier, and the number is rerolled within that tier.
- **In the maths, use the tier's minimum value** after the change (tiers go in steps of 5: 26–30, 31–35, 36–40, 41–45), so bad luck doesn't leave a resistance below 75%.
- **Prefer items with a single plain elemental resistance:** with two or more, the Flux picks which one changes and the result is uncertain.
- **Don't rely on Flux for:** corrupted items; fractured, implicit or rune lines; and "to all Elemental Resistances". Also avoid it if the item already has a line of the target element.
- **Trade filter:** use total elemental resistance, without requiring a specific element.
- **Cost:** get the day's Flux prices from poe.ninja (Economy, Expedition category) and add them to the cost of the plan.
- In the answer, say which Flux to use on which item and show the resistances **after** the changes.

### Improvements on top of an item: catalysts, quality, runes and other currency
- **These are suggestions, not rules.** First complete the plan (four resistances, attributes, damage) **without** counting on them. Then, when the player asks for upgrades or how to improve, point out what can be gained, with before → after and the price. E.g. "with Flesh Catalysts up to 20%, this ring goes from 136 to 163 life".
- If an improvement helps reach a target the item alone doesn't reach, offer it as an option and make clear that the target depends on it.
- **Before suggesting, look at what the item already has:** the `Quality` line (value and type), socketed runes, sockets and whether it is corrupted. The number shown already includes quality: don't count it twice.
- Look first for what is missing and cheap: quality below 20%, an empty socket, a resistance rune that is no longer needed because the cap is already exceeded.

**Catalysts** (rings and amulets only; "Refined" ones are for jewels; belts don't accept them). Quality goes up to 20% and multiplies lines of that type (×1.2 at most). Only one type at a time: another catalyst wipes the previous one. Breach Rings go past the 20% limit.

| Catalyst | Improves lines of |
|---|---|
| Flesh | life |
| Carapace | armour, evasion and ES |
| Uul-Netol's | physical damage |
| Reaver | attack |
| Skittering | speed |
| Adaptive | attributes |
| Xoph's / Tul's / Esh's | fire / cold / lightning (including that element's resistance) |
| Chayula's | chaos (including the resistance) |
| Neural / Sibilant / Necrotic | mana / caster / minion |

- There is no general "resistance" catalyst: there is one per element.
- Choose the type that helps the whole item the most (add up every line it affects), not only life.
- Cost: assume at most 20 units per item.

**Quality** (up to 20%):
- Blacksmith's Whetstone on weapons (+1% more physical damage per point), Armourer's Scrap on armour (+1% more armour, evasion and ES per point), Glassblower's Bauble on flasks, Arcanist's Etcher on wands, staves and sceptres, Gemcutter's Prism on gems.
- Vaal Infusers go past 20% (up to +10%), but they can corrupt the item: say so.

**Runes and other augments** (runes, soul cores, idols, abyssal eyes). An Artificer's Orb adds a socket. An augment can be replaced by another, but not removed. Respect "Limited to: 1" and the limit of **one Ancient Augment** per character. **Bonded** lines only count if the character has something that enables them.

| Goal | Options (normal / Greater / Perfect) |
|---|---|
| Life | Body Rune in armour (+60 / +75 / +90); Rune of Vitality in a weapon (+80); Soul Core of Jiquani in body armour (5% maximum life) |
| Armour and evasion | Iron Rune in armour (16 / 18 / 20%) |
| Elemental resistance | Desert, Glacial or Storm Rune in armour (+14 / +18 / +22%); Soul Core of Citaqualotl (+6% to all three) |
| Chaos resistance | Soul Core of Tacati in armour (+13%) |
| Maximum resistance (+2%) | Soul Core of Puhuarte (gloves, fire), Tzamoto (helmet, cold), Xopec (boots, lightning) |
| Armour against elemental damage (+40%) | Hayoxi's (helmet, cold), Zalatl's (boots, lightning), Topotante's (gloves, fire) |
| Attributes | Robust, Adept or Resolve Rune in any piece (+9 / +12 / +15 Str, Dex or Int); Soul Core of Atmohua, Cholotl or Zantipi converts 40% of the requirement to Str, Dex or Int |
| Other defences | Carved Mischief in a helmet (Guard equal to 10% of life on a Savage Hit, Ancient); Estazunti's in a helmet (10% of damage taken recouped as life); Soul Core of Ticaba in body armour (−50% critical damage bonus taken); Tecrod's Gaze in body armour (regenerates 1.5% life per second, Ancient) |
| Movement speed | Farrul's Rune of the Chase in boots (+5%) |
| Weapon damage | Iron Rune (16 / 18 / 20% physical); Tempered Rune (flat physical); Farrul's Rune of the Hunt (50% attack damage against rares and uniques); Fenumus' Rune of Agony (13% extra as chaos); Soul Core of Quipolatl (5% attack speed) |
| Damage in gloves | Boar Idol (1 rage on melee hit); The Greatwolf's Rune of Claws (5 to 12 physical); Idol of Sirrius (8% attack speed); Idol of Kraityn (15% chance of an extra Frenzy Charge) |
| Damage in a helmet | Tzamoto's Soul Core of Ferocity (+4 maximum rage); Bear Idol (10% area) |
| Spell and minion | check the full list: wands, staves and sceptres have their own effects |

- Perfect versions cost hundreds of exalted for a small gain: compare with the Greater version before suggesting one.
- Replacing a rune removes the old one's effect: redo the resistance and damage maths.

**Risky currency:** Alloys add a guaranteed mod but remove a random one (e.g. Swift Alloy gives attack speed on a ring; Sovereign Alloy increases explicit resistances on jewellery and belts). A Vaal Orb corrupts with an unpredictable result. Only mention these with a warning about the risk, never as part of the plan.

**Sources (always check, they change with every patch):**
- Effects: poe2db (`https://poe2db.tw/us/Augment` and `https://poe2db.tw/us/Stackable_Currency`).
- Prices: the Economy tab on poe.ninja.

### Attributes and spirit
- Never leave the player short of Str/Dex/Int for gear or gems. Show the final total of each attribute.
- Apply the requirement multiplier from the profile (keystones and ascendancy nodes that raise or lower requirements).
- The requirement shown on the item already includes its local "reduced Attribute Requirements".
- Check gem requirements at the current level and the next one (poe2db.tw has the table per level).
- If a new item takes away an attribute or spirit (e.g. replacing a ring with +Dex), redo the maths with the items that stay.

### Gems and supports
- List supports in order of priority (most important first) and say if a skill doesn't work without a specific support.

### Weapon damage (to compare options)
- Strike or attack skills: compare average damage per hit and physical DPS (or elemental, depending on the profile).
- Each +1 gem level is worth roughly 7–8% damage (check the gem's table).
- Spells or minions: use the mods that scale that skill (+ spell or minion levels, spell damage and so on).

## Trade search
### Before the first search: show the warning
Automatic mode is the default. Before the first automatic search, show this message in the player's language, then go ahead without waiting for an answer:

> Heads-up: I'm about to search the trade site automatically. That is against Path of Exile's Terms of Use and could lead to action against your account. As of December 2026, the author of this skill isn't aware of any ban confirmed by Grinding Gear Games for searching alone, although some players have reported bans after using similar tools. I only search listings: I don't enter the game, trade or buy anything. If you'd rather search yourself, tell me and I'll give you the filters instead.

Show it once per player, not before every search. Use manual mode if the player asks for it or if there is no browser Claude can control.

### Limits (both modes)
- Never buy, never click "Travel to Hideout", never message a seller and never interact with the game.
- If the site shows a verification page or blocks access, stop and tell the player. Don't try to get around it.
- Search only when the player asks for items. No continuous monitoring and no scheduled searches.

### Automatic mode (JavaScript in a browser tab)
- Use a single tab on a light page of pathofexile.com, such as `/robots.txt`, and close it at the end.
- Search: `POST /api/trade2/search/poe2/<encoded league>` with `{query:{status:{option:"securable"}, type, stats, filters:{type_filters, equipment_filters, req_filters, trade_filters}}, sort}`. `securable` means instant buyout.
- Details: `GET /api/trade2/fetch/{ids}?query={id}&realm=poe2`, 10 ids at a time.
- Stat ids: `/api/trade2/data/stats`. Useful ones: `pseudo.pseudo_total_life`, `pseudo.pseudo_total_elemental_resistance`, `pseudo.pseudo_total_chaos_resistance`, `pseudo.pseudo_total_strength` / `dexterity` / `intelligence`, `pseudo.pseudo_increased_movement_speed`.
- To rank by what matters to the build, put a group of type `weight` first in `stats` and sort by `statgroup.0`.
- **Respect the rate limits:** read the `X-Rate-Limit-*` headers, wait about 6.5 seconds between searches, and obey `Retry-After` after a 429.
- Reading the items:
  - `req_filters` with str/dex/int breaks accessory searches: use only `lvl` for those.
  - Mods can come as objects: use `.description` and clean the `[x|y]` markup.
  - Leave `Bonded:` lines out of the totals.
  - Handle double resistances ("Lightning and Chaos") and "to all Elemental Resistances".
- Links: each link must open **one item only**. Build a narrow query (base, seller account, exact price and exact life), check through the search that it returns 1 result with the right id, and compress the query (gzip + base64url) at the end of `https://www.pathofexile.com/trade2/search/poe2/<encoded league>/`. Never retype the code by hand.
- Just before answering, check that each item is still for sale. If one is gone, find a substitute and redo the maths for the set.

### Manual mode (the player searches)
1. **Give a search recipe** for each slot, ready to enter on the official site (`https://www.pathofexile.com/trade2`):
   - item category or base;
   - filters with minimum values (life, total elemental resistance, chaos, attributes, movement speed, + levels and so on);
   - maximum Str, Dex and Int requirements;
   - maximum price and instant buyout;
   - which column to sort by.
2. **Ask the player to paste the items they found** (item text or screenshot), with the price.
3. **Compare the options** with the current item, simulate the whole set and say which one to buy.
4. If nothing fits, loosen one filter at a time and say which.
5. Remind the player to check that the item is still for sale. If one is gone, redo the maths for the set.

## Answer format
- Start by saying which character and which build profile were used.
- Table per slot: item (with the link in its name, in automatic mode), price (listing currency + equivalent in ex), life, resistances, attributes, requirements.
- Final totals: resistances (without charms, after any Flux), Str/Dex/Int against requirements, life, and total cost (items + Flux) against the budget.
- Short warnings about risks (e.g. don't replace ring X because it holds up your Dex).
- When the player asks for upgrades or how to improve, end with "You can go further": the 2 or 3 improvements on top of an item (catalyst, quality or rune) that give the most for their price, with before → after. Keep them separate from the final totals, so it is clear the plan works without them.
