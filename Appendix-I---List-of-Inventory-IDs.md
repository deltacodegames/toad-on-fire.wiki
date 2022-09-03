# Appendix I

## List of Inventory IDs

| ID | Code             | Description                                             | Notes                 |
|----|------------------|---------------------------------------------------------|-----------------------|
| 1  | **`armor`**        | Armor QTY/HP                                            | _Integer_           |
| 2  | **`backpack`**     | Has backpack for extended grenade max qty               | _`1`=yes \| `0`=no_ |
| 3  | **`carry_sprite`** | Sprite ID of item player has in-hand (key, bomb, etc)   | _Should change this to `in_hand` for clarity_                    |
| 4  |  *`coffee`*        | Has bag of coffee from Louie's Pub                      | _`Not implemented`_ |
| 5  | **`coolant`**      | Present coolant QTY                                     | _Integer_           |
| 6  | **`crystals`**     | Bitfield of sky crystals player has acquired            | _Crystal number corresponds to position in bitfield (rightmost)_ |
| 7  | **`equipped`**     | Inventory ID of weapon player is currently armed with   | _Integer_           |
| 8  |  *`firebomb`*      | Fictitious bomb of devastation                          | _`Not implemented`_ |
| 9  | **`grenades`**     | Present grenade QTY                                     | _Integer_           |
| 10 |  *`gunchaos`*      | Has Chaos Gun                                           | _`Not implemented`_ |
| 11 |  *`gun_ember`*     | Has Ember Gun                                           | _`Not implemented`_ |
| 12 | **`gun_flame`**    | Has Flamethrower                                        | _`1`=yes \| `0`=no_ |
| 13 | **`gun_grenade`**  | Has Grenade Launcher _(required to throw grenades)_     | _`1`=yes \| `0`=no_ |
| 14 |  *`gun_laser`*     | Has Laser gun   | _Not implemented_                     | _`1`=yes \| `0`=no_ |
| 15 |  *`gun_peacock`*   | Has Peacock gun | _Not implemented_                     | _`1`=yes \| `0`=no_ |
| 16 |  *`gun_plasma`*    | Has Plasma gun  | _Not implemented_                     | _`1`=yes \| `0`=no_ |
| 17 | **`gun_rocket`**   | Has Rocket gun _(set to `1` by the rocket powerup)_     | _`1`=yes \| `0`=no_ |
| 18 | **`gun_triad`**    | Has Triad gun _(set to `1` by the triple-fire powerup)_ | _`1`=yes \| `0`=no_ |
| 19 | **`lives`**        | Present lives QTY                                       | _Integer_           |
| 20 | **`loot`**         | Present loot/money QTY                                  | _Integer_           |
| 21 | **`pow_hp_regen`** | Has HP-Regeneration Powerup                             | _`1`=yes \| `0`=no_ |
| 22 | **`shield`**       | Has shield                                              | _`1`=yes \| `0`=no_ |
| 23 | **`xp`**           | Present XP units                                        | _Integer_           |
| 24 | **`xp_level`**     | Present XP level                                        | _Integer_           |
| 25 | **`xp_level_max`** | Maximum XP level                                        | _Integer_           |
