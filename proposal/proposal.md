# Project Proposal — Project Rogue

**Department of Computer Science**  
**CPSC 490 Undergraduate Seminar in Computer Science — Proposal for Capstone Project**

**Group 18 — ProStrats (Procrastination Strategies)** · Sponsor: independent  
Authors: Monroe, Austin (austin2578), Truong, Brady (Ztaco10), Brodersen, Kimberly (Kmbroders), Armenta, Maximiliano (MaxArmenta-04), Bumatay, Rebekah (r1beka)  
Repository: https://github.com/austin2578/CPSC490-G18-ProStrats  
Date: 2026-11-29

---

## 0. Abstract
Project Rogue is a 2D platformer roguelite that explores how combat, equipment, and character builds work together to create different routes and how these decisions affect a run. Project Rogue draws mechanic and world building inspiration from other games such as Dead Cells, Hades, Slay the Spire, and Salt and Sanctuary.

The project features flexible starting classes, run-specific attributes, boons, branching routes, and distinct weapon types with a goal of achieving character build variety and replayability through persistent progression each run. By combining structured randomness with unique encounters, Project Rogue seeks to provide varied runs while preserving previous combat, exploration, and platforming experience. The primary goal of this project is to develop a playable prototype and test how well these systems can work together. The proposed systems / mechanics will be tested by playing the game ourselves to determine whether players will be able to understand different build options, make meaningful decisions, and adapt to new weapons and abilities that can be unlocked on different routes or playthroughs.

The prototype is being developed in C# using Unity 6000.3.25f1 with the goal of becoming a downloadable Windows game. The current prototype establishes foundations for player movement and class specific traversal in a handcrafted traversal room, a shared combat pipeline that applies ability costs, cooldowns, attribute scaling, and damage. The current UI includes a single playable arena with a title screen, pause and settings menus, and death, completion, and retry flow. The team has also developed early versions of starting classes, selectable weapons and elements, attributes and respec, and boons and status effects. Reward nodes track Gold, XP, Attribute Points, and Mastery during a run. These systems were verified through playtesting, Unity Editor checks, and a successful launch of the build menu prototype. Several systems remain to be built and the team will integrate all the systems in a complete run which is planned for CPSC491. A playtest protocol has been prepared to evaluate the current finished systems. At least five playtest sessions will record the class, weapon, route, and build choices to determine whether players can create distinct builds and make choices in response to different rewards and route options.

## 1. Introduction

Roguelite games are built around repeated runs in which the player faces changing challenges, rewards, and opportunities to develop a character. In an action-focused roguelite, these strategic decisions occur alongside real-time combat, movement, and exploration. As a result, both player execution and character-building choices can influence whether a run succeeds. Replayability depends not only on the number of available weapons, upgrades, or routes, but also on whether those options create decisions that remain meaningful over repeated attempts.

One problem Project Rogue addresses is build lock-in. A starting class can provide useful identity, but if class choice permanently determines which weapons or abilities remain effective, later rewards may appear optional while only a narrow subset is actually viable. A similar problem occurs when weapon progression is reduced to choosing the item with the larger damage number. In both cases, the player has nominal variety without much reason to reconsider the direction of the build.

Project Rogue therefore treats starting class as an initial bias rather than a permanent restriction. Knight, Mage, and Thief begin with different attribute and resource profiles and distinct traversal utilities, but every class can use every supported weapon family. During a run, attributes, respec opportunities, weapon-family Mastery, randomized affixes, active skills, boons, and rewards can change which options are valuable. Replacing a weapon can therefore become a strategic choice that may encourage the player to redistribute attributes or pursue different future rewards instead of functioning only as a direct numerical upgrade.

Level structure creates a separate design problem. Fully randomized terrain can increase variety, but excessive randomness can reduce the quality of deliberate platforming, combat spaces, and encounter pacing. Fully authored levels preserve deliberate design but can become predictable across repeated runs. Project Rogue addresses this tradeoff by separating run structure from room construction: the route graph, encounter sequence, and rewards can vary while individual combat, traversal, puzzle, or event rooms remain handcrafted.

