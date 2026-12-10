# Characters plugin: design

Status: **design**, moved here from Physis (pragma.component-physics) on 2026-12-09
(Physis DECISIONS #51). Implementation follows the [roadmap](roadmap.md). Decisions:
[DECISIONS.md](../DECISIONS.md). It is a plugin of the pragma engine that works in a pair with Physis (physics, through its
[plugin services](https://github.com/razedproduction/pragma.component-physics/blob/master/docs/plugin-services.md), §12) and with the other pragma components (§13).

References: "#N" is a decision of this plugin; "Physis #N" is a decision of the physics engine.

## 0. Goal and the reference

The owner's request (2026-12-08): ragdolls on the level of **delirium-physics** — a character that
is not animated but held up by its own muscles, so it balances, stumbles, braces, grabs, flails and
falls on its own, and reacts to pushes, shots, vehicles and falls.

**delirium-physics is the behaviour reference (the "golden")** (#2, amended by #6):

- we study **what it does and how it is built at the level of ideas**: its public user
  documentation (how-it-works, the modding guide, the changelog) was read on 2026-12-08 and is
  analysed in §11; its results are recorded on the reference scenarios of §10 and compared with
  ours;
- its **source code is not read**, and nothing concrete is taken: no code, parameter values or
  defaults, tuning tables, message or parameter names, file formats, body dimensions or assets. Its
  licence (GPL-3.0-only) and its origin (a port of NaturalMotion's Euphoria from GTA IV, with
  numbers read from the player's copy of the game) make any of those incompatible with this
  Apache-2.0 component;
- ideas, architecture and behaviour are not protected by copyright, so learning them and matching
  the behaviour is legitimate; our algorithms come from the published research in §9 and this
  engine's own multibody and motor code, our names and API are our own, our parameters are tuned by
  us until the metrics of §10 match;
- the goal is **better than the reference** (§11): same or better behaviour on the scenarios, plus
  what it structurally cannot do;
- limits: this covers copyright only — not patents (behaviour-based character animation was a
  patented field; check before a commercial release) and not trademarks (no "Euphoria",
  "NaturalMotion", "GTA" or "delirium" in our API, docs for users or marketing). Not legal advice;
  for a commercial release a lawyer should look at §10–§11 and the comparison log.

**Roles and the second reference** (#12, 2026-12-10). The owner's framing: in the pragma engine,
**Soma is the dynamic behaviour of bodies** — the role Euphoria plays next to morpheme in
NaturalMotion's products — and **pragma.component-animation is the animation system** — the role of
morpheme: networks, state machines, blend trees, IK, retargeting, motion matching, procedural
animation. Soma's behaviours run as **nodes of the animation network** (§6), so a game authors
animation and physical behaviour in one place.

The bar is therefore also **Euphoria as it behaves in released games** (GTA IV and V, Red Dead
Redemption, Max Payne 3 and others): recorded as a black box on our scenarios (§10), from the owner's
own copies, compared by the metrics of §10.4, with the same rules as for delirium-physics above.
**Never used, read or summarised:** NaturalMotion's source code or SDKs in any form, including leaked,
decompiled or "fixed" copies published by third parties, and binaries of their tools. Learning from
them would make this design derivative of someone else's trade secrets, whatever we wrote ourselves;
our design comes from §9, from black-box observation and from our own engine.

## 1. Capabilities

| Group | Capability | Notes |
|---|---|---|
| Standing | **Balance** under pushes: ankle and hip strategies, then **stepping** | the core of everything else |
| | **Stagger / stumble**: a sequence of recovery steps after a strong push, until balanced or falling | |
| | **Teeter** at an edge: arms windmill, hips back, recover or fall | edge probe (§3) |
| | **Impaired balance**: drunk, dizzy, injured leg, slippery ground (ice) | parameters of the balance controller |
| Reactions | **Hit reactions**: flinch, shot reactions (by body part and impulse), staggering from hits, melee impacts | partial (upper body) or full body |
| | **Vehicle impacts**: thrown onto the hood, rolling over the car, falling off | contact sensing + protective behaviours |
| | **Electrocution**, convulsions, **writhing** on the ground in pain | procedural joint targets |
| Falling | **Catch fall**: arms reach to the predicted impact point, knees bend | protective reach |
| | **Smart / high fall**: posture in flight, legs ready, roll on landing; **windmilling** in a long fall | ballistic prediction |
| | **Rolling down stairs and slopes**, curling to protect the head | |
| | **Brace** against an incoming object or wall | |
| Hands | **Grab**: ledges, railings, walls, vehicles, other characters; hang (**dangle**), pull up, let go when too weak | IK reach + breakable grip constraint |
| | **Protect head**, hold a wound | |
| Recovery | **Get up** from any pose: choose a get-up animation by pose and blend back to animation | with pragma.component-animation |
| Mixed | **Partial ragdoll**: legs animated, upper body physical (and the reverse) | per body-part masks |
| | **Powered ragdoll following animation**: walk/run clips tracked by muscles, so collisions push back | pose tracking |
| Gameplay | Drag a character by a body part, tie them with ropes, throw them; NPCs fighting back as physical bodies | through the same API |
| Held and moved | Being yanked by a point, dragged by a rope, carried, hanging by the arms, tackled, pulled from a car | external constraints + protective behaviours |
| Body state | Injury per limb, loss of strength, severed limbs, dead/limp, breathing, aiming and firing while partly ragdolled, crawling | tone, joint breaking (Physis, PS-9), split masks |
| Environment | Floating and swimming (S7 hydro), burning (S9), thrown by blasts (S6), pushed by wind (S3), crushed by objects | through the solver fields and force accumulator, not special messages |
| Crowds | Many characters touching each other and the world, with collisions switched per state | same world, same solver |
| Output | Events: balance lost, stepping, falling, landed, grabbed, released, hit body part, injury magnitude | to gameplay and audio (N9/N11 style) |

## 2. The body

- **A multibody** (reduced coordinates) of 15–21 links per humanoid: pelvis, 3 spine, neck, head,
  2× (clavicle, upper arm, forearm, hand), 2× (thigh, shin, foot, optional toes). Reduced
  coordinates keep chains exact at the high mass ratios of a body (hands vs torso) and give cheap
  joint-space control; Physis's multibodies already support armature, limits, motors and dry
  friction per joint.
- **Joints:** ball (hips, shoulders, spine) with swing-twist limits (cone + twist); hinge (knees,
  elbows); universal (wrists, ankles). Limits are soft (compliant) to avoid jerks at the boundary.
- **Shapes:** capsules for limbs, boxes or convex hulls for torso, feet and hands; feet with a flat
  sole for stable contact. Collision filtering inside the body by adjacency, plus self-collision for
  arms vs torso and legs vs legs.
- **Profile:** a `CharacterProfile` asset — skeleton mapping (bones → links), proportions, mass per
  link (from total mass and a body-segment table from biomechanics literature), joint limits,
  strength per joint group. Generated from a rigged mesh by a tool; tuned by hand. Non-humanoids
  (quadrupeds, creatures) use the same machinery with their own profile and behaviours.

## 3. Sensing

Per character, per step, from the engine (no queries into gameplay):

- centre of mass and its velocity; **support polygon** from the foot contacts; **capture point**
  (where the character must step to stop);
- contacts per link (which part touches what, impulse, normal, material) from `PhysicsFrame` events;
- ground probes under and ahead of the feet (height, slope, friction, edge detection);
- ballistic prediction of the pelvis while airborne (time to impact, impact point and normal);
- grab candidates: edges and graspable surfaces near the hands (shape-cast queries);
- incoming objects (relative velocity of nearby bodies) for bracing and flinching.

## 4. Actuation: muscles

- Every actuated joint has a **joint motor with a stable (implicit) PD law**: target orientation,
  target velocity, stiffness, damping, maximum torque. Implicit PD (Tan, Liu & Turk 2011) stays
  stable at the high gains a standing body needs at 60 Hz; Physis's motor model already solves
  motors inside the constraint solver, which is that kind of implicit formulation.
- **Muscle tone** per body region (legs, spine, arms, neck): scales stiffness and maximum torque, so
  "strong", "weak", "relaxed", "unconscious" and "dead" are one parameter; injuries lower it locally.
- Optional **Hill-type** muscle model (force–length–velocity) for characters where fatigue and
  strength curves matter (sports, survival games); off by default.
- **Virtual forces** through Jacobian transpose (pelvis height, torso uprightness, COM over support)
  turned into joint torques, as in SIMBICON-style and generalized biped controllers (Coros et al.
  2010), so balance does not need full inverse dynamics.

## 5. Control architecture

```
 animation pose (optional) ──┐
 behaviour messages ─────────┤
                             ▼
 ┌──────────────── behaviour layer ────────────────┐   events ─► gameplay, audio
 │ active behaviours with priorities and part masks │
 │ (balance, stagger, catch fall, grab, writhe, …)  │
 └────────────────────────┬─────────────────────────┘
                          ▼  per-part requests (targets, gains, IK goals, grip constraints)
 ┌──────────────── controllers ────────────────────┐
 │ balance & stepping · pose tracking · IK reach    │
 │ look-at · protective reach · procedural patterns │
 └────────────────────────┬─────────────────────────┘
                          ▼  joint targets, gains, max torques, virtual forces
                 multibody motors in Physis's solver
```

- **Behaviours** are small state machines (`Behaviour` trait: `start(params)`, `update(sensors) ->
  requests`, `feedback()`), each owning a mask of body parts. Several run at once: e.g. *stagger*
  owns the legs and pelvis, *protect head* the arms, *look at threat* the neck. Conflicts on a part
  are resolved by priority with blending over a few frames.
- **Balance and stepping:** COM over the support polygon by ankle/hip strategies; when the capture
  point leaves the polygon, a **step** is planned to it (foot placement from COM velocity, as in
  SIMBICON, Yin et al. 2007, and capture-point stepping, Pratt et al. 2006); several steps make a
  stagger; failure after N steps hands over to a falling behaviour.
- **Pose tracking:** joint targets from an animation pose with per-region gains; with high gains the
  character follows the clip but is still pushed by the world (Zordan & Hodgins 2002, "motion
  capture-driven simulations that hit and react").
- **Falling:** predicted impact drives *catch fall* (arm reach to the impact point, bent elbows),
  *roll* on landing for high falls and *curl* on slopes and stairs; landing strategies from Ha, Ye
  & Liu 2012.
- **Grab:** IK reach of the hand to a candidate; on contact, a grip constraint (a joint with a break
  force scaled by arm strength and fatigue); hang, swing, pull up, let go.
- **Procedural patterns:** writhing, convulsions, flailing — joint targets from smooth noise and
  phase oscillators, layered on low muscle tone.

## 6. Animation and gameplay integration

- **Ragdoll ↔ animation blending** in both directions: drive physics from the animation pose
  (powered ragdoll), hand control to physics on a hit, and on **get up** pick the get-up clip whose
  first pose best matches the ragdoll's pose, align it, and blend back.
- **Behaviours as nodes of the animation network** (#12). pragma.component-animation evaluates
  networks of nodes (its architecture §9); Soma registers its behaviours (balance, stagger, catch
  fall, brace, grab, get up, pose tracking with gains) as **extension nodes**: a node takes the
  animated pose from its inputs as the target, runs the behaviour on the simulated body and outputs
  the simulated pose, with weights and body-part masks like any other node. State machines of the
  network switch between animated and physical states; transitions blend both ways. The animation
  component defines the extension node API and never depends on Soma. Until that API ships, the
  interface is a trait in this plugin (`PoseSource`, `PoseSink`), replaced by the node API later.
- **Messages API** (typed, not strings): `world.characters().send(id, Behaviour::Stagger {
  push, .. })`; gameplay events (shot, explosion via S6, vehicle contact) are converted to messages by
  default rules the game can override.
- **ECS:** the character is a set of components through the ECS bridge (Physis #6).

## 7. Performance and determinism

- Cost per character per step: one multibody of ~20 links (solved inside Physis's solver, in the
  same island as what it touches), a handful of shape casts, and the behaviour update. Target: **50
  fully active characters within 2 ms per 60 Hz step** on one worker of the reference machine,
  behaviours in parallel across characters through the executor. To be confirmed by the C1 bench.
- **LOD:** full active ragdoll near the camera; passive ragdoll (muscles on a fixed relaxed pose)
  further; animation only far away or off-screen; a character that has settled sleeps. In `Strict` and
  `SameMachine` worlds the distances are measured from points of interest set by the game and
  replicated, not from each peer's camera (Physis #37, #46; PS-15).
- **Determinism tier A** (Physis #25): behaviours are deterministic functions of the sensors;
  noise comes from a seeded per-character generator; so a replay or a network rollback reproduces
  every stumble.
- **Faults** (Physis #36; extension isolation, Physis #52): a behaviour that panics or makes its character diverge drops that
  character to a passive ragdoll, then to sleep, and is reported; the other characters and the
  world are unaffected (Physis [fault-tolerance.md](https://github.com/razedproduction/pragma.component-physics/blob/master/docs/fault-tolerance.md) §3.7).
- Optional later: **learned controllers** (DeepMimic, Peng et al. 2018; AMP, Peng et al. 2021) as a
  behaviour type running a small policy network on the CPU. Trained by the game's team on its own
  motion data; no network or dataset ships with the engine (data licences, cf. motion-capture
  datasets with non-commercial terms).

## 8. Crate and dependencies

`pragma_characters` (this repository): a plugin, loaded through the pragma asset component's plugin
support. It uses only public APIs: Physis's (`pragma_physics_framework` and the engine crates)
and those of the other pragma components (§13). With Physis it registers an in-step stage (sensors and controllers), a `PhysicsFrame` section,
checkpoint state and asset validators. Fields for water, fire, blasts and wind come through PS-14;
there is no GPU code. Not to be confused with Physis's kinematic character controller
(`control`), which moves a capsule through the level for gameplay; this plugin simulates the body.
3D first. A 2D version for side-scrollers, with the same behaviours on a planar body, comes later
(Physis #30).

The physics it needs is listed in §12; per-step motor changes, soft swing-twist limits, breakable
grips, per-link contacts and casts that exclude the character's own links are Physis services,
not code of this plugin.

## 9. Sources (public research)

- K. Yin, K. Loken, M. van de Panne. *SIMBICON: Simple Biped Locomotion Control.* SIGGRAPH 2007.
- S. Coros, P. Beaudoin, M. van de Panne. *Generalized Biped Walking Control.* SIGGRAPH 2010.
- J. Pratt, J. Carff, S. Drakunov, A. Goswami. *Capture Point: A Step toward Humanoid Push Recovery.* Humanoids 2006.
- J. Tan, K. Liu, G. Turk. *Stable Proportional-Derivative Controllers.* IEEE CG&A 2011.
- V. Zordan, J. Hodgins. *Motion Capture-Driven Simulations that Hit and React.* SCA 2002.
- V. Zordan, A. Majkowska, B. Chiu, M. Fast. *Dynamic Response for Motion Capture Animation.* SIGGRAPH 2005.
- A. Macchietto, V. Zordan, C. Shelton. *Momentum Control for Balance.* SIGGRAPH 2009.
- S. Ha, Y. Ye, C. K. Liu. *Falling and Landing Motion Control for Character Animation.* SIGGRAPH Asia 2012.
- X. B. Peng, P. Abbeel, S. Levine, M. van de Panne. *DeepMimic.* SIGGRAPH 2018; X. B. Peng et al. *AMP: Adversarial Motion Priors.* SIGGRAPH 2021.
- E. Catto. *Ragdoll physics* (GDC 2012 talk) for joint limits and solver stability of ragdolls.

## 10. Reference comparison (golden behaviour)

### 10.1 Roles

| Role | Does | Never |
|---|---|---|
| **Observer** (the owner, on a machine with their own copy of the game) | runs delirium-physics on the reference scenarios, records results, describes in their own words what the character did | passes on source code, internal names or numbers read from the game or the reference's files |
| **Implementers** | build the engine from this design, the papers of §9, the scenario specs and the recorded results | read the reference's source code or copy names, values or formats from its docs |
| **CI** | runs our engine on the same scenarios and compares metrics with the recorded ranges | — |

### 10.2 Scenarios

Our own specification, independent of the reference, each with a stable ID used by tests and
issues. Same body proportions and mass on both sides (an adult of 1.8 m, 75 kg), flat ground with
friction 0.8 unless stated, 60 Hz.

| ID | Scenario | Variations |
|---|---|---|
| CHR-PUSH | standing, impulse at the chest/pelvis/shoulder | 8 directions × 5 magnitudes |
| CHR-SHOT | standing or walking, impulse at a body part (head, chest, arm, leg) | parts × magnitudes, single and burst |
| CHR-FALL | dropped or walking off an edge | heights 0.5, 1, 2, 4, 8, 15 m; feet first / face first / back |
| CHR-STAIRS | pushed down a staircase and a 30° slope | 3 push magnitudes |
| CHR-EDGE | standing at an edge, pushed toward it | small, medium, large push |
| CHR-VEHICLE | hit by a box-shaped vehicle | 10, 20, 40, 60 km/h; front, side |
| CHR-GRAB | falling past a ledge or a railing within reach | reach distances, speeds |
| CHR-IMPAIR | standing/walking with impaired balance (drunk), on ice | push magnitudes |
| CHR-PAIN | lying wounded; electric shock for 1, 3 s | — |
| CHR-TRACK | following a walk and a run clip while a box hits the torso | box masses |

### 10.3 What is recorded

Every run is captured twice, on both engines (DECISIONS #9):

- **Replay output** (the numbers): the run is recorded as a replay, played back, and dumped per
  frame into our neutral position format: world positions and orientations of head, pelvis, hands
  and feet. For our engine the replay is Physis's checkpoint plus command log.
- **Screencast** (the picture): a fixed-camera screen recording of the same run, for the owner's
  side-by-side review and notes.

Before the first capture round, one run is checked by eye against its own screencast, so the dump
and the picture agree. From the replay output we extract the same **metrics** for both engines:

- **outcome class**: recovered in place / recovered after steps / fell / grabbed and held;
- number of steps, step lengths and directions; time to recover or to ground contact;
- centre-of-mass and head-height curves (compared with dynamic time warping, after aligning the
  start);
- first body parts to touch the ground; whether the hands reached the impact point before the head;
- time to come to rest, final pose class (face up, face down, side, curled);
- for grabs: success, hang time, fall after release.

Video pairs (reference and ours, same camera) are kept for the owner's side-by-side review, which
gives each scenario a pass/fail mark next to the numbers.

### 10.4 Tolerances and acceptance

- The outcome class must match in **≥ 90 %** of the variations of a scenario, and on every
  variation where the reference's outcome is stable (the same across small perturbations of the
  push).
- Scalar metrics within ranges set per scenario from the reference's own spread (run with small
  random perturbations; the range is the reference's spread widened by a stated factor, typically
  ±20 % or ±1 step).
- Curves within a DTW distance threshold per scenario, set after the first full capture.
- Each range is written in the scenario spec as `TOL-<ID>` with the reason; changing one needs an
  entry in DECISIONS.

### 10.5 Where the recordings live

- Replays, their dumps and screencasts come from running a program fed with the game's data, so they are
  **not committed to this repository**; they stay in the owner's private storage, with a manifest
  (scenario ID, date, reference version, SHA-256 of each file).
- The repository holds the scenario specs, our metric extractor, the acceptance ranges (`TOL-*`,
  our numbers) and our own golden hashes (tier A, Physis #25), which are what CI checks on every
  change.
- The capture tool that plays the reference's replays back and dumps them lives outside this
  repository and outside the pragma workspace (it would have to follow the reference's licence), and
  never links into our crates. It writes only the neutral position files described above.
- A comparison log (date, scenario, reference version, our commit, verdict) is appended for every
  capture round, as evidence of the process.

## 11. The reference analysed, and where we do better

From the reference's public documentation (read 2026-12-08, no source). Left: how it works, in our
words. Right: our decision. Every row is a requirement of C1–C3.

| # | The reference | Consequence | Ours |
|---|---|---|---|
| R1 | Its **own small physics**: capsule parts, joints, ground contact, the level as one-sided triangles, moving objects passed in as boxes and set again every step; host objects see the parts as kinematic bodies | Coupling with the game is one-way per step; thin walls are tunnelled at ~15 m/s; the character knows only the ground the host copies into it (hosts build floors from ray grids) | The character is a multibody **in the same world and solver** as everything else: two-way contacts with every body, real colliders of the level, CCD for fast parts, two-sided shapes, the same materials |
| R2 | **One-substep lag**: physics applies the drive decided on the previous substep | Reaction latency of one substep | Sensors read at the end of a step; controllers run in the pre-solve stage of the next; motor targets solved **implicitly inside** the solver (§4), so stiff gains do not need the lag for stability. Controllers may run per substep |
| R3 | **Fixed body topology** (one humanoid layout) tuned for one height; bodies outside ~0.9–1.1 of it run with the world and clock scaled; odd bodies need a per-kind search of balance settings taking seconds | Giants, children, creatures and non-humanoids are second-class | **Any topology** from `CharacterProfile`; controllers written in normalised terms (gains from each joint's effective inertia and mass, Froude scaling of step timing and length), so size needs no world scaling; offline auto-tuning is a tool, not a run-time search; quadrupeds use the same layers with their own gait/support logic |
| R4 | **Stringly-typed messages** with named parameters; unknown or unused parameters are accepted and only counted | Typos are silent; tools need a run-time table | **Typed** behaviour requests (Rust enums/structs), checked at compile time; a reflection table only for editors and scripting |
| R5 | Behaviours writing the same muscles **fight**; the caller must stop all, then start the next | Fragile composition | **Arbitration** by body-part masks and priorities with blending over a few frames (§5); the layer refuses or queues conflicting requests and reports it |
| R6 | A push alone produces **no reaction**; the caller must also send the matching reaction | Every game reimplements hit-to-reaction glue | A **reflex layer**: contacts, impulses and field forces raise default reactions (flinch, stagger, catch fall, brace) by rules the game can override or switch off |
| R7 | Events as a **list of named strings** cleared every step | Easy to miss, stringly typed | Typed events in a `PhysicsFrame` section (Physis #9, #52), with body part, magnitude and tick |
| R8 | **Get-up**: a learned network that the documentation itself calls a failed experiment; in practice the game's get-up clips | No reliable physical get-up | Pose-matched clip selection + muscle tracking of the clip with a balance assist (C3); learned controllers only as an optional behaviour type (§7) |
| R9 | **Host integration pain points** documented at length: bone mapping by name guessing, bind-pose vs animated pose mix-ups, inverted quaternions, helper bones on parts, snap on takeover, mesh off the body after root moves, jitter from stepping at 60 Hz under a faster frame rate | Most integration bugs are in the glue, not the physics | Tooling as part of C1: skeleton import with explicit mapping and a **rig check** (mirror, limits, rest pose), **takeover without snap** (start from the animated pose and velocity), root handling and interpolation by the fixed-step accumulator (architecture §3.3), blend back on hand-over. In the pragma engine this glue is ours, not the game's |
| R10 | Joint **armature** is what keeps short and heavy bodies standing; host engines without it cannot run the reference's drives | Drives are tied to its own integrator | Armature is native in our multibodies; the same drives work on every body we simulate |
| R11 | Water, fire, blasts are **special messages** (a buoyancy behaviour with a surface point, a burning flag, a blast task) | Not consistent with the rest of the world | Real fields: S7 buoyancy and drag on every link, S9 heat, S6 blast pressure, S3 wind; behaviours only add the *reaction* (swim, flail, cover) |
| R12 | Severing a limb is a dedicated call | | Joint breaking in Physis (`StructuralEvent::JointBroken`), the multibody splits; injuries and bleeding are tone changes |
| R13 | Crowds stepped in parallel, the same result on any thread count | A good property | Same: tier A determinism (Physis #25) through the pragma_core executor |
| R14 | Tuning sets per weapon class, per-character strength, per-behaviour overrides | Useful knobs | Same knobs, as typed assets (`ReactionProfile`, `CharacterProfile`), our own values |
| R15 | No performance numbers in the docs | | Measured budget (§7) with a bench gate; LOD from active to passive to animated |

What we keep as good ideas (ideas only): muscles as the only actuators; behaviours as small
controllers with body-part masks; a central balancer that hands over to falling reactions; one-shot
vs running behaviours; a takeover from animation and a hand-back; a playroom for tuning — for us an
example app on the pragma engine, not part of this crate.

## 12. What this plugin asks from Physis

| Service | Used for |
|---|---|
| PS-1 in-step stages | sensors and controllers before the solve, muscles in the same step |
| PS-2 body state reads | centre of mass, link velocities, support polygon |
| PS-3 forces at a point | assists, external pushes from behaviours |
| PS-4 batch rays and shape casts | ground probes, edge detection, grab candidates |
| PS-5 contacts per link | which part touches what; hit reactions |
| PS-6 multibodies with Jacobians | the body; J^T·F virtual forces; momentum for balance |
| PS-7 implicit PD motors, changed every step | muscles and tone |
| PS-8 soft swing-twist limits | joints without jerks at the boundary |
| PS-9 breakable joints | grips, severed limbs |
| PS-10 filtering per link | self-collision rules, collisions switched per state |
| PS-11 materials | slip on ice, surface reactions |
| PS-12 kinematic takeover | animation ↔ physics without a snap |
| PS-14 fields | water, wind, fire, blasts |
| PS-15 points of interest | LOD in `Strict` and `SameMachine` worlds |
| PS-16 step context | seeded per-character noise, substep index |

A missing or insufficient service is requested from Physis as a generic service, never as
character code in the engine (Physis #52).

## 13. Working with the pragma components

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
| [pragma.component-animation](https://github.com/razedproduction/pragma.component-animation) | The animation system: Soma's behaviours are extension nodes of its networks; pose tracking of clips, takeover from animation without a snap, get-up clip selection and blend back (§6, #12) |
| [pragma.component-runtime](https://github.com/razedproduction/pragma.component-runtime) | Transform hierarchy; mapping between skeleton bones and body links |
| [pragma.component-renderer](https://github.com/razedproduction/pragma.component-renderer) | The skinned mesh follows the simulated pose; debug drawing of balance (centre of mass, support polygon) |
| [pragma.component-audio](https://github.com/razedproduction/pragma.component-audio) | Body impacts per part and material, falls, grabs, as typed events (§1 Output) |
| [pragma.component-ai](https://github.com/razedproduction/pragma.component-ai) | Gameplay and AI send behaviour requests (stagger, brace, protect head) and read the character's events |
| [pragma.component-editor](https://github.com/razedproduction/pragma.component-editor) | Playroom for tuning, rig check, the scenario runner with its screencast (§10) |
| [pragma.plugins-vehicles](https://github.com/razedproduction/pragma.plugins-vehicles) | Vehicle impacts, occupants and riders |
| [pragma.component-math](https://github.com/razedproduction/pragma.component-math) | Public math types |

Order inside a frame: input and AI requests are read before the physics tick. The plugin's in-step
stage runs inside Physis's step. Animation, audio, renderer and UI read the plugin's events and
state after the tick, through frame-graph resources, never during the step. Interfaces to
components that have no code yet are traits in this plugin (as `PoseSource`/`PoseSink` for
animation, replaced by its extension node API, #12), replaced by the component's own API once it ships.
