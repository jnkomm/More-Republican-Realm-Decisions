# What CK3 already does with republics (patch 1.21)

**Status:** the overview below comes from search-engine summaries (December 2026) and is only partly checked. The section on script keys was checked against published 1.21 game data.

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

## Script keys (checked against 1.21 data)

Source: script bodies on ck3db.com and the script docs on the CK3 wiki, December 2026.

| Purpose | Script |
|---|---|
| DLC check | `has_gdp_dlc_trigger = yes`; titles use `dlc_feature = silk_and_silver` |
| Is a republic | `government_has_flag = government_is_republic` |
| Is its elected ruler | `gdp_is_assembly_head_trigger = yes` |
| Tier laws | `republic_tier_county`, `_duchy`, `_kingdom`, `_empire` |
| Administration | `republic_type_communal`, `_civic`, `_popular`, `_maritime`, `_noble`, `_roman` |
| Assembly structure | `republic_assembly_composition_patrician`, `_council`, `_general`, `_parliament`, `_communal`, `_roman_senate` |
| Assembly members | `any_full_assembly_member`, `every_full_assembly_member` (from a title) |
| Refresh the Assembly | `update_assembly = yes` |

Rules that shape the mod:

- A republic's title must be purely titular (`gdp_is_republic_title_trigger`).
- A tier law is only kept while the ruler's highest title has the same tier.
- Fixed term lengths are only kept under a succession law that uses terms, so not for a despot.
- 1.21 renamed county opinion to popular opinion, and development to prosperity.

## Decision taken

The mod requires Silk & Silver.