The project combines these ideas into a 2D action roguelite platformer centered on flexible character building, weapon-driven combat, and branching progression. The contribution of Project Rogue is not any single mechanic in isolation. Instead, the project investigates whether class identity, replaceable weapons, run-local progression, rewards, and route selection can interact without becoming too restrictive or too difficult to understand. The prototype and later playtests are intended to provide evidence about that question rather than assume the design is successful in advance.

### 1.1 Related Work

Action roguelites, action RPGs, and roguelike deckbuilders provide useful precedents for Project Rogue because they connect repeated runs or long-term progression with equipment, build choices, and route selection. The comparison below focuses on the design dimensions most relevant to this project rather than attempting to rank the quality of the referenced games.

*Dead Cells* is the closest reference for the proposed moment-to-moment gameplay. Motion Twin describes it as a 2D action-platformer with pattern-based enemies, distinctive weapons and spells, nonlinear paths, and hidden passages [1]. These features connect combat execution with exploration: route selection changes the spaces and challenges encountered, while movement and enemy recognition determine whether the player survives. This makes *Dead Cells* a useful precedent for Project Rogue's combat rooms, traversal challenges, and route structure. Project Rogue differs by explicitly pairing replaceable weapons with freely assignable run-local attributes and weapon-family Mastery so that a weapon change can affect multiple progression decisions instead of only the equipped moveset.

*Hades* provides a complementary reference for character builds. Supergiant Games describes weapons and selectable Olympian boons as sources of build variety, alongside permanent improvements available through the Mirror of Night [2]. Its relevance to Project Rogue is the interaction between real-time combat and temporary choices that modify the player's attacks and abilities. Project Rogue similarly uses boons and effects that can modify attacks, resources, and status behavior. Its intended distinction is the additional emphasis on changing build direction during a run through weapon replacement, attribute redistribution, and weapon-family Mastery.

*Salt and Sanctuary* provides a useful example of combining 2D action combat with RPG-style character customization. Ska Studios describes discoverable, craftable, and upgradeable equipment within an interconnected world containing platforming challenges, secrets, and hidden shortcuts [3]. These features make it relevant to Project Rogue's relationship between equipment decisions, combat, and exploration. The main structural difference is that *Salt and Sanctuary* uses an interconnected campaign world, whereas Project Rogue proposes run-based progression through a branching sequence of handcrafted rooms.

*Slay the Spire* is relevant to strategic planning even though its combat is card-based rather than action-platforming. Mega Crit describes a changing map, choices between safer and riskier paths, and interactions between cards and relics [4]. These systems make adaptation part of progression: the value of a reward depends on the current deck, while a route affects which future opportunities become available. Project Rogue applies a similar principle to weapons, boons, rewards, and encounter selection, but asks the player to execute the resulting strategy through real-time movement and combat.

| Existing approach | Relevant strengths | Tradeoff relative to Project Rogue | Project Rogue emphasis |
|---|---|---|---|
| *Dead Cells* [1] | 2D action combat, distinctive equipment, nonlinear routes, exploration | Does not directly specify Project Rogue's attribute/Mastery relationship | Replaceable active weapons combined with run-local attributes and family Mastery |
| *Hades* [2] | Action combat with temporary boon-driven build variation | Boon choice alone does not define Project Rogue's respec and Mastery structure | Coordinated changes to weapons, attributes, boons, and family progression |
| *Salt and Sanctuary* [3] | Equipment customization, combat, platforming, and exploration | Uses an interconnected campaign rather than a branching run graph | Run-local progression through replaceable weapons and handcrafted rooms |
| *Slay the Spire* [4] | Route choice, reward evaluation, and build-dependent decisions | Card combat does not test movement or action readability | Strategic route/reward decisions executed through real-time action gameplay |

Together, these works show that equipment variety, temporary build modifiers, progression systems, and route choice are established design approaches. Project Rogue investigates their combination. For example, a useful Wand drop could encourage a Knight to reconsider attributes and seek a respec opportunity, causing a combat reward to influence the next build and route decision. Whether players understand and value these interactions remains a question for prototyping and playtesting.

### 1.2 Problem Statements

P1. Build variety in roguelites can collapse when class choice locks players into a narrow set of options or when a few weapon builds dominate, which weakens replayability.  
P2. Fully random level generation tends to lose the quality of designed encounters, while fully authored levels lose variety; a run needs structured randomness that preserves both.  
P3. Weapon progression that relies on a single mechanism becomes predictable, so progression needs several interacting layers that remain understandable and balanceable.

