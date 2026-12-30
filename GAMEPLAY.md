> **Spoiler warning!** This file describes the mechanics and rules of the game, and gives away many things you are meant to discover yourself. It is here to help developers know what is going on. If you want to play the game, do not read it.

# Game rules

1. This is a turn-based game for two players on a hex board, with deterministic gameplay (no dice).
2. Each player brings a party of 6 units. Every unit has a basic attack, 3 active abilities and 1 passive ability.
3. Every action costs 1 AP (Action Point), the basic attack included. Passive abilities trigger on their own and cost nothing. Each unit has 1 AP per turn, unless granted extra AP by another a*bility or game rule.
4. Each unit has movement points (MP). Each step costs 1 MP, and a unit can keep moving as long as it has MP remaining.
5. A unit can move and use abilities in any order, as long as it has MP or AP remaining.*

# Party
A party is 6 units the player builds from a shared ability catalog. See also the [Default party](#default-party).

# Board
The board is a hexagon with a radius of 4 cells (61 cells). The 2 outer columns on each side are the players' **deploy zones**: units can only be deployed into their own zone.

# Gameplay
Each player controls 6 units, deployed in waves of 3 + 2 + 1 across the first three rounds.

The game loop runs in rounds. Each round consists of a **Play Phase** followed by a **Deploy Phase**. Since players have no units on the board at the start, Round 1 skips the Play Phase and goes straight to Deploy.

**Turn order** is determined by deployment order. Player 1 always deploys first, and players alternate placing units, so a shared queue is built: P1-unit1, P2-unit1, P1-unit2, P2-unit2, and so on. Units take turns in this fixed queue each round. If a unit dies, it is removed from the queue — which may result in two consecutive turns for the opposing player.

**Round 1 — Deploy Phase:** Players place their units into their designated deploy zone, alternating one unit at a time. Once the second player places their third unit, Round 1 ends.

**Round 2 — Play Phase → Deploy Phase:** Both players play their units in the order they were placed in Round 1. Each unit has its own turn during which it can move and use abilities. Once all units have taken their turn, each player deploys 2 more units, alternating as before. Once the second player places their second unit, Round 3 begins.

**Round 3 — Play Phase → Deploy Phase:** Players now have up to 5 units each and play them as in Round 2. Afterward, each player deploys their final unit. Round 4 then begins.

**Round 4 onward:** All units are on the board. There is no more Deploy Phase — the game continues with each unit taking turns. The player who eliminates all of the opponent's units wins.

# Shield
Shield absorbs damage before HP. A unit loses 1 Shield at the end of each of its turns, unless an ability such as **Bodyguard** prevents it.

# Corpses
When a unit dies, its corpse stays on the board with 3 HP and keeps occupying its cell, so it blocks movement and deployment like any other unit.

A corpse loses 1 HP at the start of every round. When its HP reaches 0, it is removed from the board.

Corpses can be attacked by either player, whether they are friendly or enemy:
- Basic attacks, single-target damaging abilities and area abilities all hit corpses.
- **Any hit takes exactly 1 HP**, no matter how much damage it deals. A corpse withstands 3 hits or 3 rounds, in any combination.
- Abilities that move units also work on corpses: a corpse can be pushed (Power Push), pulled (Grappling Hook) or swapped with (Translocation).
- **Corpse Explosion** destroys a corpse at once and damages every enemy next to it.

A corpse is not a unit anymore:
- It has no shield and cannot receive statuses, healing or other effects.
- Hitting a corpse does not trigger passive abilities (Cover Fire, Opportunity, etc.), and destroying one does not count as a kill (Eliminate grants no AP).
- A provoked unit must still direct its damage at the provoking unit, not at a corpse.

# Action Points (AP) and Phantom Action Points (PAP)
Each action costs 1 AP, and each unit has 1 AP on their turn. Some abilities can grant extra AP.

If a team has fewer units than the opposing team, it receives **Phantom Action Points (PAP)** — extra AP equal to the difference in unit count. For example: 5 vs 6 → 1 PAP; 4 vs 6 → 2 PAP.

PAP is a shared pool for the whole team. A unit spends PAP only once its own AP is gone, and can spend at most **3 PAP per turn**. The pool is recalculated at the start of every round and whenever a unit dies, so unused PAP does not carry over.

# Impatience
To prevent stalling, starting from Round 10 each unit receives the **Impatience** buff at the start of its turn, permanently gaining +1 ATK. This stacks every round.

# Default party
Guests, new players, the bot and the tutorial use the built-in party. It is a classic build made of Tank, Warrior, Rogue, Mage, Ranger and Healer.

---

# Adventure
A single-player mode. The player leads a party of up to 4 heroes down a dungeon of 10 levels, fights whoever lives there, and looks for the way out at the very bottom. Whoever gets there may go on below, as deep as they can.

Battles follow the rules above, with the differences listed in [Battles](#battles). Levels, foes and loot are random, and different in every adventure.

## Starting out
The player takes one of six built-in heroes, or makes one of their own: portrait, name, story, weapon, personality and stats. The stats of an own hero have to balance, as in the arena.

| Hero | HP | ATK | MP | Weapon | Personality |
|---|---|---|---|---|---|
| Bas | 20 | 1 | 3 | Gladius | Undying Will |
| Grit | 10 | 3 | 3 | Battle Axe | Frenzy |
| Fletch | 10 | 3 | 2 | Longbow | Cover Fire |
| Silver | 10 | 2 | 4 | Stiletto | Opportunity |
| Mist | 10 | 2 | 3 | Crystal Wand | Focus Field |
| July | 15 | 1 | 3 | Crystal Wand | Bottomless Vial |

The other built-in heroes wait in the dungeon. One is met on level 2 and on every third level after it (5, 8, and so on). They join with a weapon of their own kind, armor, pants and boots made for that level. If the party is full, a hero may stay behind for the new one. Whoever stays keeps their gear, skills and wounds, and may be taken back.

## Exploring
- The party walks as a group in real time. Heroes see 7 cells around them, and walls block the view.
- **HP carries over** from battle to battle. Stairs down heal the whole party.
- Levels get larger, and hold more foes, down to level 7. Below it only the foes get tougher.
- **Chests** are opened by a click. The first level has 2 or more, deeper ones have more, and dead ends come first.
- **Chalk** draws a mini-map of the level as the party goes. One piece lasts for one level.
- A level is **cleared** when all of its floor is seen, every foe beaten and every chest opened. Locked rooms are not needed for it, nor is a secret room that has not been found.

### Locked rooms
Every level has 3 locked rooms. Each holds a chest, a keeper and, except on a boss level, a second set of stairs down. A Skeleton Key opens one door and stays in the lock. There is one key to be found on each level: every beaten foe has a 5% chance to leave it, and the last foes always do. The merchant sells one more.

### Secret rooms
A level has a 15% chance of a secret room, and 15% more for each level in a row where the party found none. It is given away by a crack in the wall, by dust drawn to the wall, or by a button in the floor. Inside there may be up to 3 chests, foes from 2 levels deeper, a keeper, or stairs that lead 2 levels down.

### Traveler's Rest
After every third level the party comes to a place with no foes. The merchant is always there, together with the smith, the teacher or the gambler. There is a 10% chance each for a chest, one more keeper and a secret room.

## Who the party meets
| Who | What they do |
|---|---|
| **Merchant** | Sells 5 random things, a Healing Potion (40 coins) and a Skeleton Key (60 coins). Buys things for half of their price, and sells them back for the same coins. |
| **Smith** | Makes up to 3 improvements on a level. Each adds 1 ATK (2 for a two-handed weapon), or 2 HP if the thing gives no ATK. A thing can be improved 3 times. The price is 50 coins × the number of the improvement × the level of the dungeon. |
| **Teacher** | Once on a level gives one hero 5 HP, 1 ATK or 1 MP, for free. MP cannot go above 4. |
| **Healer** | Heals the whole party for 50 coins. |
| **Gambler** | Plays dice for 10, 50 or 100 coins × the level of the dungeon, up to 3 games on a level. Each side throws two dice and the higher sum wins; equal sums are thrown again. The party may swear off dice, and then the gambler is gone for good. |
| **Whisperer** | Stands on every level and sells secrets: how much of the level is explored, how many foes are left, and how many chests are still closed. The price is 10 coins, 10 more for each level of the dungeon, and 10 more for each secret already bought on the level. |

If the whisperer has sold all three secrets, the level is cleared, and there still is a secret room, they will also tell where it is.

## Battles
Foes stand in packs of 1 to 4. A battle begins when a hero comes within sight and within the aggression radius of a foe: 3 cells at first, up to 5 deeper down. It is fought right there, on the level itself, with its walls and corridors.

- There is no Deploy Phase: everybody fights from where they stand.
- Heroes and foes take turns one by one. A coin toss decides who goes first. Heroes act in the order they have in the party, and the player can change it between battles.
- **Other packs join** if a hero comes too close to them. They go last in the queue.
- **Escape:** if neither side sees the other for 2 turns of every unit, the party gets away. The foes left stay on the level, as hurt as they were.
- There are no Phantom Action Points.
- Shield, corpses and Impatience work as in the arena.
- **Healing Potion:** a hero who carries one can drink it on their turn, once a turn, for free. It restores 25% of full HP. The next one is taken from the bag.
- **A hero who falls is gone for good.** Their things go to the bag. If all fall, the adventure is over.
- While a battle is on, it can be restarted from the menu.
- **Auto battle** has a bot play for the heroes. It can be turned on and off at any time.

## Gear
A hero has 10 slots: main hand, off hand, head, torso, pants, hands, feet, neck, ring and a consumable. A thing may add HP, ATK and a skill, and the deeper it is found, the more it adds.

- **Weapons** decide the basic attack. The Gladius and Stiletto are one-handed, and a hero may hold two. The Crystal Wand is one-handed too, and strikes from afar with magic. The Battle Axe, Longbow and Crossbow take both hands.
- **Shields** always come with a skill, and so does the Poison Bottle, which is held in the off hand.
- **Weapons, helmets, armor, gloves and boots** come with a skill in 35% of cases. For a weapon it is one more besides the basic attack.
- **Pants, necklaces and rings** have no skills.

What the party finds:
- A beaten foe leaves a thing in 10% of cases.
- Every chest has a thing in it.
- Every chest and every beaten pack has 10 to 30 coins, and 10 more for each level down.
- They may also have a Healing Potion (30% if the party has none, and less the more it has) or chalk (15% on the first level, and less deeper down; the chance grows each time there is none).

## Skills
Every skill but the hero's personality comes from gear. A hero can use it only while wearing the thing, but remembers how good they are at it.

Skills have 10 levels and **get better with use**:
- One battle teaches only so much: 2 uses count for most skills, and 1 use for personalities and for Fortify, Battle Cry, Disrupt, Hunter's Mark, Shadow Step, Purge, Purify and Haste.
- The way from level 1 to 10 takes 180 uses for basic attacks, 90 for most skills and 63 for those named above. Frenzy takes 45, and Undying Will 15.
- A skill used all along the way gets to the top around level 8 or 9 of the dungeon.
- All skills of a hero together, except their personality, can have 40 levels at most. Past that, the skill not used for the longest loses a level for each one gained.

Basic attacks deal 1 more damage at levels 3, 6, 8 and 10.

| Skill | Found on | Level 1 | Cooldown, level 1 → 10 | Level 10 |
|---|---|---|---|---|
| **Provoke** | helmet | Forces enemies within 1 cell to target you with their next direct-damage attack on their turn. | 2 → 1 | Forces enemies within 3 cells to target you with their next direct-damage attack on their turn. You gain +6 Shield. |
| **Battle Cry** | helmet | Grants +1 Attack to you and allies within 2 cells for 1 turn. Whoever attacks an enemy keeps the bonus until the battle ends. | 3 → 2 | Grants +3 Attack to you and allies within 4 cells for 2 turns. Whoever attacks an enemy keeps the bonus until the battle ends. |
| **Fortify** | shield | You and allies within 2 cells gain +4 Shield. Shield decays by 1 at the end of turn. | 3 → 2 | You and allies within 3 cells gain +12 Shield. Shield decays by 1 at the end of turn. |
| **Power Push** | shield | Deals 2 damage and pushes the target back 1 tile. If the target cannot be pushed, deals 3 damage instead and stuns. | 2 → 2 | Deals 7 damage and pushes the target back 1 tile. If the target cannot be pushed, deals 9 damage instead and stuns. |
| **Shield Bash** | shield | Stuns an enemy, preventing their next action. | 2 → 2 | Stuns an enemy, preventing their next action. Deals 7 damage. |
| **Venom Blade** | poison bottle | Poisons an enemy for your ATK. At the start of each of its turns the poison deals its strength as damage, ignoring Shield, then weakens by 1. Reapplying keeps the stronger poison. | 2 → 1 | Poisons an enemy for your ATK +5. At the start of each of its turns the poison deals its strength as damage, ignoring Shield, then weakens by 1. Reapplying keeps the stronger poison. |
| **Purify** | armor | Removes all negative status effects from the target ally or self, restores 2 HP, and grants immunity to new debuffs for 1 turn. | 2 → 1 | Removes all negative status effects from the target ally or self, restores 8 HP, and grants immunity to new debuffs for 2 turns. |
| **Purge** | armor | Removes all positive effects from target enemy. | 2 → 1 | Removes all positive effects from target enemy. Deals 6 damage. |
| **Disrupt** | armor | Breaks the target enemy's focus: on its next turn it can only move and use its basic attack. | 3 → 2 | Breaks the target enemy's focus: on its next turn it can only move and use its basic attack. Deals 6 damage. |
| **Heal** | gloves | Restores 5 HP to the target ally or self. | 2 → 1 | Restores 13 HP to the target ally or self. |
| **Hunter's Mark** | gloves | Marks a target. You and allies deal +1 damage to it. Whoever kills it gains +1 Attack until the battle ends. | 3 → 1 | Marks a target. You and allies deal +3 damage to it. Whoever kills it gains +3 Attack until the battle ends. |
| **Haste** | boots | Target ally or yourself gains +1 to its Move Points for the rest of the battle, starting right away. Does not stack. | 2 → 1 | Target ally or yourself gains +3 to its Move Points for the rest of the battle, starting right away. Does not stack. |
| **Shadow Step** | boots | Teleport to the target cell. Gains +1 Attack until the battle ends if landing adjacent to an enemy. | 3 → 2 | Teleport to the target cell. Gains +3 Attack until the battle ends if landing adjacent to an enemy. |
| **Idolihu Spin** | gladius, battle axe | Strikes all adjacent enemies in a single sweeping motion. | 2 → 1 | Strikes all adjacent enemies in a single sweeping motion. Deals +4 damage. |
| **Gang Up** | gladius, stiletto | Strikes an enemy. Deals +2 damage if an ally is on the opposite side of it. | 2 → 1 | Strikes an enemy. Deals +8 damage if an ally is on the opposite side of it. |
| **Eliminate** | stiletto, battle axe | Deals 3 damage. If it kills the enemy, you may act again this turn. | 2 → 1 | Deals 12 damage. If it kills the enemy, you may act again this turn. |
| **Piercing Shot** | longbow, crossbow | Deals 3 damage to each enemy in a straight line up to 3 cells long. | 2 → 1 | Deals 9 damage to each enemy in a straight line up to 5 cells long. |
| **Hamstring Shot** | longbow, crossbow | Deals 2 damage and keeps the target from moving for 1 turn. | 2 → 2 | Deals 9 damage and keeps the target from moving for 1 turn. |
| **Fireball** | crystal wand | Hurls a fireball at a cell: full damage there and half of it to everyone around, friends and yourself too. | 3 → 2 | Hurls a fireball at a cell: full damage there and half of it to everyone around, friends and yourself too. Deals +4 damage. |

### Personalities
Every hero has one personality: a passive skill that is a part of who they are. No thing gives it, and it is never forgotten.

| Personality | Level 1 | Level 10 |
|---|---|---|
| **Undying Will** | When receiving fatal damage, prevent death: set HP to 1 and gain 10 Shield. | When receiving fatal damage, prevent death: set HP to 8 and gain 20 Shield. |
| **Frenzy** | Gains +1 Attack if there are 2 or more enemies within 2 cells. | Gains +3 Attack if there are 2 or more enemies within 4 cells. |
| **Cover Fire** | Once per round, counter-attacks the first enemy that strikes an ally within your range, dealing 3 flat damage. | Once per round, counter-attacks the first enemy that strikes an ally within your range, dealing 8 flat damage. |
| **Opportunity** | Once per turn, attacks an adjacent enemy when an ally hits them within melee range. | Once per turn, attacks an adjacent enemy when an ally hits them within melee range. Deals +3 damage. |
| **Focus Field** | Allies starting their turn within 1 cell of you have their cooldowns reduced by 1 (excluding passive abilities). | Allies starting their turn within 5 cells of you have their cooldowns reduced by 1 (excluding passive abilities). |
| **Bottomless Vial** | The first time each round an ally within 3 cells takes damage, their maximum HP increases by 2 until the battle ends and they restore 1 HP. | The first time each round an ally within 5 cells takes damage, their maximum HP increases by 6 until the battle ends and they restore 5 HP. |
| **Executioner** | Every hit on an enemy at half HP or lower deals +1 damage. | Every hit on an enemy at half HP or lower deals +4 damage. |
| **Bodyguard** | Allies that end their turn within 1 cell of you don't lose Shield. | Allies that end their turn within 4 cells of you don't lose Shield. |
| **Steady Aim** | If you have not moved this turn, your basic attack deals +1 damage. | If you have not moved this turn, your basic attack deals +4 damage. |

The cooldown of Undying Will is 5 turns, and 4 from level 7 on.

### Ego Clash
Heroes with the same skill get in each other's way:

| Heroes with the skill | Cooldown | Learning |
|---|---|---|
| 1 | as usual | as usual |
| 2 | +1 for each | half as fast |
| 3 | +2 for each | none |
| 4 | +3 for each | none |

Only heroes still standing count, by what they wear as a battle begins. Basic attacks and personalities do not clash. Things with a skill the party already has, worn or in the bag, are also found less often.

## Foes
There are four tiers of foes. The deeper the level, the higher the tier that is met most:

| Dungeon level | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
|---|---|---|---|---|
| 1 | 75% | 22% | 3% | – |
| 4 | 18% | 61% | 18% | 2% |
| 7 | 2% | 18% | 61% | 18% |
| 10 | – | 3% | 22% | 75% |

A foe is as tough as the level it is met on. On the first level one foe in a pack has a skill; on the last one all of them do, and many have two. Their skills get one level better every 2 levels of the dungeon. In a pack of three or more, one foe is there to help the others: to heal, shield or strengthen them.

| Tier | Foe | HP/ATK, level 1 | HP/ATK, level 10 | MP | Attack | Skills it may have | Miniboss |
|---|---|---|---|---|---|---|---|
| 1 | Bee | 5/1 | 18/7 | 4 | melee | Venomous Bite, Opportunity | Queen Bee |
| 1 | Masked Spider | 7/1 | 23/8 | 3 | melee | Venomous Bite, Shadow Step | Unmasked Spider |
| 1 | Mite | 8/1 | 30/6 | 3 | melee | Fortify, Provoke | Mighty Mite |
| 1 | Rat | 7/1 | 23/6 | 4 | melee | Gang Up, Frenzy, Opportunity | Rat King |
| 1 | Snake | 7/1 | 25/8 | 2 | melee | Venomous Bite, Disrupt | Boss Constrictor |
| 1 | Cave Spider | 7/1 | 25/7 | 3 | melee | Venomous Bite, Grappling Hook | Mother of Spiders |
| 1 | Wasp | 5/1 | 17/6 | 3 | ranged | Hamstring Shot, Steady Aim, Hunter's Mark | Wasp Baron |
| 2 | Bully | 7/1 | 25/8 | 3 | melee | Power Push, Provoke | Head Bully |
| 2 | Gooey Daemon | 8/1 | 30/6 | 2 | melee | Provoke, Bottomless Vial | Gooey Archdaemon |
| 2 | Haunting | 5/1 | 17/7 | 3 | ranged | Corpse Explosion, Disrupt, Purge | Grand Haunting |
| 2 | Werewolf | 6/1 | 20/8 | 4 | melee | Frenzy, Battle Cry | Alpha Werewolf |
| 3 | Bat | 5/1 | 18/7 | 4 | melee | Shadow Step, Executioner | Bat Count |
| 3 | Sasquatch | 8/1 | 30/8 | 2 | melee | Power Push, Battle Cry | Elder Sasquatch |
| 4 | Two-Headed Dragon | 7/1 | 23/8 | 2 | ranged | Fireball, Cover Fire | Ancient Two-Headed Dragon |
| 4 | Gargoyle | 8/1 | 27/7 | 3 | melee | Fortify, Bodyguard | Cathedral Gargoyle |
| 4 | Hydra | 8/1 | 30/8 | 2 | melee | Idolihu Spin, Undying Will, Frenzy | Crowned Hydra |
| 4 | Ice Golem | 8/1 | 28/7 | 2 | melee | Disrupt, Fortify | Glacier Golem |
| 4 | Imp | 4/1 | 15/7 | 4 | ranged | Heal, Hunter's Mark | Imp Overlord |
| 4 | Rock Golem | 9/1 | 33/6 | 2 | melee | Power Push, Provoke | Mountain Golem |
| 4 | Spectre | 5/1 | 16/8 | 3 | ranged | Corpse Explosion, Purge, Disrupt | Spectre Regent |

### Minibosses
A miniboss is the strongest of its kind and wears a crown. The first level has none, and each level down adds 15% to the chance of one, so the last levels have one or two. It has 150% HP and 120% ATK of its kind, and 20% HP and 5% ATK more for each level down. It has all the skills of its kind, 2 levels better, and always leaves an improved thing.

### Bosses
On level 10 a boss waits in a large hall with their guards, and the way out stays shut until they are beaten. It is one of five, and the last one is rare. A boss never joins somebody else's battle.

| Boss | HP | ATK | MP | Attack | Skills | Guards |
|---|---|---|---|---|---|---|
| Old Cinder | 95 | 10 | 3 | ranged | Fireball, Cover Fire | 2 Two-Headed Dragons |
| Count Twice | 115 | 12 | 4 | melee | Bloodthirst, Shadow Step | 3 Bats |
| Auntie Morsel | 120 | 10 | 3 | melee | Devour, Grappling Hook | 3 Gooey Daemons |
| Nobody Important | 140 | 15 | 3 | ranged | Disrupt, Purge, Hunter's Mark | 4 Imps |
| The Late King | 125 | 12 | 3 | melee | Raise Dead, Battle Cry | 3 Spectres |

Three of these skills belong to bosses only:
- **Bloodthirst:** every hit restores half of the HP it takes.
- **Devour:** at the start of its turn, eats a corpse near by, restores HP and gains ATK.
- **Raise Dead:** at the start of its turn, brings the nearest fallen ally back with half of their HP.

## Events
- **Puxel the cat** (5% on a level). It runs away and has to be driven into a corner. Once caught, it can be petted, fed or eaten. Petted, it may join the party's battles from then on, with a 50% chance each time. Fed, it comes again on other levels, and is more likely to join once petted. Eaten, it heals the whole party, but every hero loses 1 full HP for good.
- **Chok, who loves chalk** (5% when chalk is used, once in an adventure). He runs up, steals the chalk and hides with other foes near by. The party is left with the map as it was at that moment. Beat him to get the chalk back.
- **Chuk, who loves Chok.** If Chok is beaten, his brother comes for revenge on one of the next 3 levels, and hunts the party until they fight.
- **Walter's farm** (5% on a level, from level 2 on, once in an adventure). The farmer and his animals have an argument, and the party is asked to judge it. Depending on the verdict, the farmer pays coins and gives a thing, somebody starts a fight, or somebody joins the party. A friend from the farm fights in every battle as they like, and is back after it even if beaten.

## Endless
After the boss of level 10 the party may leave, which wins the adventure, or go on below. There is no last level there: levels are as large as before, but foes keep getting tougher. Every 10th level has a boss, never the same one twice in a row.

## Score
| For | Points |
|---|---|
| a level passed | 500 |
| a level cleared | 300 |
| a hero who made it to the way out | 500 |
| a secret room found | 250 |
| a locked door opened | 100 |
| a chest opened | 50 |
| a foe beaten | 10 |
| every 10 coins found | 1 |

Spending coins costs no points. Damage and healing score nothing.

## Saving
The adventure is saved by itself as it goes, on the player's device. There is one save. Closed in the middle of a battle, the game goes on from the start of that battle. When the adventure is over, the save is gone.

## Keys
| Key | What it does |
|---|---|
| I or Tab | opens the heroes' gear; Tab there goes to the next hero |
| S | uses chalk |
| M | shows or hides the mini-map |
| Q | turns auto battle on or off |
| Esc | menu |
