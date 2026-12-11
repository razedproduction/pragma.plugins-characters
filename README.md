<p align="center">
<img width="160" alt="Asset-1@4 167x" src="https://github.com/user-attachments/assets/77aae04e-ecb0-4cc1-8706-56823f0f50b4" />

</p>

# Soma

![License](https://img.shields.io/badge/license-Apache--2.0-blue)

**Soma** (repository `pragma.plugins-characters`) is a pure-Rust active-characters plugin for the
pragma engine, built on **Somatic Motion**: bodies that move by their own muscles, balance and
react, instead of playing back animation. It works in a pair with Physis (physics) and the other
pragma components: ragdolls driven by muscles and behaviours, simulated in the same world as
everything else.

## Place in the pragma ecosystem

Soma is the **dynamic behaviour of bodies**; the animation system (networks, state machines, blend
trees, IK, retargeting, motion matching) is **Choreia**,
[pragma.component-animation](https://github.com/razedproduction/pragma.component-animation). Soma's
behaviours run as nodes of its animation networks, so animation and physical behaviour are authored
in one place (DECISIONS #12).

This plugin is part of the **pragma engine**, not an extension of a single component. It works in a
pair with Physis, the physics engine, and alongside the other pragma components. It uses their
public APIs and owns the domain logic that belongs to none of them; none of them depends on it.
Every integration point is agreed with that component's own design. Physics needs are requested
from Physis as generic services ([plugin services](https://github.com/razedproduction/pragma.component-physics/blob/master/docs/plugin-services.md), PS-*). It adds no physics solver of its
own (Physis DECISIONS #53). Other needs go to the component concerned. Plugin support (finding,
loading, versions, enabling per project) belongs to the pragma asset component.

| Component | What the plugin uses it for |
|---|---|
| [Physis — pragma.component-physics](https://github.com/razedproduction/pragma.component-physics) | Physics: the body as a multibody, muscles as implicit PD motors, contacts per link, casts, fields, the in-step stage for sensors and controllers (services PS-*, §12) |
| [pragma.core](https://github.com/razedproduction/pragma.core) | Runs as tasks of the core's pool and frame graph; no own threads |
| [pragma.component-ecs](https://github.com/razedproduction/pragma.component-ecs) | A character is an entity; its profile, tone, active behaviours and requests are components (§6) |
| [pragma.component-assets](https://github.com/razedproduction/pragma.component-assets) | Plugin loading; `CharacterProfile` and `ReactionProfile` assets, skeleton import with the rig check (§2, §11 R9) |
| [pragma.component-animation](https://github.com/razedproduction/pragma.component-animation) | Pose tracking of clips, takeover from animation without a snap, get-up clip selection and blend back (§6) |
| [pragma.component-runtime](https://github.com/razedproduction/pragma.component-runtime) | Transform hierarchy; mapping between skeleton bones and body links |
| [pragma.component-renderer](https://github.com/razedproduction/pragma.component-renderer) | The skinned mesh follows the simulated pose; debug drawing of balance (centre of mass, support polygon) |
| [pragma.component-audio](https://github.com/razedproduction/pragma.component-audio) | Body impacts per part and material, falls, grabs, as typed events (§1 Output) |
| [pragma.component-ai](https://github.com/razedproduction/pragma.component-ai) | Gameplay and AI send behaviour requests (stagger, brace, protect head) and read the character's events |
| [pragma.component-editor](https://github.com/razedproduction/pragma.component-editor) | Playroom for tuning, rig check, the scenario runner with its screencast (§10) |
| [**Kinesis** — pragma.plugins-vehicles](https://github.com/razedproduction/pragma.plugins-vehicles) | Vehicle impacts, occupants and riders |
| [pragma.component-math](https://github.com/razedproduction/pragma.component-math) | Public math types |

Full details: [design](docs/design.md), section "Working with the pragma components".

## Status

**0.0.1 — M0, design.** The design was written in Physis and moved here on 2026-12-09
(Physis DECISIONS #51); there is no code yet. Implementation starts when Physis ships the
services listed in the [roadmap](docs/roadmap.md): the in-step stage (PS-1) arrives with
Physis 1.1.0.

## Design at a glance

**Somatic Motion** (Greek σῶμα, "body"; DECISIONS #11) is the name of the approach: motion is
produced by the simulated body itself, not by clips. Characters are held up by **their own
muscles**, not by animation. They balance, stagger and
step, catch their fall, brace, grab ledges and hang, roll down stairs, react to shots, blasts and
vehicles, and get up.

- **The body** is a Physis multibody driven by stable implicit PD muscles.
- **Behaviours** with body-part masks and priorities run over balance, stepping, pose-tracking and
  reach controllers.
- **Interface:** typed requests in, typed events out; animation blends in both directions.
- **Any body shape** comes from profiles, not from one tuned skeleton.
- **Reference.** Behaviour is compared with delirium-physics on our own scenarios. Its code is never
  read, and the aim is to do better ([design §0, §10, §11](docs/design.md)).

## What it asks from Physis (physics)

- An in-step stage, so muscles act in the same step.
- Multibodies with Jacobians and momentum.
- Implicit PD motors changed every step without waking cost.
- Soft swing-twist limits and breakable grips.
- Per-link contacts, batch casts for ground probes and grab candidates.
- Kinematic takeover from animation without a snap.
- Fields (water, wind, fire, blasts), points of interest for LOD.

The full list is in [design §12](docs/design.md).

Crate: `pragma_characters`. Not to be confused with Physis's kinematic character controller, which moves a capsule through the level; this plugin simulates the body.

## Reliability

The rules of pragma.core and Physis apply:
- **Deterministic (tier A).** The plugin's results are the same on any number of workers, in replays
  and on every peer of a networked game.
- **No panics.** Failures are typed errors or reported recoveries.
- **Fault isolation.** A fault in one item is contained by Physis's extension isolation: the step
  is rolled back, the item is disabled and reported, and the plugin's own fallback runs.
- **Fault injection.** Every milestone includes fault-injection tests.

## Documentation

- [Design](docs/design.md)
- [Roadmap](docs/roadmap.md)
- [Decision log](DECISIONS.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)

## License

[Apache-2.0](LICENSE) © 2026 razed.production.
