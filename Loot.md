# Loot
Lost Eclipse places a huge emphasis on loot, it might even be one of the core features the mod provides. With that, Lost Eclipse takes advantage of the new Loot Table system within Minecraft to generate extremely complex loot throughout the world. This even includes our very own functions and conditions, so we can apply randomized rarities, abilities, levels, and experience to weapons. On top of that, you'll be able to find loot almost anywhere: from mob drops, to structure chests, even spawning loot throughout vanilla structures and drops as well.

Here, you'll be able to find the exact workings of our loot system, being able to check what loot can spawn where, even down to the percentages and amount of rolls each table gets.

-----

## Entities
Monster loot tables are split up into several categories. Monsters are assigned two values: a static rarity and a randomly assigned level. According to these two factors, a loot table is chosen for that monster. For instance, a semi-rare superior monster will be given loot according to the `semirare_superior` loot table.

Here is the basic structure call for loot tables, using a common normal monster:
```
common_normal
  common_loot: 0.5
    common_items:
    common_weapons:
    common_vanilla:
  semirare_loot: 0.05
    ...
  rare_loot: 0.005
    ...
  semiboss: 0.0005
    ...
```

Essentially, once a monster dies, the `common_normal` table is called. This table then calls `common_loot` with a 50% chance at passing through it. This the same for all steps, except the percentages change based on rarity (e.g. `semirare_loot` has a 5% chance, `rare_loot` has 0.5%, `semiboss_loot` has 0.005%). If the percentage passes, `common_items`, `common_weapons`, and `common_vanilla` are all called. These tables don't have a percentage chance at passing and will always pass - though there is a min/max roll amount per table. For example, all item tables have a 0 min 2 max roll, meaning that the table could be rolled 2 times, 1 time, or not at all.

> Note: the min/max roll numbers might be changed in the future. This is because if you somehow manage to pass the `semiboss_normal` table at 0.05% from `common_normal`, there is still a chance the roll number will be 0.

## Percentages
Here are the percentage chances for every loot table possible:

**Common**

Level | Common | Semi-Rare | Rare | Semi-Boss
--- | --- | --- | --- | ---
Normal | 50% | 5% | 0.5% | 0.05%
Hardened | 60% | 7% | 0.75% | 0.1%
Superior | 70% | 10% | 1.25% | 0.5%
Elite | 80% | 15% | 3% | 0.8%
Legendary | 90% | 22.5% | 5.5% | 1%

**Semi-Rare**

Level | Common | Semi-Rare | Rare | Semi-Boss
--- | --- | --- | --- | ---
Normal | 75% | 10% | 2% | 0.5%
Hardened | 85% | 15% | 5% | 1%
Superior | 95% | 22.5% | 10% | 4%
Elite | 100% | 30% | 17.5% | 9%
Legendary | 100% | 40% | 25% | 15%

**Rare**

Level | Common | Semi-Rare | Rare | Semi-Boss
--- | --- | --- | --- | ---
Normal | 90% | 20% | 7.5% | 2.5%
Hardened | 100% | 25% | 12.5% | 5%
Superior | 100% | 35% | 20% | 10%
Elite | 100% | 50% | 30% | 17.5%
Legendary | 100% | 80% | 50% | 27.5%

**Semi-Boss**

Level | Common | Semi-Rare | Rare | Semi-Boss
--- | --- | --- | --- | ---
Normal | 100% | 40% | 15% | 5%
Hardened | 100% | 50% | 25% | 10%
Superior | 100% | 65% | 40% | 20%
Elite | 100% | 85% | 60% | 35%
Legendary | 100% | 100% | 85% | 60%

## Items
Here you will be able to find every specific item added to each loot table. Sorted by rarity. Tables are split up into 3 categories, items (Lost Eclipse items), weapons (Lost Eclipse and Vanilla weapons), and vanilla (Vanilla Items).

Key:
* _item name: weight, min/max_

### Common
**Items**
* Malachite Ingot: 3, 1
* Soul Gem Fragment: 3, 1/2
* Frost Rod: 5, 1
* Frost Dust: 7, 1
* Fireball Scroll: 1, 1
* Frostbite Scroll: 1, 1

**Weapons**
* Iron Dagger: 5, 1
* Iron Sword: 4, 1
* Iron Mace: 3, 1
* Malachite Dagger: 4, 1
* Malachite Sword: 3, 1
* Malachite Mace: 2, 1
* Crystallized Sword: 2, 1
* Iron Staff: 3, 1

**Vanilla**
* Apple: 8, 0/3
* Wheat: 6, 0/3
* Coal: 4, 1
* Iron Ingot: 2, 1
* Gold Ingot: 1, 1

### Semi-Rare
**Items**
To be finished...