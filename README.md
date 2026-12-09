# pragma.plugins-characters

![License](https://img.shields.io/badge/license-Apache--2.0-blue)

**pragma.plugins-characters** is a pure-Rust active-characters plugin for Continuum, the pragma
physics engine: ragdolls driven by muscles and behaviours, simulated in the same world as everything
else.

## Place in the pragma ecosystem

This repository is a **plugin** of [Continuum](https://github.com/razedproduction/pragma.component-physics), the physics engine of the pragma ecosystem.
Plugin support (finding, loading, versions, enabling per project) belongs to the pragma asset
component. The plugin uses **only Continuum's public API**: its
[physics services](https://github.com/razedproduction/pragma.component-physics/blob/master/docs/plugin-services.md) and extension points. It adds no physics
solver of its own, since every solver lives in the engine (Continuum DECISIONS #53). What it needs
and does not find there is requested from Continuum as a generic service.

| Component | What it is |
|---|---|
| [pragma.core](https://github.com/razedproduction/pragma.core) | Threads, jobs, the frame graph, async tasks |
| [Continuum — pragma.component-physics](https://github.com/razedproduction/pragma.component-physics) | The physics engine; provides the services this plugin uses |
| [pragma.component-assets](https://github.com/razedproduction/pragma.component-assets) | Assets; hosts plugin support (loading, versions) |
| [pragma.plugins-vehicles](https://github.com/razedproduction/pragma.plugins-vehicles) | Vehicles plugin |
| [pragma.plugins-characters](https://github.com/razedproduction/pragma.plugins-characters) | Active characters plugin |

## Status

**0.0.1 — M0, design.** The design was written in Continuum and moved here on 2026-12-09
(Continuum DECISIONS #51); there is no code yet. Implementation starts when Continuum ships the
services listed in the [roadmap](docs/roadmap.md): the in-step stage (PS-1) arrives with
Continuum 1.1.0.

## Design at a glance

Characters are held up by **their own muscles**, not by animation. They balance, stagger and
step, catch their fall, brace, grab ledges and hang, roll down stairs, react to shots, blasts and
vehicles, and get up.

- **The body** is a Continuum multibody driven by stable implicit PD muscles.
- **Behaviours** with body-part masks and priorities run over balance, stepping, pose-tracking and
  reach controllers.
- **Interface:** typed requests in, typed events out; animation blends in both directions.
- **Any body shape** comes from profiles, not from one tuned skeleton.
- **Reference.** Behaviour is compared with delirium-physics on our own scenarios. Its code is never
  read, and the aim is to do better ([design §0, §10, §11](docs/design.md)).

## What it asks from Continuum

- An in-step stage, so muscles act in the same step.
- Multibodies with Jacobians and momentum.
- Implicit PD motors changed every step without waking cost.
- Soft swing-twist limits and breakable grips.
- Per-link contacts, batch casts for ground probes and grab candidates.
- Kinematic takeover from animation without a snap.
- Fields (water, wind, fire, blasts), points of interest for LOD.

The full list is in [design §12](docs/design.md).

Crate: `pragma_characters`. Not to be confused with Continuum's kinematic character controller, which moves a capsule through the level; this plugin simulates the body.

## Reliability

The rules of pragma.core and Continuum apply:
- **Deterministic (tier A).** The plugin's results are the same on any number of workers, in replays
  and on every peer of a networked game.
- **No panics.** Failures are typed errors or reported recoveries.
- **Fault isolation.** A fault in one item is contained by Continuum's extension isolation: the step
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
