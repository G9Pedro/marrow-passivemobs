# Passive Mobs (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Passive Mobs in the game](./docs/cover.webp)

![exempt](./docs/exempt.webp)
<!-- /pictures -->

Unofficial Marrow port of [Passive Mobs](https://github.com/Tslat/Passive-Mobs) by Tslat (MIT), for Minecraft `26.4.1` and Marrow `0.3.18`.

Not made by, endorsed by, or affiliated with the upstream author or Mojang Studios.

## What this mod does

- Hostile mobs attack nothing.
- Neutral mobs (wolves, bees, polar bears, iron golems) attack hostile mobs only.
- Llamas still spit back at you, but leave wolves and pets alone.
- Entity types in the tag `#c:immune_to_pacification` behave as in Minecraft.

Only the server needs the mod. There are no options; exempt mobs with the tag.

## Mobs with a brain

Piglins, piglin brutes, hoglins, zoglins, wardens, breezes, creakings, goats, axolotls and nautiluses
choose targets in a way Marrow 0.3.18 cannot stop. **They still run at you and look angry, but their hits do no
damage.** Some side effects stay: a warden's darkness, a breeze's push, an axolotl or nautilus chasing fish.
The same goes for the side heads of the wither: they still shoot, but the skulls do not hurt. See `PARITY.md`.

## Install

In the Marrow launcher, or `marrow add passivemobs`.

## Status

Passes the `SimHost` tests, `check --strict-wiring`, `pack`, a full compile and a short fuzz. Its in-game test, [`tests/e2e/passivemobs.json`](./tests/e2e/passivemobs.json), passes in the real Minecraft 26.4.1.

## Better than the original

- **The tag exempts every mob.** Upstream does not look at the tag for mobs with a brain, so a piglin in the tag stays peaceful there.

## License

Port code is MIT (`LICENSE`). The upstream license is in `LICENSE-UPSTREAM`. See `THIRD_PARTY_NOTICES.md`.
