# More Republican Realm Decisions

A Crusader Kings III mod that gives republics new decisions, and nine historical republics to proclaim.

- **Game version:** 1.21
- **Requires:** the Silk & Silver expansion. Without it, no decision appears.
- **Status:** not yet run in the game. See [Testing](#testing).

## Install

Copy `more_republican_realm_decisions/` and `more_republican_realm_decisions.mod` into `Documents/Paradox Interactive/Crusader Kings III/mod/`, then enable the mod in the launcher.

## Institutions

All need you to be the elected head of a republic of duchy tier or higher. Where the Assembly votes on decrees, enough members must also have a non-negative opinion of you for most of them; the share follows your Approval Threshold law.

| Decision | Who can take it | Main effect |
|---|---|---|
| Close the Great Council | Latin heritage or Republican Legacy | Patrician Assembly; trade up, popular opinion down for 25 years |
| Enact the Ordinances of Justice | Latin heritage or Republican Legacy, with Guilds | Opens the Assembly; people pleased, patricians angry |
| Summon a Foreign Podestà | Latin heritage or Republican Legacy | A hired magistrate, who may not want to leave |
| Establish the Council of Ten | Latin heritage or Republican Legacy, kingdom tier or higher | Protection from schemes; later the Ten bring you a name |
| Redeem the Serfs | Christian; Latin, Frankish, Central Germanic or Iberian heritage, with Manorialism | Large payment for prosperity; feudal neighbors disapprove |
| Found a Public Bank | Latin heritage, Republican Legacy or Catalan, with the third currency innovation | Commerce for 40 years; later the creditors call |
| Ring the Veche Bell | East Slavic heritage | Levies and unity, or a brawl |
| Elect by the Pot | Dravidian heritage; Hindu, Buddhist or Jain | Five-year terms, honest committees |
| Recite the Law | North Germanic heritage, Learning 8 | Vassal opinion, less tyranny |
| Convene the Council of Elders | Muslim; Arabic, Berber or Somali heritage, or Andalusian | Clergy and Assembly opinion, piety |

## Special republics

Each can be proclaimed once per campaign, only by decision. You must already hold the matching republic tier law, be at peace, and have your capital in the right place with at least 30 popular opinion. The new title replaces your old one at the same tier, and your capital gains a permanent modifier.

| Title | Tier | Culture and faith | Complete control of | Prestige level | Era |
|---|---|---|---|---|---|
| Golden Ambrosian Republic | Kingdom | Lombard, Cisalpine or Italian; Christian | Lombardia | 3 | High Medieval |
| Florentine Republic | Kingdom | Italian, Cisalpine or Lombard; Christian | Toscana, Pisa | 3 | High Medieval |
| Lord Novgorod the Great | Kingdom | East Slavic | Novgorod, Vepsia | 3 | Early Medieval |
| Vajji Confederacy | Kingdom | Indo-Aryan; Buddhist, Jain or Hindu | Tirabhukti, Magadha | 4 | Early Medieval |
| Icelandic Commonwealth | Duchy | Icelandic, Norse or Norwegian | Iceland | 2 | Early Medieval |
| Frisian Freedom | Duchy | Frisian | Frisia | 2 | Early Medieval |
| Dithmarschen | Duchy | Saxon or Old Saxon | Dithmarschen (county), and a Popular Republic | 2 | High Medieval |
| Republic of Córdoba | Duchy | Andalusian; Muslim | Córdoba | 2 | Early Medieval |
| Republic of al-Ahsa | Duchy | Arabic heritage; Qarmatian | al-Hasa, Bahrain | 2 | Early Medieval |

Cultures descended from those named also qualify. All must be independent, except the Frisian Freedom and Dithmarschen, which may also answer directly to an independent liege of higher rank, as they did to the emperor.

Venice, Genoa, Pisa, the Hanseatic League, the Lombard League and the Roman Republic are left out because the base game already has them.

### The Swiss Republic

**Form the Swiss Republic** is the republican version of the base game's Form the Swiss Confederation. It needs the same land (complete control of Old Switzerland), the same cultures (Central Germanic, Frankish or Latin heritage) and prestige level 3, but no emperor above you. It costs 500 prestige and 500 treasury (or gold).

- Any ruler of duchy tier or lower who could adopt republican government can take it, and becomes a republic first. The head of an existing republic, up to kingdom tier, can take it too.
- You become a kingdom-tier republic with the matching tier law, without meeting that law's usual requirements.
- You may be independent, or a vassal of an emperor. The game does not allow a kingdom under a king.
- Only one Switzerland can be formed per campaign, whether confederation or republic.

Design choices worth knowing:

- The titles hold no de jure land, because the game only treats a title as a republic's if it has none.
- Trade monopolies, title men-at-arms and your Trade League seat move to the new title. An old title that has de jure land is kept rather than destroyed.
- Raising a special duchy to kingdom tier through the normal tier law replaces it with a generic title, as the base game does with any republic.

## Declare Republican Independence

Any vassal whose primary title is a duchy, who completely controls its de jure land and who could adopt republican government can take this decision. Administrative vassals and merchants cannot, as with the base game's independence war. It costs 500 prestige, has a ten-year cooldown, and needs you to be at peace with no truce with your liege.

- It starts the base game's Independence War against your liege.
- A Citizen Militia joins you the next day: 250 levies, 150 pikemen and 100 crossbowmen for each county in your realm, counting up to 15 counties. It disbands when the war ends.
- If you enforce demands you get the usual result, independence, and then the base game's republic founding event. Your duchy is replaced by a republic of the same tier that keeps its coat of arms and color.
- White peace and defeat work as in any Independence War. On defeat your liege imprisons you and may revoke a title.
- AI rulers use it only if their culture is Latin or has Republican Legacy, they dislike their liege, and they have at least half the liege's strength.

## Republican Supremacy

**Call for Republican Supremacy** raises a Grand Republic to **hegemony tier**. You must be independent, hold the Grand Republic law and lead a Trade League with:

- Cohesion level 4, Mercantile Union (95 or more)
- at least 10 members
- a capital that is a World City (Settlement Size 10)

It costs 5,000 prestige and 3,000 treasury (or gold), and makes you a **Supreme Republic**. The gains continue the steps between the base game's republic tier laws, except for domain limit, where the decision itself gives +10. Totals:

| | Republic | Most Serene | Grand Republic | Supreme Republic |
|---|---|---|---|---|
| Title tier | Duchy | Kingdom | Empire | Hegemony |
| Domain limit | +3 | +4 | +5 | +15 |
| Vassal limit | +5 | +10 | +15 | +20 |
| Trade posts | +1 | +2 | +3 | +4 |
| Trade routes | none | +1 | +1 | +2 |
| Trade competitiveness | +30 | +40 | +50 | +60 |
| Trade capacity | +10 | +15 | +30 | +45 |

The bonus belongs to the republic, so it passes to each new ruler along with the title. The Roman Republic is already a hegemony, so it keeps its own title and gains only the bonus.

### Form a Senate

A Supreme Republic can take **Form a Senate** once, for 1,000 prestige, if its assembly backs the ruler. It adopts the Roman Senate assembly structure, which the base game keeps for the Roman Republic, along with its Senate size laws.

- The republican members of your current assembly become the first Senators.
- You then appoint and expel Senators through vassal interactions, under the base game's rules. Expelling costs 75 prestige.
- The Senate belongs to the republic, so later rulers keep it, and you can switch back to it if you change assembly structure.
- As in the base game, at least 80% of the seats must be filled before laws can pass.

## The Capitol District

A Supreme Republic can take **Clear Ground for the Capitol** once, for 1,000 prestige and 800 treasury (or gold). It adds a permanent district slot to your capital and builds a level 1 Capitol District in it.

- It is a standard district, so it works in capitals that already have a wonder or a Great Plaza.
- It cannot be built any other way, or replaced by another district.
- It works only while its holder is a republic.
- If your capital shrinks and loses slots, the game switches off the lowest districts in your list. Keep the Capitol at the top.

The district has four levels. The decision pays for the first, and the others cost 600, 1,200 and 1,800. Level 1 gives two district slots and one building slot, and each further level adds one of each. At level 4 it gives +5 district slots, +4 building slots, +15% civic taxes, +10 popular opinion and +10% prestige.

A World City normally has seven district slots, so level 4 makes twelve, not counting the Capitol's own. That is room for all seven urban districts, plus Royal Household, Bureaucratic, Walls and Military, with one to spare.

You choose four buildings from ten. Each has four levels, costing 200, 400, 800 and 1,600, and needs the district at the same level. Values at level 4:

| Building | Effect |
|---|---|
| Senate House (needs the Roman Senate law) | +10 vassal opinion, +10 vassal limit |
| State Treasury | +20% civic taxes, +15% urban taxes |
| League Exchange | +30 trade competitiveness, +1 trade route, +15% commerce taxes |
| Republican Arsenal | +2 title men-at-arms regiments, +20% levies |
| High Tribunal | +10 control, +10 popular opinion, -25% tyranny gain |
| Great Aqueduct | +50 settlement size baseline, +20% prosperity growth, +20 plague resistance |
| State Archive | +3 learning, +15% lifestyle experience |
| Hall of Envoys | +3 diplomacy, +10 independent ruler opinion |
| Triumphal Way | +20% prestige, +10% renown, +25% knight effectiveness |
| Public Works Office | -15% building cost, 15% faster construction |

Taxes, levies and building discounts apply to your whole domain. Control, popular opinion, prosperity and plague resistance apply to the capital county.

### Found an Entrepôt

Once the Capitol District is built, this decision builds a level 1 Entrepôt District in the same holding, for 500 prestige and 600 treasury (or gold). An Entrepôt lets you import luxury goods and resell them in your own market. In the base game they exist only in fixed places and cannot be built.

The resale comes from the trade buildings inside the Entrepôt, not from the district, so the decision also builds one of them for free: Aromatic, Mercers' or Fabric. It resells only the goods that profit routes bring to your market. If your Entrepôt has no trade building, as in saves from before this was added, take **Open the First Warehouse**, which is free.

It has a slot of its own, so it uses none of your standard slots. The decision does not appear if your capital already has an Entrepôt, as Venice, Novgorod and Constantinople do. Upgrades follow the base game's own costs and innovations.

### Expand Capitol Resources

Once the Capitol District is built, this decision permanently adds three district slots to the same holding, for 500 prestige and 600 treasury (or gold). Each holding can do this once. You choose what each new slot produces, and a level 1 estate is built in it at once.

- You can only choose goods the county has the potential to produce, and each good once. A good your existing resource district makes can be chosen again.
- If the county runs out of goods, the slots left over stay as ordinary district slots. About one county in twenty has only two.
- Estates have ten levels, with the same output, taxes and costs as the base game's resource districts, and the same innovations for level 3 and above. They cannot be replaced.
- An estate has one building slot at first and four at level 7. Six buildings can go in them, with four levels each: one of the estate's own, such as Kilns or a Sugar Mill (more of its good, and tax), Weigh House (commerce tax), Craft Sheds (artisan tax), Labourers' Cottages (settlement size), Bailiff's House (control) and Estate Commons (popular opinion). They cost 30, 60, 120 and 240, and levels 2 to 4 need the estate at level 3, 5 and 7.
- The base game's own resource buildings cannot be used here, because the game ties each building to one kind of slot.
- Mines are split by mineral, so an Iron Mine Estate produces only iron.
- The base game's smaller culture and terrain bonuses, and its needs for other goods, are left out.

The game allows one true resource district per county and gives mods no way to add another. The estates are standard districts that do the same job, so anything that looks only at resource districts will not count them.

## Compatibility

The mod replaces four holding types (castle, city, temple and temple citadel, in `common/holdings/zz_mrr_holdings.txt`) and one law (Roman Senate, in `common/laws/zz_mrr_republic_laws.txt`). Both are copies of version 1.21 with small additions. It also raises the most standard districts a holding may have from 7 to 16 (`common/defines/zz_mrr_defines.txt`). The base game's limit equals what a World City capital already has, so without this the added slots do nothing. A mod that sets `MAX_DISTRICTS` lower will hide them again. Restart the game after installing, because it only reads this setting when it starts. They need updating if a patch changes the originals, and may conflict with mods that change the same entries.

## Testing

Checked without the game: every trigger, effect, law, title, culture, faith, innovation, modifier and icon used was compared with published 1.21 data, and the script was run through ck3-tiger. That tool only supports 1.19, so its reports on newer features were checked by hand.

To check in the game, with `-debug_mode` and `error.log` open:

1. Load the mod and confirm `error.log` has no line mentioning `mrr_`.
2. Proclaim a special republic. Confirm your patrician families, title men-at-arms, trade monopolies and Trade League membership all survive.
3. Repeat as a league leader, and as the Frisian Freedom under the emperor.
4. Take Call for Republican Supremacy. Confirm the new hegemony is named a Supreme Republic, still leads the league and keeps its monopolies. Then let an election pass, and confirm the modifier moves to the new ruler and leaves the old one.
5. Take Clear Ground for the Capitol. Confirm the Capitol District appears after a day or so with a building slot you can click and build in, including in a capital with a wonder, that it can be upgraded, that each level adds a district slot beyond the usual seven, that all of them can be seen and clicked in the holding window, and that Public Works Office makes construction faster, not slower.
6. Take Found an Entrepôt. Confirm the district appears at once, the warehouse you choose is built, its tooltip lists goods it resells, and the district can be upgraded.
7. Take Expand Capitol Resources. Confirm you are asked three times, a day apart, that only the county's own goods are offered, that each estate produces its good, can be upgraded and has a building slot you can use, and that the shared buildings can be built in more than one estate.
8. Form the Swiss Republic as a feudal duke. Confirm the founding event comes first, then the Swiss one, and that you hold a kingdom-tier republic.
9. Declare Republican Independence. Confirm the militia arrives, leaves when the war ends, and that winning founds the republic while losing does not.
10. Take Form a Senate. Confirm the assembly structure changes, the old members are Senators, and you can appoint and expel others.
11. Open the build menu in an ordinary city. Confirm no Capitol or estate is offered there.
12. Look at the names of the Capitol, the estates and their buildings, the building icons, coats of arms and decision pictures.

Step 2 matters most: the game's own code that dissolves patricians when a republic's title is lost was not fully visible, so the swap follows the order the base game uses.

## Background

- [Index of historical republics](docs/republics-index.md)
- [What the base game already does](docs/ck3-republic-baseline.md)
