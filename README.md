# Emperor's Children for Dawn of War IV

A faction pack for [DoW4 Factions](https://github.com/narfman0/dow4-factions): **Emperor's Children** as its own entry in the
skirmish lobby, playing on the Space Marines rules. Single-player skirmish only.

**Status:** experimental. It loads, shows its own models, and its AI won its check match; nobody has played it by hand yet.

<!-- base -->
<!-- /base -->

## Commanders

| Commander | Rules of | |
|---|---|---|
| Fulgrim | `unit_spm_primarch_lion` | The Phoenician, Daemon Primarch of Slaanesh (Primarch rules). |
| Lord Exultant | `unit_spm_termcptuniq_default` | Seeks the perfect duel (Terminator Captain rules). |
| Sorcerer of Slaanesh | `unit_spm_chflibruniq_default` | Whispers and warpfire (Chief Librarian rules). |
| Herald of Slaanesh | `unit_spm_chaplainuniq_default` | Leads the dance (Chaplain rules). |
| Lord Kakophonist | `unit_spm_phoboscptuniq_default` | Conducts the wall of sound (Phobos Captain rules). |

## Units

| Emperor's Children | Space Marines unit it is a twin of |
|---|---|
| Cultists | `unit_spm_infiltrat*` |
| Emperor's Children Legionaries | `unit_spm_intercessor*` |
| Tormentors | `unit_spm_infernus*` |
| Flawless Blades | `unit_spm_asintercessor*` |
| Raptors | `unit_spm_asintjumppack*` |
| Daemonettes | `unit_spm_bladeguard*` |
| Noise Marines | `unit_spm_eliminator*` |
| Blastmasters | `unit_spm_eradic*` |
| Chaos Terminators | `unit_spm_terminator*` |
| Fiends of Slaanesh | `unit_spm_outrider*` |
| Sonic Dreadnought | `unit_spm_dreadnoughtrdm*` |
| Seducer | `unit_spm_invictor*` |
| Chaos Predator | `unit_spm_gladiator_reaper*` |
| Chaos Vindicator | `unit_spm_gladiator_valiant*` |
| Chaos Land Raider | `unit_spm_repulsorexec*` |
| Fulgrim | `unit_spm_primarch*` |
| Lord Exultant | `unit_spm_termcptuniq*` |
| Sorcerer of Slaanesh | `unit_spm_chflibruniq*` |
| Herald of Slaanesh | `unit_spm_chaplainuniq*` |
| Lord Kakophonist | `unit_spm_phoboscptuniq*` |

## Buildings

| Emperor's Children | Space Marines building it is a twin of |
|---|---|
| Desecrated Stronghold | `bdg_spm_hq*` |
| Chaos Temple | `bdg_spm_production1*` |
| Machine Pit | `bdg_spm_production2*` |
| Daemon Pit | `bdg_spm_production3*` |
| Sacrificial Circle | `bdg_spm_researchcenter*` |
| Warp Gate | `bdg_spm_redeployment*` |
| Dreadclaw | `bdg_spm_droppod*` |
| Listening Post | `bdg_spm_listeningpost*` |
| Plasma Generator | `bdg_spm_powergenerator*` |
| Power Node | `bdg_spm_powernode*` |
| Heavy Bolter Turret | `bdg_spm_turretsmall*` |
| Hellfire Tower | `bdg_spm_turretlarge*` |

## Install

1. Install the DoW4 Factions plugin (see its README).
2. Copy this repository's `pack/` folder to `BepInEx/plugins/DoW4Factions/packs/emc/`.
3. Pick **Emperor's Children** in the skirmish lobby's faction list.

## What is in this repository

Data tables only: identifiers, donor links, names and numbers (`pack/*.json`), MIT licence. No models,
pictures or audio are included or distributed. `mapping.json` and `voices.json` describe which model and
voice set go with which unit; the files themselves are built locally with the DoW4 Factions tools from art
you already have and stay on your machine.

Unofficial fan project. Warhammer 40,000 and Dawn of War are trademarks of Games Workshop; Dawn of War IV
is by KING Art Games.

## Screenshots

<!-- shots -->
<!-- /shots -->

## State on 2026-12-28

- **Models:** 37 of 37 photographed in the last tour.
- **Skirmish AI:** check match **won** (this faction on VeryHard with two stock allies against three VeryEasy opponents, one map).
- **Resource:** **Excess**: Every sensation feeds it: damage dealt most of all.
- **Fulgrim** is a stand-in in this pack: the model is Ultimate Apocalypse's Daemon Prince of Slaanesh. A model of your own goes over it as `models/override/fulgrim.tyrm` (`tools/pack_override.py`).
- **Buildings** are the Chaos Space Marines' in this legion's colours.

Not tested: playing it by hand, the HUD colour, voices by ear, animations judged in motion, stratagem and ability names on screen, other maps, matches between two Chaos factions.
