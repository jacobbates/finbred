# Finbred

> Finbred is a roguelike deck-builder. Push your luck splicing cursed mutants to survive corporate lab audits.

---

<img src="finbred_capsule.png" alt="Finbred" width="600">

<br>

## Overview

The lab's mandate is simple: splice monstrosities, extract daily yields, balance your tank's ecosystem, and collect elusive Omega fish, all before time runs out.

<br>

---

**FINBRED SITE:** [https://finbred.io](https://finbred.io) <br> **START A RUN:** [https://finbred.fish](https://finbred.fish)

---

<br>

<img src="finbred_gameplay.gif" alt="Finbred Gameplay" width="600">

<br>

---

<br>

## Table of Contents

1. [Overview](#overview)
2. [The Day Cycle](#the-day-cycle)
3. [The Incubator](#the-incubator)
4. [Win & Loss Conditions](#win--loss-conditions)
5. [Game Mechanics](#game-mechanics)
6. [Game Modes & Seeded Runs](#game-modes--seeded-runs)
7. [Fish Roster](#fish-roster)
8. [Traits and Abilities](#traits-and-abilities)
9. [Profile & Data Backups](#profile--data-backups)

---

<br>

## The Day Cycle

Every Run is a 30-Day audit. Each day consists of 3 phases:

### 1 - THE TANK

You'll start with an empty tank and a shuffled Bucket of starter specimens. Press **Go Fish!** to draw fish one by one to the tank.

Many fish possess **Traits** that can affect the tank in various ways. You'll need to learn them and be strategic about every choice you make to control the chaos.

### 2 - THE BIOSCAN SCORE

Press **End Day** to trigger a Bioscan and lock in your current tank's yields. Each specimen in the tank generates 🥚 Eggs and 🧪 Science based on their stats and abilities.

- **Tank Crashes:** If Ammonia spikes too high during the day, your tank collapses and you'll earn zero income for that day (See [Ammonia](#ammonia--tank-crashes)).

- **Clean Tank:** +1 🧪 Science is awarded if Ammonia is at zero when the day ends.

### 3 - THE HATCHERY

After scoring, all fish _(even eaten or ejected ones)_ are swept back into your Bucket for tomorrow. Before proceeding you'll be taken to the Hatchery where you can:

- **Buy Market Fish** - spend 🥚 Eggs to draft new fish into your Bucket.
- **Expand Your Tank** - spend 🧪 Science to increase your tank Capacity slots.
- **Splice Freaks** - use 🥚 Eggs in the Incubator to breed new fish with spliced stats and traits.
- **Cull Dead Weight** - use 🧪 Science to flush unwanted deck bloat.
- **Pat The Fish** - a useless button that Corporate mandated be added.

When you're done in the Hatchery, the next day begins, the cycle repeats.

---

<br>

<img src="finbred_incubate.gif" alt="Finbred Incubation" width="600">

<br>

---

## The Incubator

Located in the Hatchery, the Incubator lets you play god with company assets. Select two parent specimens from your Bucket, fund the experiment with 🥚 Eggs, and splice them to produce a **Finbred** - a new mutant offspring added back to your Bucket.

**Finbred Inheritance:**

- **Traits** - Mutants inherit one, or up to two, abilities from their parental lineage.
- **Yields** - Egg and Science income is an unpredictable roll based on both parents' base stats.
- **Variants** - Unique bonus rarities have a chance to be passed down to offspring.

**The Risks:**

- **Ammonia Toxicity:** Ammonia risk can be passed down the bloodline. Splice two Dirty polluters and you're engineering a guaranteed tank crash.
- **Deck Bloat:** Every Finbred you embrace is a new card in your Bucket. A useless mutant can be a liability to your strategy. Corporate allows embracing one Finbred per day. If you reject a disappointing Finbred when revealed, you can pay to incubate again in the same Hatchery phase.
- **Splicing Pricing:** Incubation attempts cost the average of both Parents' base market values (or a minimum of 5 Eggs). The first Incubation attempt of every run is free.

> **Unscientific Advice:** If Finbreds keep crashing your tank, reconsider the parents you're splicing. You can preview your offspring's inheritance odds directly in the Incubator after selection.

---

<br>

## Win & Loss Conditions

### How to Win

**Secure Ω Omega Fish in the tank simultaneously for Bioscanning at the end of any day.**

**Ω Omega Fish** are the pinnacle of company research; the most expensive assets on the market required for audit compliance. You fulfill your mandate and win your run the moment you end the day with the required number of specimens in the tank together.

**Compliance Targets** Your targeted number of Omega fish to win a run is derived from your selected difficulty. At the start of each run, you'll select a Threat Level and determine the challenge.

- **Tank Janitor:** **x1** Omega Fish Target. _Find your feet as you get inducted._
- **Bucket Biologist:** **x2** Omega Fish Target. _Working your way up the company ladder._
- **Genome Analyst:** **x3** Omega Fish Target. _The balanced difficulty to test real skill._
- **Finebriated:** **x4** Omega Fish Target. _Recommended only for those drinking the tank water._

> **Unscientific Advice:** The targeted number of Omega fish for your run can be met with _any combination_ of specimens. E.g. three distinctly different fish, or three of the same kind, should you choose.

> **FW: FW: RE: Unsolicited Tidbit:** Omega fish are expensive. To afford them, you'll have to consider your growing 🥚 Eggs reserve and hold back on overspending each day to accumulate some wealth.

> _Costs, movement, and traits for all fish are listed in full in the [Fish Roster](#fish-roster) below._

### Game Over

**Reach Day 30 without securing your Omega quota.**

If Day 30 concludes without the required Omega fish in your tank, your audit fails and the run terminates there. Post-failure, consult your Activity Log and Summary charts to identify where your economy stalled or which toxic crash doomed your run.

---

<br>

## Game Mechanics

### Currencies & The Tank

Daily yields are extracted during Bioscanning at the end of each day adding to your total reserves. Earnings carry over between days, but your stashed reserves have a strict **50 unit cap**.

| Feature | Details |
| :------------- | :------------------------------------------------------------------------------------------------ |
| 🥚 **Eggs** | Extracted from daily yields. Spent in the Hatchery to draft Market fish or incubate Finbreds. |
| 🧪 **Science** | Extracted from daily yields. Spent in the Hatchery to expand tank Capacity or flush the unwanted. |
| **Capacity** | Tanks start at 5 slots and max out at 40. Expansion costs scale upward with every purchase. |
| **Corpses** | Predator-consumed specimens leave behind floating Corpses. Bones consume zero tank Capacity. |

### Ammonia & Tank Crashes

Certain specimens excrete Ammonia into the water, tracked by a rising ☣️ indicator in the UI.

- **Toxicity Limit:** If the tank accumulates 3 ☣️ Ammonia, it immediately crashes.
- **The Consequence:** An ALGAE BLOOM or OVERLOAD alert triggers. The current day immediately ends and you earn zero income for that day.
- **Daily Reset:** All specimens survive the crash and are dumped back to your Bucket. Ammonia resets to zero at the start of the next day, ready to start fishing again.

---

<br>

## Game Modes & Seeded Runs

### Game Modes

Select your starting Bucket and Hatchery pool:

| Game Mode | Type | Description |
| :-------------- | :---------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| **Daily-Dive** | Seeded | Today's globally broadcasted Finbred run. Put your janitorial tank skills to the test... daily! |
| **Rogue-Sea** | Roguelike | Complete Roguelike chaos. The Hatchery Market shuffles each day. Adapt or perish. |
| **Draft-Pool** | Draft | A randomized pool of 10 fish. Executive orders have locked down the Market. No rerolls. |
| **Sand-Lab** | Sandbox | Discovered biological specimens are available in the Hatchery for experimentation. Stat-tracking disabled. Green is not a creative color. |
| **Seeded-Swim** | Seeded | Enter a custom seed number to initiate a specific run or retry a past experiment. |
| **Exotic-Reef** | Challenges | Challenge scenarios with curated tide pools. Will you manage the tank or will it manage you? |
| **FVD-Video** | Replays | Audit compliance is serious business. Run replays can be analysed via in-game FVD Video playback technology. |

#### Exotic-Reef Challenges

| Challenge | Description |
| :------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Swimming-Lessons** | A sheltered reef for new Tank Janitors. Collect 1 Omega fish in the tank before Day 15. Pool: Goldfin, Krub, Shrump, Gagfish, Extrovurtle, Gulpleco, Neotet, Bettamax, Bufferfish + Sundisc. |
| **Moby-Deck** | Seeking a colossal legend could threaten Capacity. Can you balance the books before imminent failure? Call me Fishmael. Pool: Gruppy, Goldfin, Gagfish, Neotet, Bettamax, Extrovurtle, Krub, Labster, Shrump + Spam Whale. |
| **Fish-Bones** | A lethal ecosystem focused on asset liquidation and localized necromancy. Dead fish can be resources. That's just recycling, really. Starting Bucket: 3 Gruppy, 1 Moorless Idler, 1 Dullphin, 4 Krub, 1 Flatflesh. Pool: Krub, Snool, Piranaah, Menta Ray, Ghostfin, Krubfrog, Wormbie, Flatflesh, Octoplus, Great Byte. |
| **Neon-Nights** | A volatile tank poisoned by no-good-punk Bettamax fish, eating seeds as a pastime activity. Deploy Bufferfish to survive the toxicity of our city. Pool: Goldfin, Neotet, Bettamax, Bufferfish, Shrump, Starefish, Anglerphish, Flatflesh + Krakpot, Sundisc. |
| **Funny-Fish** | A legally distinct collection of lab assets. Pat them. Stare at them longingly. Pool: Goldfin, Krub, Gagfish, Blu-Tang, Moorless Idler, Extrovurtle, Starefish, Bufferfish, Shrump, Skimhorse, Menta Ray, Great Byte. |
| **Slamon-Run** | The Slamon are migrating, and bringing uninvited guests against company policy. Starting Bucket: 10 Slamon. Pool: Slamon, Snool, Bufferfish, Gulpleco, Labster, Shrump, Piranaah, Great Byte. |
| **Three-Will** | When overweight Orculls attempt to jump suspiciously low marine walls... Starting Bucket: 4 Thumphead, 4 Goldfin, 2 Labster. Pool: Goldfin, Thumphead, Labster, Gulpleco, Skimhorse, Ghostfin, Zeal, Dullphin, Blu-Tang, Orcull. |

### Seeded Runs

Enter a **6-digit seed (100000-999999)** to replay a specific run.

- **Even seeds** play as a **Draft-Pool**.
- **Odd seeds** play as **Rogue-Sea**.

To share a run, switch to the **Share** tab in your inventory during a game to copy your seed or shareable run URL. You can also rewatch runs using the lab's proprietary **FVD Video Replay Reel** system. Sharable replay URLs are available from the **Share** tab of a run, your end-of-run Run Report, or when viewing your run history.

---

<br>

## Fish Roster

All fish, their cost, base daily yields, Ammonia contribution, Market stock, and special abilities are listed below.

> _Daily values marked **+?** are dynamic - the amount varies depending on conditions in the tank at the time of scoring (e.g. Ammonia level, number of other fish, presence of Corpses). See the Ability column for details._

**Legend:** 💰 Cost (Eggs) | 🥚 Daily Eggs | 🧪 Daily Science | ☣️ Ammonia | 🏪 Market Stock | ⚡ Action Trait

### Common Fish

| | Fish | 💰 | 🥚 | 🧪 | ☣️ | 🏪 | Description | Ability |
| ------------------------------------------------ | ------------------ | ---- | --- | --- | --- | --- | ----------------------------------------------------- | -------------------------------------------------------------------------- |
| <img src="sprites/f_guppy.svg" width="32"> | **Gruppy** | Free | +1 | - | +1 | 1 | Costs nothing. You get what you pay for. | - |
| <img src="sprites/f_goldfish.svg" width="32"> | **Goldfin** | 2 | +1 | - | - | 3 | A disposable and plentiful asset. | - |
| <img src="sprites/f_crab.svg" width="32"> | **Krub** | 3 | - | +1 | - | 3 | A chill crab that loves Science. | - |
| <img src="sprites/f_neon.svg" width="32"> | **Neotet** | 3 | −1 | +2 | - | 3 | Less Eggs, more Science. Simple. | - |
| <img src="sprites/f_snail.svg" width="32"> | **Snool** | 5 | +1 | - | - | 3 | Neat and tidy. Scrubs 1 Ammonia on arrival. | [Scrubber](#traits-and-abilities) |
| <img src="sprites/f_clam.svg" width="32"> | **Clamdestine** | 5 | +? | - | - | 3 | Eggs for empty Capacity. A lonely life. | [Benthic](#traits-and-abilities) |
| <img src="sprites/f_clownfish.svg" width="32"> | **Gagfish** | 5 | +? | - | - | 3 | Bonus Eggs if you pack the tank. Not funny. | [Gregarious](#traits-and-abilities) |
| <img src="sprites/f_salmon.svg" width="32"> | **Slamon** | 5 | +2 | - | - | 3 | Pulls Transient fish in from the ocean. | [Migrator](#traits-and-abilities) |
| <img src="sprites/f_seaurchin.svg" width="32"> | **Sporchin** | 5 | +3 | +2 | +1 | 3 | Poisons a fish on arrival. Good stats, bad vibes? | [Poisonous](#traits-and-abilities) |
| <img src="sprites/f_shrimp.svg" width="32"> | **Shrump** | 4 | - | +? | - | 3 | Thrives in Dirty tanks. Ammonia = profit? | [Scavenger](#traits-and-abilities) |
| <img src="sprites/f_turtle.svg" width="32"> | **Extrovurtle** | 5 | +? | - | - | 3 | Eggs for every Mediocre Goldfin in the tank. | [Socialite](#traits-and-abilities) |
| <img src="sprites/f_nutria.svg" width="32"> | **Neutorino** | 5 | +1 | +2 | +1 | 3 | Cheeky rascal. Burrows back to Bucket on demand. | [Burrower](#traits-and-abilities) ⚡ |
| <img src="sprites/f_ammonite.svg" width="32"> | **Gammanite** | 6 | +2 | -1 | - | 3 | An omniscient gaze. Peek before you fish. | [Foresighted](#traits-and-abilities) ⚡, [Inedible](#traits-and-abilities) |
| <img src="sprites/f_angler.svg" width="32"> | **Anglerphish** | 6 | +2 | - | - | 3 | Lures a Clean fish from your Bucket. | [Lurer](#traits-and-abilities) ⚡ |
| <img src="sprites/f_betta.svg" width="32"> | **Bettamax** | 5 | -1 | +4 | +1 | 3 | Luxe Science lover and hot mess. Betta be careful. | - |
| <img src="sprites/f_seahorse.svg" width="32"> | **Skimhorse** | 6 | +? | +? | - | 3 | Bets on a mate. What could go wrong? | [Jockey](#traits-and-abilities) |
| <img src="sprites/f_starfish.svg" width="32"> | **Starefish** | 6 | +? | - | - | 3 | Stares, unblinking. Just waiting for a mate. | [Rockpooler](#traits-and-abilities) |
| <img src="sprites/f_worm.svg" width="32"> | **Wormbie** | 6 | +? | +? | - | 3 | Devours the dead for an instant payout. | [Bone Eater](#traits-and-abilities) |
| <img src="sprites/f_frog.svg" width="32"> | **Krubfrog** | 6 | - | - | - | 3 | Takes up no space. May eat a Crustacean when fished. | [Crustatiable](#traits-and-abilities), [Amphibian](#traits-and-abilities) |
| <img src="sprites/f_puffer.svg" width="32"> | **Bufferfish** | 6 | +1 | - | - | 3 | Pokes unwanted fish from the tank for the day. | [Poker](#traits-and-abilities) ⚡ |
| <img src="sprites/f_bumphead.svg" width="32"> | **Thumphead** | 5 | +2 | - | +1 | 3 | A headcase meteorology can't comprehend. | [Headboomer](#traits-and-abilities) ⚡ |
| <img src="sprites/f_mbuna.svg" width="32"> | **Mbrawla** | 6 | +3 | -1 | +1 | 3 | Territorial nemesis-seeker. Holds grudges (and Eggs). | [Rivalrous](#traits-and-abilities) |
| <img src="sprites/f_eel.svg" width="32"> | **Electric Pheel** | 6 | +1 | - | - | 3 | Converts Eggs to Science, electronically? | [Battery](#traits-and-abilities) ⚡ |
| <img src="sprites/f_flatfish.svg" width="32"> | **Flatflesh** | 8 | - | +5 | +1 | 3 | Devours a random fish on entry. Bottom's up. | [Predator](#traits-and-abilities) |
| <img src="sprites/f_ghostfish.svg" width="32"> | **Ghostfin** | 8 | +? | - | - | 3 | Scores on the departed. More Corpses, more Eggs. | [Haunter](#traits-and-abilities) |
| <img src="sprites/f_jellyfish.svg" width="32"> | **Jellyfrisk** | 8 | +1 | -1 | - | 3 | Stings a fish to yield its score instantly. | [Stinger](#traits-and-abilities) ⚡ |
| <img src="sprites/f_pleco.svg" width="32"> | **Gulpleco** | 6 | +1 | - | - | 3 | Guzzles all Ammonia when fished. A clean soul. | [Suctionist](#traits-and-abilities) |
| <img src="sprites/f_seal.svg" width="32"> | **Zeal** | 8 | +1 | - | - | 3 | Researches your Bucket. Fishes what you need. | [Researcher](#traits-and-abilities) ⚡ |
| <img src="sprites/f_bluetang.svg" width="32"> | **Blu-Tang** | 9 | +1 | - | - | 3 | Makes a fish forget it's used an Action ability. | [Amnestic](#traits-and-abilities) ⚡ |
| <img src="sprites/f_lobster.svg" width="32"> | **Labster** | 10 | - | +3 | - | 3 | Top-shelf Science hoarder. Red-faced. | - |
| <img src="sprites/f_moorishidol.svg" width="32"> | **Moorless Idler** | 9 | +1 | - | - | 3 | Evacuates the tank. Your emergency panic button. | [Escapist](#traits-and-abilities) ⚡ |
| <img src="sprites/f_crocodile.svg" width="32"> | **Cuckoodile** | 10 | +2 | - | +1 | 3 | Targets prey but thrashing causes collateral damage. | [Deathroller](#traits-and-abilities) ⚡ |
| <img src="sprites/f_octopus.svg" width="32"> | **Octoplus** | 10 | -1 | -1 | - | 3 | With great power comes a pretty big head. | [Telekinetic](#traits-and-abilities) ⚡ |
| <img src="sprites/f_piranha.svg" width="32"> | **Piranaah** | 10 | - | +2 | +1 | 3 | Permanently shreds Clean fish. Thins fins. | [Shredder](#traits-and-abilities) ⚡ |
| <img src="sprites/f_arowana.svg" width="32"> | **Errorwana** | 10 | - | +? | - | 3 | A golden oldie. More Gruppies, more Science. | [Matriarch](#traits-and-abilities) |
| <img src="sprites/s_tv.svg" width="32"> | **Cathode Ray** | 10 | +2 | +2 | - | 1 | Unknown sentience. Possibly also a fish? | - |
| <img src="sprites/f_narwhal.svg" width="32"> | **Nullwhal** | 12 | - | - | - | 3 | Impales fish... but worth a lot dead. | [Impaler](#traits-and-abilities), [Ivoried](#traits-and-abilities) |
| <img src="sprites/f_mantaray.svg" width="32"> | **Menta Ray** | 12 | - | +? | - | 3 | Cleans the tank, scientifically. | [Filtrator](#traits-and-abilities) |
| <img src="sprites/f_dolphin.svg" width="32"> | **Dullphin** | 12 | -1 | -1 | - | 3 | Resurrects the dead with a mirthless smile. | [Necromancer](#traits-and-abilities) ⚡ |
| <img src="sprites/f_beluga.svg" width="32"> | **Awooga** | 12 | -1 | - | +1 | 3 | Affectionate. Adopts Transient fish into your Bucket. | [Adopter](#traits-and-abilities) ⚡ |

### Ω Omega Fish _(Win Condition)_

Omega fish are the rarest and most expensive entries. Secure your Threat Level's **Omega fish target (x1–x4) in the tank simultaneously** to win.

| | Fish | 💰 | 🥚 | 🧪 | ☣️ | 🏪 | Description | Ability |
| ----------------------------------------------- | -------------- | --- | --- | --- | --- | --- | --------------------------------------------- | ----------------------------------------------------------------------- |
| <img src="sprites/f_sunfish.svg" width="32"> | **Sundisc** | 34 | - | - | +? | ∞ | May not choose kindness. Fickle like that. | [Fickle](#traits-and-abilities) |
| <img src="sprites/f_kraken.svg" width="32"> | **Krakpot** | 36 | - | -3 | - | ∞ | Soulless Science sucker. A swimming Casino. | [Gambler](#traits-and-abilities) ⚡ |
| <img src="sprites/f_penguin.svg" width="32"> | **Pingwing** | 34 | - | - | - | ∞ | Drags in fish behind it against their will. | [Powerslider](#traits-and-abilities) |
| <img src="sprites/f_axolotl.svg" width="32"> | **Haxolotl** | 40 | - | - | - | ∞ | Takes up no space. Outsmarts death itself. | [Autotomist](#traits-and-abilities), [Amphibian](#traits-and-abilities) |
| <img src="sprites/f_greatwhite.svg" width="32"> | **Great Byte** | 36 | -2 | - | +1 | ∞ | Devours all prey. Inedible. Inevitable. | [Predator](#traits-and-abilities), [Inedible](#traits-and-abilities) |
| <img src="sprites/f_spermwhale.svg" width="32"> | **Spam Whale** | 38 | - | - | - | ∞ | Too large for one slot. Insists size matters. | [Oversized](#traits-and-abilities) |
| <img src="sprites/f_orca.svg" width="32"> | **Orcull** | 39 | +? | - | +1 | ∞ | Shreds the weak and thrives amongst Corpses. | [Shredder](#traits-and-abilities) ⚡, [Haunter](#traits-and-abilities) |
| <img src="sprites/f_seadragon.svg" width="32"> | **Seadragoon** | 40 | +3 | - | +2 | ∞ | Scries any Transient fish. Oceans fear it. | [Oceanographer](#traits-and-abilities) ⚡ |

---

<br>

## Traits and Abilities

| Name | Description |
| :------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Adopter** ⚡ | Target a Transient fish and adopt it from the tank to your Bucket for tomorrow. That fish is no longer Transient. |
| **Amnestic** ⚡ | Target a fish to restore its used Action ability. No effect if ability is still available or not an Action trait. |
| **Amphibian** | Takes up no tank Capacity. A freebie. |
| **Autotomist** | Survives being eaten. Sheds a Corpse but regenerates. |
| **Barometer** | Bonus +5 Eggs at end-of-day if Weather is currently active. |
| **Battery** ⚡ | Converts 5 Eggs into 5 Science on demand. |
| **Benthic** | +1 Egg per unused tank Capacity at end-of-day Bioscan if the tank is Clean. |
| **Bone Eater** | Devours a Corpse when fished, instantly earning +3 Eggs and +2 Science. |
| **Burrower** ⚡ | Burrows out of the tank, returning into your Bucket to be redrawn. Bucket is reshuffled after use. |
| **Crustatiable** | 50% chance to devour a Crustacean (Krub, Shrump, Labster) when fished into the tank. |
| **Curer** ⚡ | Cures all Poisoned fish in the tank, instantly earning +2 Science per fish cured. |
| **Deathroller** ⚡ | Target a fish to deathroll it into a Corpse. Thrashing knocks another random fish from the tank as collateral damage. Both return to your Bucket tomorrow. Requires 3+ fish in the tank. |
| **Escapist** ⚡ | Returns all fish to your Bucket and reshuffles, resetting the tank. Exhausted abilities stay used. Corpses remain. |
| **Explodable** ⚡ | Detonates all fish currently in the tank, including itself. Dirty fish leave Corpses behind. |
| **Fickle** | Might produce Ammonia when fished. Might not. Fickle like that. |
| **Filtrator** | Clears all Ammonia when fished, earning +3 Science per Ammonia cleared. |
| **Foresighted** ⚡ | Peek at the next fish in your Bucket. Draw it or reshuffle. |
| **Gambler** ⚡ | Literally bet all of your stashed Science on red or black. Double or nothing. |
| **Gregarious** | Bonus +4 Eggs at end-of-day if the tank is full. -1 Egg if the tank isn't full. |
| **Haunter** | +2 Eggs per Corpse in the tank at end-of-day. Death is profitable. |
| **Headboomer** ⚡ | Aggressively ram a targeted Thumphead to cause a sonic boom, triggering a random Weather change. |
| **Impaler** | Skewers a random tank occupant when fished. They return to your Bucket next day. |
| **Inedible** | Cannot be eaten by other fish. |
| **Ivoried** | Instantly yields +10 Science when killed. |
| **Jockey** | Bets on a random tank occupant when fished. Copies their end-of-day score. |
| **Lurer** ⚡ | Lures a random Clean fish from your Bucket into the tank. |
| **Matriarch** | +2 Science per Mediocre Gruppy in the tank at end-of-day. |
| **Migrator** | Summons a random Transient fish whenever it enters the tank. Transient fish are temporary and do not return to your Bucket. |
| **Necromancer** ⚡ | Resurrects all Corpses as random Transient fish. No Corpses? The caster implodes. Transient fish do not return to your Bucket. |
| **Oceanographer** ⚡ | Choose any Common fish to instantly summon as Transient (excludes undiscovered). Transient fish do not return to your Bucket. |
| **Oversized** | Takes up 2 tank slots. Worth the space? |
| **Poisonous** | Poisons a random tank occupant when fished. The victim expires after a few more draws. |
| **Poker** ⚡ | Target a fish to poke it out of the tank. It returns to your Bucket. |
| **Powerslider** | Slams another fish from the tank and pulls up to 2 fish from your Bucket when fished. Slams target Dirty fish first. |
| **Predator** | Devours a random tank occupant when fished. Victims return to your Bucket next day. |
| **Researcher** ⚡ | Search your Bucket and choose a Common fish to draw. |
| **Rivalrous** | Will attack a rival Mbrawla, or any fish with the Rivalrous trait, as it enters the tank. |
| **Rockpooler** | +1 Egg for each Finbred mutant in the tank that has the Rockpooler trait. Applied at end-of-day scoring. |
| **Scavenger** | Earns +2 Science per Ammonia at end-of-day. Loves a Dirty tank. |
| **Scrubber** | Scrubs 1 Ammonia when fished into the tank. -1 Science at end-of-day Bioscan if tank Ammonia is negative. |
| **Shredder** ⚡ | Target a Clean fish to permanently destroy it and remove it from your Bucket. Leaves a Corpse behind. |
| **Socialite** | +1 Egg per Mediocre Goldfin in the tank at end-of-day. |
| **Stinger** ⚡ | Target a fish to instantly yield its score and poison it. The target can still score at end-of-day if it survives. |
| **Suctionist** | Clears all Ammonia when fished into the tank. |
| **Telekinetic** ⚡ | Target a fish to re-trigger its entry effect. Used on self or Omega fish... minds are blown. |

---

<br>

## Profile & Data Backups

Your player stats, biological discoveries, and challenge history are automatically recorded to your browser's local storage.

**Volatility Warning:** Local browser storage is susceptible to routine cache deletions. If your browser data is cleared, your player profile and progress can be permanently erased, terminating any record of employment.

**Exporting Your Data:** To prevent data loss, manual save backups can be exported from your profile. Select **Export Save Data** to generate and download a _.finbred_ save file. Keep this file safe as a restore point.

**Restoring a Profile:** To recover a lost profile or transfer your game to a new device or browser, select **Import Save Data** and upload your _.finbred_ backup file.

- **Import Preview:** Before committing, a preview of the incoming profile's metrics are displayed for you to verify after upload.

- **Override Warning:** Be certain before accepting an imported save. Confirming a restoration will permanently overwrite and replace the currently active profile with the imported data.

<br>

---

<br>

## Credits & Attributions

### Music

- **"C-Funk"**, **"Disco con Tutti"**, **"Disco Medusae"**, **"Disco Sting"**, **"Electro Cabello"**, **"Enter the Party"**, **"Ether Disco"**, **"Funky Chunk"**, **"Stringed Disco"**, **"Your Call"** by [Kevin MacLeod](https://incompetech.com/) ([CC BY 4.0 License](https://creativecommons.org/licenses/by/4.0/))

### Fonts

- **Space Grotesk** designed by [Florian Karsten](https://floriankarsten.com/) ([SIL Open Font License 1.1](https://openfontlicense.org/))
- **Space Mono** designed by [Colophon Foundry](https://www.colophon-foundry.org/) ([SIL Open Font License 1.1](https://openfontlicense.org/))
- **Special Elite** designed by [Astigmatic](https://fonts.google.com/specimen/Special+Elite) ([Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0))

### Icons

Icons in Finbred are sourced from [Iconify](https://iconify.design/) collections. They include assets from the following collections and creators:

- **Codicons** by Microsoft Corporation ([CC BY 4.0 License](https://creativecommons.org/licenses/by/4.0/))
- **Emoji One (Monotone)** by Emoji One ([CC BY 4.0 License](https://creativecommons.org/licenses/by/4.0/))
- **Fluent UI System Icons** by Microsoft Corporation ([MIT License](https://opensource.org/license/mit))
- **Font Awesome 6 Solid** by Fonticons, Inc. ([CC BY 4.0 License](https://creativecommons.org/licenses/by/4.0/))
- **Game-Icons** by Game-icons.net contributors ([CC BY 3.0 License](https://creativecommons.org/licenses/by/3.0/))
- **Huge Icons** by Hugeicons ([MIT License](https://opensource.org/license/mit))
- **Lucide** by Lucide Contributors ([ISC License](https://opensource.org/license/isc-license-txt))
- **Material Design Icons** by Pictogrammers ([Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0))
- **Material Line Icons** by Vjacheslav Trushkin ([MIT License](https://opensource.org/license/mit))
- **Material Symbols** by Google ([Apache 2.0 License](https://www.apache.org/licenses/LICENSE-2.0))
- **Streamline Freehand** by Streamline ([CC BY 4.0 License](https://creativecommons.org/licenses/by/4.0/))
- **Tabler Icons** by Paweł Kuna ([MIT License](https://opensource.org/license/mit))

---

<br>
