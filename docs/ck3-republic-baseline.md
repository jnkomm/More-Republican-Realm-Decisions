# What CK3 already does with republics (patch 1.21)

**Status: provisional.** The wiki, Paradox and ck3db sites could not be opened from the environment this was written in. Everything here comes from search-engine summaries of those pages (December 2026) and none of it was checked against game files.

## Key facts

- The **Silk & Silver** expansion (17 Nov 2026, with free patch 1.21 "Florin") made republics **playable**. Hotfixes up to 1.21.2 are mentioned.
- **Rulers** are normally elected, and an **Assembly** of patricians votes on laws. Default term is 10 years. Despotic laws can avoid elections.
- **Tiers:** a county-tier republic is limited to the Communal administration and one patrician family. Duchy tier opens the full system. "Grand Republic" is a tier law.
- **Administrations:** Communal, Civic, Popular, Maritime, Noble, Roman.
- **Assembly structures:** Patrician Assembly, Governing Council, General Assembly, Parliament, Communal, Roman Senate.
- **House Ambitions:** Commerce, Aggrandizement, Communal, Signorial, Agitation (one guide adds Overthrow Government).
- Other systems: Trade Posts, Trade Leagues.

## Republics on the map

- Venice: every start date. Pisa: from 1060. Genoa: from 1099.
- 1178: many Italian communes, including Florence, Siena, Padua and Milan.
- East Slavic republics such as Novgorod start with the Noble administration.
- Iceland: status not confirmed.

## Existing decisions to avoid duplicating

ck3db lists 12 "Republic Decisions" and 14 "Republican Decrees". Only these names were found:

| Name | What it does |
|---|---|
| Adopt Republican Ideals | Landed ruler converts the realm to a republic |
| Adopt Republican Ways | Tribal equivalent |
| Restore the Roman Republic | Needs the Grand Republic law and high prestige |
| Overthrow Government | Landless patrician seizes the republic |
| Tax Relief | Popular opinion for less tax |
| Finance War Effort | Decree; effect not found |
| Request Banishment Approval | Assembly vote to banish |
| Request Execution Approval | Assembly vote to execute |
| Request Relief from Bankruptcy | Effect not found |

## Scripting leads (unverified)

- Vanilla republic decisions are reported to be in `gdp_republic_decisions.txt`.
- 1.21 is reported to add `ai_approval` and `requires_approve` for decisions, which may be how Assembly votes attach to them, plus an `add_decision_cooldown` effect.

## Needed from the game files

From a 1.21.x install, under `Crusader Kings III/game/`:

1. `common/decisions/`: the republic and decree files, for the full vanilla list and house style
2. `common/governments/`: the exact republic government key
3. `common/laws/`: administration, assembly and tier law keys
4. `common/scripted_triggers/` and `common/scripted_effects/`: republic files
5. `events/`: the republic event files

## Open design question

If the mod relies on Silk & Silver features, players need the DLC. The alternative is a smaller set of decisions that also works without it, which is only possible if non-DLC rulers can hold a republic government at all. That is unconfirmed.
