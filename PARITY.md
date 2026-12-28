# Parity with upstream

Upstream: https://github.com/Tslat/Passive-Mobs, commit `e0c89b63c3f1eaf1ff1de2ffd0ffc8b1942e30fb`.

| Upstream | Here |
| --- | --- |
| Hostile mobs (`Enemy`) get no target | ignore rule for every target, tested |
| Neutral mobs target hostile mobs only | players are refused by a rule at once; other targets are taken away within half a second, tested |
| Nobody targets a pet or other ownable mob | covered by the two rows above; llamas are watched for wolves and tamed mobs, tested. Other peaceful mobs are not watched |
| Tag `c:immune_to_pacification` | the same tag, tested |
| Brain mobs cannot remember a non-hostile attack target | **not possible**: no operation refuses a brain memory in Marrow 0.3.18. Their damage to non-hostile mobs and players is cancelled instead, so they still chase, aim and play sounds. A warden's darkness, a breeze's wind push and a frog's or axolotl's approach stay |
| Goats never ram | goats still run and may push; the ram does no damage |
| Wither side heads pick no target | **not possible**: they still pick and shoot. Skull damage to non-hostile mobs and players is cancelled. Blue skulls shot at random do no damage either, and all skulls still break blocks as far as Minecraft allows |
| Attacks without a target (slime contact, ender dragon) | unchanged, as upstream |

## Different

- A mod's hostile mobs are covered when they are Minecraft `Enemy`s. A mod's own neutral mobs are not known and stay as they are, and a mod's brain mobs keep attacking.
- A mob gets its rule when a player first sees it. A mob nobody has seen since the server started fights other mobs as in Minecraft.

## Verified in a running game

In Minecraft `26.4.1`: a zombie, a skeleton and a creeper left a survival player unharmed, and a husk put in the exempt tag attacked. Neutral mobs, llamas, mobs with a brain and the wither were not tried.