| Problem | Addressed by |
|---|---|
| P1 Build variety and class lock-in | Goal 1 - Flexible character progression [[epic:#29]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/29); Goal 2 - Action gameplay [[epic:#30]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/30) |
| P2 Structured randomness versus authored quality | Goal 3 - Replayable run structure [[epic:#31]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/31) |
| P3 Predictable weapon progression | Goal 1 - Flexible character progression [[epic:#29]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/29); Goal 2 - Action gameplay [[epic:#30]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/30) |

## 2. Goals and Objectives

**Goal 1: Flexible character progression** [[epic:#29]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/29)

Objective 1.1: Classes - Implement at least three starting classes with distinct starting attribute and resource profiles and one class-specific traversal or utility capability each, while allowing every class to equip any weapon family. [[story:#32]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/32)

Objective 1.2: Attributes/resources/respec - Implement five primary attributes (Vigor, Strength, Dexterity, Mind, and Constitution), Health, Stamina, and Mana resources, run-local leveling that awards three Attribute Points per level, and a respec process that returns and allows reassignment of invested Attribute Points. [[story:#33]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/33)

Objective 1.3: Weapons/Mastery/affixes/skills - Implement a weapon progression system that supports one active weapon at a time, weapon replacement during a run, S/A/B/C/D/E attribute scaling, weapon-family Mastery retained across same-family weapon replacements, randomized affixes, and up to three equipped active weapon skills. [[story:#34]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/34)

Objective 1.4: Boons/status/build interactions - Implement a shared boon, effect, and status system that can modify attacks, resources, and status effects, demonstrate at least four distinct build interactions, and track effect sources and proc depth to prevent uncontrolled recursive effect loops. [[story:#35]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/35)

**Goal 2: Action gameplay** [[epic:#30]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/30)

Objective 2.1: Movement/traversal - Implement horizontal movement, jumping, gravity and ground detection, and class-specific traversal utilities, and demonstrate these mechanics in at least one handcrafted traversal room that the player can complete from entrance to exit. [[story:#36]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/36)

Objective 2.2: Combat/damage/abilities - Implement a shared combat pipeline in which basic attacks and active abilities apply damage scaling and resource costs, allowing the player to damage and defeat a target using at least one basic attack and one active ability. [[story:#37]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/37)

Objective 2.3: Enemies/encounters - Implement at least three enemy encounter configurations in which enemies can engage the player, attack through the shared combat systems, take damage, die, and trigger encounter completion and rewards. [[story:#38]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/38)

**Goal 3: Replayable run structure** [[epic:#31]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/31)

Objective 3.1: Branching three-Act map + handcrafted rooms - Implement a branching three-Act route graph with at least two route choices in each Act, where selected nodes load handcrafted rooms and progression moves forward without fast-travel backtracking. [[story:#39]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/39)

Objective 3.2: Node/reward/run progression - Implement at least four node or reward types and run-local tracking for Gold, XP and Attribute Points, and Mastery, with completed nodes granting rewards that can affect later build or route decisions. [[story:#40]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/40)

Objective 3.3: Playtest build variety/decision-making - Conduct at least five playtest sessions that record class, weapon, route, and build choices, then summarize whether testers produced distinct builds and changed decisions in response to rewards or route options. [[story:#41]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/41)

## 3. Proposed Approaches

Project Rogue uses starting classes to establish identity without making class choice a permanent equipment restriction. Knight, Mage, and Thief begin with different attribute and Health/Stamina/Mana profiles and each has a distinct traversal utility. The player can nevertheless equip any supported weapon family. This design was selected over hard class-weapon restrictions because the project specifically aims to test whether players can redirect a build when a useful weapon, reward, or route opportunity appears later in a run.

Character development is divided into interacting but separable systems. The five primary attributes—Vigor, Strength, Dexterity, Mind, and Constitution—provide one progression layer. Weapons provide another through S/A/B/C/D/E attribute scaling, randomized affixes, up to three active weapon skills, and weapon-family Mastery that persists when the player replaces a weapon with another weapon from the same family. Boons, effects, and statuses provide temporary build modifiers that can alter attacks, resources, or status behavior. Separating these systems allows a starting class to influence the opening of a run while leaving room for later adaptation.

To combine replayability with deliberate encounter design, Project Rogue uses a branching run structure connected to handcrafted rooms. Fully procedural terrain could provide more layouts, but it would make platforming quality and encounter pacing harder to control. A completely fixed level sequence would preserve authored spaces but provide fewer strategic route decisions. The selected approach therefore varies the route graph, node selection, encounters, and rewards while preserving individually designed rooms. The long-term structure is divided into three Acts with at least two route choices per Act and forward progression rather than unrestricted fast travel.

Movement and combat use shared systems so that class utilities, weapons, enemies, and rewards can interact consistently. Movement provides horizontal control, jumping, gravity, ground detection, and class-specific traversal. The combat pipeline checks cooldowns and resource costs before applying scaled damage through shared resolution logic. Enemies use the same combat assumptions so that encounter behavior can be verified independently of individual content. Boon and status processing tracks effect sources and proc depth so that interactions can be extended without allowing uncontrolled recursive trigger loops.

Development follows an incremental integration strategy. Individual systems are first implemented and verified in isolation, then connected in playable scenes and the menu-enabled prototype. This reduces the risk of debugging several new systems simultaneously and creates repeatable evidence for each objective. The current prototype already integrates starting classes, attributes/resources, weapons, movement, combat, boons/effects, run-local rewards, handcrafted room work, and menu flow; the complete three-Act route structure and full encounter set remain unfinished.

Evaluation will combine repeatable technical checks with human playtesting. At least five playtest sessions will record starting class, weapon choices and replacements, route choices, major build decisions, and changes made in response to rewards or route opportunities. The team will compare these records to determine whether testers create distinct builds and whether the systems encourage adaptation. Because the study is small, its conclusions will be limited to the tested prototype rather than treated as proof of long-term balance or replayability.

## 4. Required Environment, Resources, and Planned Activities

### Development environment and resources

Project Rogue is implemented in C# with Unity 6000.3.25f1. The shared project is stored in `prototype/ProjectRogue/` and uses Unity's Universal 2D foundation, Universal Render Pipeline, Input System, and 2D physics. Scenes, scripts, prefabs, project settings, and Unity `.meta` files are versioned in Git, while generated caches such as `Library` and `Temp` are excluded. The target deliverable is a downloadable Windows game.

Development requires computers capable of running the selected Unity Editor, a C# editor, Git, and a Windows environment for standalone-build testing. The team also needs skills in C# scripting, 2D collision and physics, input handling, scene and prefab composition, UI development, balancing, test design, and technical documentation. Content resources include sprites, room layouts, animation, audio, and UI assets. Placeholder content may be used during prototyping, with licensing and attribution retained for any third-party assets distributed with the project. The current design does not require a server or DBMS.

GitHub hosts the source repository, issues, pull requests, and sprint planning. The [development plan](../docs/development-plan.md) records team responsibilities, and the [Git workflow](../docs/git-workflow.md) defines feature work into `develop` and reviewed releases into `main`. Pull requests identify the linked issue, verification evidence, and AI assistance and are reviewed by a teammate other than the author. The repository harness checks documentation and repository consistency. Because the current CI does not compile or playtest Unity, Editor verification and Windows build testing are recorded separately.

### Proposed system structure

Figure 1 summarizes the gameplay responsibilities in the current Project Rogue design. Movement and combat form the real-time gameplay foundation. Starting classes, attributes, weapons, Mastery, boons, and rewards determine the player's current build. Enemy encounters and handcrafted rooms consume those systems, while route and reward decisions feed back into later progression. Some connections are already represented in the prototype, while the complete three-Act run remains future integration work.

![Proposed gameplay architecture with existing foundations and planned integrations](../docs/design/diagrams/gameplay-architecture.png)

*Figure 1 — Proposed gameplay architecture. Dashed elements identify planned systems or integrations.*

Figure 2 places the intended Windows game in context. The player supplies input and receives audiovisual feedback from a local application. The team produces builds and content through the repository and uses recorded playtest observations to guide revisions. GitHub supports development and review; gameplay itself does not require a live GitHub connection.

![System context for the Windows game, player, build process, and playtest feedback](../docs/design/diagrams/system-context.png)

*Figure 2 — Intended system context for the downloadable Windows game and its evaluation.*

The [system overview](../docs/design/system-overview.md) contains the editable diagram sources, exported views, supporting evidence, and known limitations. Detailed save-file design, controller support, final packaging, final balance values, and some later integration interfaces remain open design work.

### Current prototype and menu flow

The current prototype provides a title screen, playable arena, pause flow, settings/controls view, quit confirmation, death screen, and room-completion screen. From the title screen, selecting **Start game** loads a playable arena. The player can move, jump, use the selected class traversal utility, perform a basic attack, and use an active ability while fighting prototype enemies. Escape pauses the game. Death or room completion opens a result screen from which the player can retry or return to the title screen. [[task:#79]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/79)

A persistent menu controller manages the title, pause, settings/controls, quit-confirmation, death, and completion panels. Pausing sets Unity's time scale to zero and blocks gameplay input so enemy movement, projectiles, regeneration, and player actions do not continue behind the menu. Retrying reloads the arena to begin a fresh attempt rather than preserving actors, resources, or cooldowns from the previous run.

The [prototype guide](../prototype/README.md) documents scenes, controls, and repeatable verification. The [menu verification report](../docs/testing/ui-menu-flow.md) records the tested menu flow and its limitations. The team ran 36 menu-flow checks in the Unity Editor, and the Windows x64 build launched successfully. Hands-on verification of all standalone menu interactions remains separate from the automated Editor checks. [[task:#79]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/79) [[task:#86]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/86)

![Project Rogue title screen with Start game, Settings, and Quit](../docs/testing/ui-menu-title.png)

*Figure 3 — Title screen for the current single-arena prototype. Start game loads the playable arena.*

### Specification and design document index

The project separates measurable requirements from implementation details. The Goal 1 specification, [`docs/specs/goal1-flexible-player-progression.md`](../docs/specs/goal1-flexible-player-progression.md), defines starting classes, attributes/resources, leveling and respec, weapon progression, Mastery, affixes, active skills, boons, effects, and statuses. It serves Objectives 1.1–1.4 and addresses P1 and P3. [[task:#29]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/29)

The Goal 2 specification, [`docs/specs/goal-2-action-gameplay-spec.md`](../docs/specs/goal-2-action-gameplay-spec.md), defines movement and traversal, the shared combat pipeline, and enemy encounter requirements. It serves Objectives 2.1–2.3 and addresses P1 and P3. [[task:#30]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/30)

The Goal 3 specification, [`docs/specs/replayable-run-structure.md`](../docs/specs/replayable-run-structure.md), defines the three-Act route graph, node and reward progression, run-local tracking, and the build-variety playtest study. It serves Objectives 3.1–3.3 and addresses P2. [[task:#31]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/31)

Supporting design and testing documents include the [starting playable class diagram](../docs/design/combat-class-diagram.md), the [playtest protocol](../docs/testing/playtest-protocol.md), the [prototype guide](../prototype/README.md), the [system overview](../docs/design/system-overview.md), and sprint-review records. The playtest protocol defines readiness requirements, consistent instructions, a session-recording format, follow-up questions, and an analysis plan for Objective 3.3. [[task:#48]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/48) [[task:#60]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/60)

### Objective implementation summary

Objective 1.1 defines Knight, Mage, and Thief as the three starting classes. Each class has a distinct starting attribute/resource profile and class-specific traversal capability, while equipment remains unrestricted by class. [[story:#32]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/32)

Objective 1.2 defines Vigor, Strength, Dexterity, Mind, and Constitution together with Health, Stamina, and Mana. Run-local leveling awards three Attribute Points per level, and respec returns invested Attribute Points for reassignment. [[story:#33]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/33)

Objective 1.3 defines one active weapon at a time, replaceable weapons, S/A/B/C/D/E scaling grades, family-based Mastery retained across same-family replacements, randomized affixes, and up to three equipped active weapon skills. [[story:#34]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/34)

Objective 1.4 defines shared boons, effects, and statuses that can modify attacks, resources, and status behavior. The system demonstrates multiple build interactions and tracks source/proc depth to prevent uncontrolled recursive triggers. [[story:#35]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/35)

Objective 2.1 defines horizontal movement, jumping, gravity, ground detection, and class-specific traversal utilities. Completion is demonstrated in a handcrafted traversal room from entrance to exit. [[story:#36]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/36)

Objective 2.2 defines the shared combat pipeline: attacks check cooldowns, spend resources, apply scaling, resolve damage, and hit valid targets. A player can defeat a target with both a basic attack and an active ability. [[story:#37]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/37)

Objective 2.3 expands the shared combat foundation into enemy encounter configurations in which enemies engage the player, attack, take damage, die, and trigger encounter completion and rewards. [[story:#38]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/38)

Objective 3.1 defines a three-Act branching route graph with at least two route choices per Act. Selected nodes load handcrafted rooms, and completed rooms advance the run without fast-travel backtracking. [[story:#39]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/39)

Objective 3.2 defines at least four node/reward types and run-local tracking for Gold, XP, Attribute Points, and Mastery. Completing nodes grants rewards that can affect later build or route decisions. [[story:#40]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/40)

Objective 3.3 is the build-variety playtest study. At least five sessions will record starting class, weapon choices/replacements, route choices, major build decisions, and adaptations made in response to rewards or route options. [[story:#41]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/41) [[task:#48]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/48)

### Planned activities and Preview status

The table below summarizes the objective-level work at the November 29 Preview. “Completed” means the linked GitHub objective is closed as completed; “Open” means additional acceptance criteria remain.

| Goal | Issue | Planned activity | Preview status |
|---|---|---|---|
| Goal 1 | [#32](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/32) | Starting classes, distinct profiles, traversal utilities, unrestricted weapon families | **Completed** |
| Goal 1 | [#33](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/33) | Five attributes, Health/Stamina/Mana, leveling, Attribute Points, respec | **Completed** |
| Goal 1 | [#34](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/34) | Weapon replacement, scaling grades, Mastery, affixes, active skills | **Completed** |
| Goal 1 | [#35](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/35) | Boons, effects, statuses, build interactions, controlled proc behavior | **Completed** |
| Goal 2 | [#36](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/36) | Movement, traversal utilities, handcrafted traversal room | **Completed** |
| Goal 2 | [#37](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/37) | Shared combat, ability costs, damage scaling, target defeat | **Completed** |
| Goal 2 | [#38](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/38) | Three enemy encounter configurations with completion and rewards | **Open** |
| Goal 3 | [#39](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/39) | Three-Act branching routes and handcrafted-room progression | **Open** |
| Goal 3 | [#40](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/40) | Node/reward types and run-local Gold, XP/AP, and Mastery tracking | **Completed** |
| Goal 3 | [#41](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/41) | Five-session playtest study and build-variety analysis | **Open — Sprint 4** |

The remaining CPSC 490 work therefore focuses on completing the open encounter, route, and playtest objectives, integrating those systems with the menu-enabled prototype, and preparing a stable Preview build and documentation baseline for CPSC 491.

## 5. Project Outcomes

The current Project Rogue prototype establishes an integrated foundation for the major systems proposed in this project. Development on `develop` includes starting classes, character attributes and resources, weapon progression, combat and traversal mechanics, boons/effects, handcrafted room work, run-local rewards, and the prototype menu flow. These systems are prototype implementations rather than final game content, but together they provide a playable basis for evaluating how character-building decisions, action gameplay, and room progression can interact.

The starting-class system provides Knight, Mage, and Thief profiles with different starting attributes and Health, Stamina, and Mana values. Each class also has a distinct traversal utility while remaining able to use every supported weapon family. Run-local progression builds on these profiles through Attribute Point investment, weapon-family Mastery, replaceable weapons, affixes, active skills, boons, and other rewards. The intent is that starting class influences the beginning of a build without permanently determining the player's later equipment or decisions.

The prototype's movement and combat foundations support horizontal movement, jumping, class traversal utilities, basic attacks, active abilities, resource costs, damage scaling, and target defeat. Shared boon/effect logic and run-reward work extend those foundations so that later systems can modify combat and progression consistently. Handcrafted rooms and menu flow provide a framework for presenting these systems as a playable experience rather than as isolated scripts or test scenes.

To launch the current demonstration from the repository, update to the current `develop` branch, add `prototype/ProjectRogue` to Unity Hub, and open the project with Unity 6000.3.25f1. Open `Assets/Scenes/TitleScreen.unity`, enter Play mode, and select **Start game**. In the playable arena, the player can move with A/D or the arrow keys, jump with Space, use the class traversal action with Left Shift, use the basic attack with J, and use the active ability with K. Escape opens the pause menu. The title, pause, settings/controls, quit-confirmation, death, and completion screens demonstrate the current UI flow, and retrying begins a fresh attempt.

Separate verification tools and development scenes provide evidence for systems that extend beyond the single arena presentation. Class verification checks the three starting profiles and unrestricted weapon-family compatibility. Movement verification checks class traversal behavior. Progression, combat, boon/effect, and room checks exercise their corresponding systems. These checks supplement manual gameplay testing and Windows build testing; they do not establish final balance, final content volume, or completion of the full three-Act run.

The most important remaining prototype gaps are the full Objective 2.3 encounter set, the complete Objective 3.1 three-Act branching route graph, and the Objective 3.3 playtest study. Completing those items will allow the team to evaluate the project's central question more directly: whether players create distinct builds and change their decisions in response to weapons, rewards, and route opportunities.

The intended final outcome remains a downloadable Windows version of Project Rogue accompanied by source code, build and run instructions, controls and gameplay documentation, design and specification documents, test evidence, and the completed project report. Final conclusions will distinguish observed playtest results from design intentions and will document limitations instead of treating the prototype itself as proof of long-term replayability or balance.

## 6. Project Timeline

CPSC 491 will focus on converting the CPSC 490 prototype into a cohesive, testable game build and completing the evaluation required by the project goals. The estimates below are team-hours rather than individual assignments; actual distribution will depend on the remaining defects, content workload, and results of playtesting.

| CPSC 491 period | Primary work | Milestone / evidence | Estimated team-hours |
|---|---|---|---:|
| Weeks 1–2 | Stabilize the integrated baseline; finish remaining encounter and route acceptance criteria from Objectives 2.3 and 3.1 | Clean integrated build; open objective gaps either completed or explicitly re-scoped | 50 |
| Weeks 3–4 | Expand handcrafted combat/traversal rooms and connect them through the three-Act route structure | Playable multi-room run with at least two route choices per Act | 45 |
| Weeks 5–6 | Integrate encounter variety, node rewards, Gold/XP/AP/Mastery progression, and route consequences | Rewards and encounters affect later build/route decisions | 40 |
| Weeks 7–8 | Tune classes, weapons, affixes, boons, resources, and UI readability | Balance pass with documented test cases and no blocking integration defects | 35 |
| Weeks 9–10 | Conduct the Objective 3.3 playtest study | At least five recorded sessions with class, weapon, route, and build decisions | 30 |
| Weeks 11–12 | Analyze playtest results and revise unclear, dominant, or underused systems | Playtest summary plus targeted gameplay revisions | 40 |
| Weeks 13–14 | Windows build hardening, controller/input review, performance checks, packaging, and regression testing | Candidate Windows release build and regression evidence | 30 |
| Week 15 | Final demonstration, final report, documentation cleanup, and release archive | Submission-ready game build, repository, and final project report | 25 |

**Estimated CPSC 491 effort: 295 team-hours.**

Major checkpoints will be reviewed against the measurable objectives in §2 rather than only against feature count. If playtesting shows that an interaction is confusing or that a build path dominates the available choices, the schedule reserves iteration time before final packaging so that the team can revise the system and document the effect of the change.

## 7. AI Usage

### Overall Summary

The team used Codex, ChatGPT, and Claude during development and documentation. AI assistance was used for code scaffolding, debugging, verification tooling, documentation and diagram drafting, Git workflow support, and pull-request descriptions. Pull requests that did not disclose AI use are not represented below. Based on contributor disclosures, the team estimates that approximately one-third of the Unity prototype code, proposal, design material, and diagrams received some form of AI assistance. This estimate is approximate because assistance ranged from small wording changes to implementation scaffolding.

AI-generated material was treated as draft input rather than automatically accepted output. Contributors reviewed AI-assisted changes, tested code in Unity where applicable, checked documentation against the repository and issue criteria, and remained responsible for the final submitted work.

### UI prototype — task #79

Codex assisted with implementation code, documentation, and verification tooling for the menu and arena flow. The author supplied the design direction, reviewed the implementation, and checked the resulting behavior. Automated Editor verification and a Windows build are recorded in the [menu verification report](../docs/testing/ui-menu-flow.md). Human gameplay acceptance and teammate review are recorded separately.

### Proposal §4 menu write-up — task #86

ChatGPT was used to prepare the pull-request description. The §4 write-up and Figure 3 were produced without AI assistance according to the contributor disclosure.

### Shared movement and traversal room — task #36

Codex assisted with movement implementation, scene and asset setup, verification tools, and the pull-request description. A teammate reviewed the work. The traversal-room verification and Unity Play Mode checks were used to validate movement behavior.

### Combat pipeline — task #37

Claude assisted with the skeleton of several combat files and initial ability values. The author completed and revised the implementation, then tested damage, resource costs, cooldowns, attribute scaling, resource depletion behavior, and enemy defeat in Unity Play Mode.

### Attributes, resources, and respec — task #33

ChatGPT assisted with `AttributeSet`, `PlayerProgression`, Health and resource configuration methods, the Objective 1.2 verification script, and test procedures. The author manually tested leveling, Attribute Point investment, respec, combat compatibility, and resource behavior.

### Starting classes and class traversal — task #32

ChatGPT assisted with class architecture, implementation scaffolding, editor setup utilities, verification code, UI integration, and the traversal refactor. The author compiled and ran the project and manually tested all three classes and their traversal abilities in Unity Play Mode.

### Boons, status effects, and build interactions — task #35

Claude drafted portions of the effect implementation. The author debugged and revised the code and integrated it with the existing combat files. Unity Play Mode checks covered baseline damage, critical-damage and resource-cost boons, Burn behavior, and proc-depth limits. Dodging remained untested in the cited task evidence.

### Node rewards and run progression — task #40

Claude assisted with draft scripts in `Assets/Scripts/Run/` and compilation debugging. The author integrated the scripts with the combat foundation, resolved remaining compile errors, and built the test room manually. Testing confirmed XP and Gold rewards and the prototype debug choice flow.

### Run, room, and reward flow diagram — task #58

Claude drafted the first version of the flow chart. The author revised the final diagram and wrote the accompanying Markdown documentation. Repository documentation checks were used to validate the files.

### Proposal sections 3–5 — task #49

Codex assisted with drafting, architecture and system-context diagrams, activity-table organization, and repository verification. The proposal requirements and activity assignments were reviewed by another teammate.

### Playtest procedure — task #48

Codex drafted the playtest document and related proposal update. The team reviewed the resulting document before merge.

### Problem statements (§1.2) — task #6

Codex produced the first draft of the problem statements and the problem-to-goal mapping table. The author revised the prose and the section received peer review before merge.

### Cover page and Introduction (§1)

ChatGPT assisted with an initial outline, draft wording, and organization feedback. The author revised the Introduction, checked it against the Project Rogue design, and verified the team/project information and proposal structure.

### Goal 1 specification

ChatGPT assisted with the first draft and organization of the Goal 1 specification, including requirement wording, tables, acceptance criteria, and open questions. The author compared the specification against the approved Goal 1 objectives and linked issues and ran the repository checks.

### UI screens documentation — task #76

Claude assisted with Markdown formatting in `docs/design/ui-screens.md`. The contributor disclosure reports no AI assistance for the UI screen images themselves. The author previewed the document and confirmed that all eleven images rendered.

### Goals and objectives (§2) — task #28

AI assistance was used during drafting and review of the measurable goals and objectives. The final objective wording was checked against the linked GitHub epics and stories and retained as the project's requirements baseline.

## 8. References

[1] Motion Twin. “Dead Cells.” Official game website. https://dead-cells.com/. Accessed October 2, 2026.

[2] Supergiant Games. “Hades.” Developer-published game description on Steam, “About This Game.” https://store.steampowered.com/app/1145360/Hades/. Accessed October 2, 2026.

[3] Ska Studios. “Salt and Sanctuary.” Official game website. https://ska-studios.com/games/salt-and-sanctuary/. Accessed October 2, 2026.

[4] Mega Crit. “Slay the Spire.” Developer-published game description on Steam, “About This Game.” https://store.steampowered.com/app/646570/Slay_the_Spire/. Accessed October 2, 2026.
