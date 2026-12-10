# Game rules and how to play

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
