# Characters plugin roadmap

Characters held up by their own muscles ([design](design.md)). Reference: delirium-physics
(design §0, §10); where we do better: §11. Each milestone ends with a capture round against the
reference and the owner's side-by-side review.

Legend: ✅ done · 🚧 in progress · 📋 planned

The plugin has its own versions (DECISIONS #7, #8): C1–C3 are 0.1–0.3, 1.0.0 follows C3. Every milestone lists the Continuum services
([plugin services](https://github.com/razedproduction/pragma.component-physics/blob/master/docs/plugin-services.md))
it needs and the Continuum milestone that ships them; work on a milestone starts when they are
released. Each milestone ends with reference scenes, golden hashes (tier A), a bench and a
fault-injection run.

## M0 — Design (0.0.1)

- [x] Design moved from Continuum ([design](design.md), DECISIONS #1–#6)
- [x] Services this plugin needs listed (design §12)
- [ ] Workspace skeleton: `pragma_characters`, toolchain, lints, `deny.toml`, CI against Continuum
- [x] Capture path settled with the owner: replay output for the numbers, screencast for the review (DECISIONS #9)
- [ ] Scenario specs `CHR-*` written (design §10.2); neutral position format; metric extractor reading it

## C1 — Body, muscles, balance (0.1.0)

Continuum prerequisites: PS-1 in-step stages (Continuum M8, 1.1.0); PS-7 motors changed every step
without waking cost (M2); PS-2, PS-5 per-link contacts, PS-15, PS-16 (M3); PS-4 batch casts (M4);
PS-6 Jacobians and momentum, PS-8 soft swing-twist limits, PS-10 per-multibody self-collision,
PS-12 multibody takeover (M6).

- [ ] `pragma_characters` plugin: registration with its services, in-step stage, `PhysicsFrame` section,
      checkpoint state, asset validators; `CharacterProfile` (links, masses, limits, strength); humanoid profile
- [ ] Muscles: implicit PD motors, per-region tone; sensing (COM, support polygon, capture point, contacts, ground probes)
- [ ] Balance (ankle/hip strategy), capture-point stepping, stagger; impaired balance; teeter
- [ ] Pose tracking of animation clips (`PoseSource`/`PoseSink`), partial ragdoll masks
- [ ] Typed requests, arbitration by masks and priorities, reflex layer (§11 R4–R7)
- [ ] Skeleton import, rig check, takeover without snap, hand-back blend (§11 R9)
- [ ] Scenario specs CHR-PUSH, CHR-EDGE, CHR-IMPAIR, CHR-TRACK; metric extractor; first capture round, `TOL-*` set
- [ ] Bench: 50 active characters, budget 2 ms per step

## C2 — Falling and hands (0.2.0)

Continuum prerequisites: PS-9 breakable joints for grips (M3).

- [ ] Ballistic prediction; catch fall, smart/high fall, roll on landing, curl on stairs and slopes
- [ ] Brace, flinch, shot and melee reactions by body part; vehicle impacts
- [ ] Grab (IK reach, breakable grip), hang, pull up, let go
- [ ] CHR-SHOT, CHR-FALL, CHR-STAIRS, CHR-VEHICLE, CHR-GRAB captured and passing

## C3 — Full set (0.3.0)

Continuum prerequisites: PS-14 fields for water, wind, fire and blasts (M8; the solvers compiled in,
Continuum #54).

- [ ] Writhe, electrocution, protect head, hold wound; procedural patterns
- [ ] Get-up selection and blend back to animation
- [ ] LOD (active / passive / animated), sleeping, budgets and levels (Continuum #28, #37)
- [ ] 2D body with the same behaviours; non-humanoid profile example
- [ ] All CHR-* scenarios within `TOL-*`; owner's review passed
- [ ] Fault injection: behaviour panic and divergence → passive ragdoll, others unaffected

## 1.0.0 — API review (after C3)

- [ ] API review, complete rustdoc, versioning policy, the supported Continuum range, publication
