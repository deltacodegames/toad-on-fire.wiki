# Appendix I

## List of Inventory IDs

### Persistent Items _(stored in game-save file)_

| ID | Code           | Description                                             | Notes               |
|----|----------------|---------------------------------------------------------|---------------------|
| 1  | `armor`        | Armor QTY/HP                                            | _Integer_           |
| 2  | `backpack`     | Has backpack for extended grenade max qty               | _`1`=yes \| `0`=no_ |
| 3  | `carry_sprite` | Sprite ID of item player has in-hand                    | _Used when carrying a key_ |
| 4  | `coffee`       | Has bag of coffee from Louie's Pub                      | _Not implemented_   |
| 5  | `coolant`      | Present coolant QTY                                     | _Integer_           |
| 6  | `crystals`     | Bitfield of sky crystals player has acquired            | _Crystal number corresponds to position in bitfield (rightmost)_ |
| 7  | `equipped`     | Inventory ID of weapon player is presently armed with   | _Integer_           |
| 8  | `firebomb`     | Fictitious bomb of devastation                          | _Not implemented_   |
| 9  | `grenades`     | Present grenade QTY                                     | _Integer_           |
| 10 | `gunchaos`     | Has Chaos Gun                                           | _Not implemented_   |
| 11 | `gun_ember`    | Has Ember Gun                                           | _Not implemented_   |
| 12 | `gun_flame`    | Has Flamethrower                                        | _`1`=yes \| `0`=no_ |
| 13 | `gun_grenade`  | Has Grenade Launcher _(required to throw grenades)_     | _`1`=yes \| `0`=no_ |
| 14 | `gun_laser`    | Has Laser gun                                           | _Not implemented_   |
| 15 | `gun_peacock`  | Has Peacock gun                                         | _Not implemented_   |
| 16 | `gun_plasma`   | Has Plasma gun                                          | _Not implemented_   |
| 17 | `gun_rocket`   | Has Rocket gun _(set to `1` by the rocket powerup)_     | _`1`=yes \| `0`=no_ |
| 18 | `gun_triad`    | Has Triad gun _(set to `1` by the triple-fire powerup)_ | _`1`=yes \| `0`=no_ |
| 19 | `lives`        | Present lives QTY                                       | _Integer_           |
| 20 | `loot`         | Present loot/money QTY                                  | _Integer_           |
| 21 | `pow_hp_regen` | Has HP-Regeneration Powerup                             | _`1`=yes \| `0`=no_ |
| 22 | `shield`       | Has shield                                              | _`1`=yes \| `0`=no_ |
| 23 | `xp`           | Present XP units                                        | _Integer_           |
| 24 | `xp_level`     | Present XP level                                        | _Integer_           |
| 25 | `xp_level_max` | Maximum XP level                                        | _Integer_           |

### Temp Items _(lost when exiting stage)_

| ID | Code                  | Description                                             | Notes               |
|----|-----------------------|---------------------------------------------------------|---------------------|
| 26 | `beamgates`           | . . .                                                   | n/a                 |
| 27 | `blink`               | Visibly blinking from taking damage                     | n/a                 |
| 28 | `boom_count`          | Explosion counter for end-of-boss effects               | _Integer_           |
| 29 | `bubble`              | Presently surrounded in "air bubble" sprite             | _`1`=yes \| `0`=no_ |
| 30 | `cannonballing`       | Presently volleying forward as a fireball of death      | _`1`=yes \| `0`=no_ |
| 31 | `captives`            | Remaining captives to rescue (I think)                  | _Not implemented_   |
| 32 | `drts_shld_idxptr`    | Pointer to dart that was reflected by shield (I think)  | _Integer representing dart index_ |
| 33 | `heatbar`             | Present heat-bar value                                  | _0 to 100 (I think)_ |
| 34 | `heatbar_breached`    | Weapon overheated                                       | _`1`=yes \| `0`=no_ |
| 35 | `heatbar_flux_qty`    | Units heat-bar is changing per cycle                    | _Integer_           |
| 36 | `heatbar_flux_sign`   | Direction heat-bar is changing                          | _`+1`=heating \| `-1`=cooling | `0`=neutral_ |
| 37 | `jetpack`             | Has jetpack                                             | _`1`=yes \| `0`=no_ |
| 38 | `jetpack_boost`       | Has jetpack booster (allows player to jet faster)       | _`1`=yes \| `0`=no_ |
| 39 | `jetpack_adrift`      | Used in ending scenes - means player is spinning slowly | _`1`=yes \| `0`=no_ |
| 40 | `jetpack_propel`      | Jetpack is thrusting                                    | _`1`=yes \| `0`=no_ |
| 41 | `knee_deep_in_sticky` | Presently on tar                                        | _`1`=yes \| `0`=no_ |
| 42 | `knee_deep_in_water`  | Presently in shallow water                              | _`1`=yes \| `0`=no_ |
| 43 | `lilypad`             | Presently surfing on lily pad                           | _`1`=yes \| `0`=no_ |
| 44 | `loot_at_start`       | Loot/money at start of stage                            | _Used to calculate loot acquired in-stage_            |
| 45 | `mob_pattern`         | Present FSM pattern                                     | _Used by mobs to keep track of attack/evade patterns_ |
| 46 | `num_rounds`          | Arbitrary ammo counter                                  | _Used by wizard to keep track of spell sparkles_      |
| 47 | `phase`               | Another "pattern tracker" like `mob_pattern`            | _Integer_           |
| 48 | `pow_death_denied`    | Has Death-Denied Powerup - cannot be killed             | _`1`=yes \| `0`=no_ |
| 49 | `pow_invincible`      | Has Invincible Powerup - cannot be hurt or damaged      | _`1`=yes \| `0`=no_ |
| 50 | `powtmr_chaos`        | Seconds remaining until Chaos Powerup expires           | _Integer_           |
| 51 | `powtmr_rocket`       | Seconds remaining until Rocket Powerup expires          | _Integer_           |
| 52 | `powtmr_rootbeer`     | Seconds remaining until Root Beer Powerup expires       | _Integer_           |
| 53 | `powtmr_triad`        | Seconds remaining until Triple-Fire Powerup expires     | _Integer_           |
| 54 | `equipped_spell`      | Present spell that wizard is casting/about-to-cast      | _Integer_           |
| 55 | `sprite`              | Deprecated                                              | _Not implemented_   |
| 56 | `strafe_mode`         | Presently using strafe action                           | _`1`=yes \| `0`=no_ |
| 57 | `swap_x`              | X-coord of grid to be swapped (used to teleport chests) | _Integer_           |
| 58 | `swap_y`              | Y-coord of grid to be swapped (used to teleport chests) | _Integer_           |
| 59 | `unit_w`              | Deprecated                                              | _Not implemented_   |
| 60 | `unit_h`              | Deprecated                                              | _Not implemented_   |