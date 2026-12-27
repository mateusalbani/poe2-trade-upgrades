# PoE2 Trade Upgrades: a skill for Claude

A skill that turns Claude into an upgrade advisor for **Path of Exile 2**. It reads your build, searches the official trade site for better items, and compares them by simulating your whole set. You decide what to buy.

## ⚠️ Read this before using it

**Automatic trade search is against Path of Exile's rules.** The [Terms of Use](https://www.pathofexile.com/legal/terms-of-use-and-privacy-policy) forbid automated software on the website, and the [developer docs](https://www.pathofexile.com/developer/docs) forbid reverse-engineering endpoints outside the official documentation, which is what this search relies on. **It could lead to action against your account, including losing access. Use it at your own risk.**

The skill only searches listings and shows you the items. It doesn't enter the game, trade, message sellers or buy anything. That does not make it allowed, because the rules cover the website too.

Many players use tools that query the trade site, and as of December 2026 I haven't seen Grinding Gear Games confirm a ban for searching alone. Even so, some players on the official forum say they were banned after using tools like these ([example 1](https://www.pathofexile.com/forum/view-thread/3777565), [example 2](https://www.pathofexile.com/forum/view-thread/3907486)), and the company says it [can't guarantee that any tool is allowed](https://www.pathofexile.com/forum/view-thread/3637217). Don't treat this as safe.

The skill searches automatically by default and shows a short version of this warning before the first search. If you'd rather search yourself, just say so: it gives you the filters, and you paste back the items you found.

## What it does

- **Searches the trade site** for instant-buyout items that fit your build and budget, and gives you a table with a link to each one.
- **Understands your build** before suggesting anything: main skill, damage type, defences, attributes and future plans.
- **Keeps all four resistances at 75%** (fire, cold, lightning and chaos). If a plan drops one of them below that, it won't recommend it.
- **Checks attributes**, so you don't buy an item and lose the ability to use your weapon or gems.
- **Accounts for Flux**, which changes the element of a resistance. A great item with the "wrong" element isn't thrown out.
- **Points out cheap improvements** to gear you already own: quality, runes and catalysts, with before, after and price.
- **Converts your budget** between exalted, chaos and divine using the day's rates.
- **Warns you when something doesn't add up**, such as paying for a mod that becomes useless with a keystone you plan to take.

## What it doesn't do

- **It doesn't buy anything, trade or touch the game.** You open the links and buy the items yourself.
- **It doesn't guarantee prices or availability.** Check the item before you buy.

## How it works, step by step

1. **You ask.** For example: "I want to be tankier without losing damage, and I have 20 divines".
2. **It builds a profile of your build.** It reads your character's public page on poe.ninja. If it can't open the page, it asks you to paste your item text (in game, Ctrl+C while hovering over the item) or send screenshots.
3. **It checks for contradictions** between what you asked for and your build, and warns you before you spend.
4. **It shows the warning** above, in short form, before the first search.
5. **It searches** each slot automatically, using your build's filters and your budget.
6. **It simulates the whole set**, with the items you keep and the new ones, and shows resistances, attributes, life and total cost.
7. **It recommends** what to buy, with links, says which Flux to use on which item, and ends with 2 or 3 cheap improvements.

## Installation

Automatic search needs a browser that Claude can control, such as Claude in Chrome. Manual mode works without one.

### In the Claude app (web or desktop)
1. Download `poe2-trade-upgrades.zip` from this repository.
2. In Claude, open the skills area and choose the option to upload a skill.
3. Upload the ZIP and keep the skill turned on.

Menus change from time to time. If you can't find the option, follow the [official skills guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code
Copy the `poe2-trade-upgrades` folder to `~/.claude/skills/`.

## Configuration

There is a configuration table at the top of `SKILL.md`:

| Field | What to put |
|---|---|
| poe.ninja account | your account, in the format `Name-0000` |
| Main character | the character's name |
| League | the league you play in |
| Build defence | armour, evasion, energy shield or hybrid |
| Minimum movement speed on boots | the lowest value you accept |
| Charm slots on belt | the minimum you want |
| Unique items | whether it may suggest uniques or only rares |
| Trade search | automatic (default) or manual |

If you leave it blank, it asks you in the conversation. It answers in whatever language you write in.

## Example requests

- "I have 5 divines. Which slot should I upgrade first?"
- "I want to cap chaos without losing life. Find me options up to 3 divines per item."
- "Compare these three rings with the one I'm wearing." (then paste the items)
- "What can I improve on my gear without buying new items?"

## Limitations

- The rune, catalyst and Flux values are from version **1.0**, checked in December 2026. The game changes with every patch, so the skill tells Claude to check poe2db and poe.ninja.
- Automatic search relies on an undocumented part of the trade site and can stop working at any time.
- Damage and defence figures are estimates. For precise numbers, use Path of Building.
- Claude can make mistakes. Check the numbers before a big purchase.

## Updates and suggestions

I'm constantly developing this skill, so new updates are likely. Suggestions for improvement are welcome: open an issue in this repository.

## Files

- `poe2-trade-upgrades/SKILL.md`: the skill's instructions.
- `poe2-trade-upgrades.zip`: the same folder, ready to upload to Claude.

## Disclaimer

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.

It also has no affiliation with poe.ninja, poe2db or Anthropic.
