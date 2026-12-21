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
| P1 Build variety and class lock-in | Goal 1 - Flexible character progression; Goal 2 - Action gameplay |
| P2 Structured randomness versus authored quality | Goal 3 - Replayable run structure |
| P3 Predictable weapon progression | Goal 1 - Flexible character progression; Goal 2 - Action gameplay |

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

The project separates measurable requirements from implementation details. The Goal 1 specification, [`docs/specs/goal1-flexible-player-progression.md`](../docs/specs/goal1-flexible-player-progression.md), defines starting classes, attributes/resources, leveling and respec, weapon progression, Mastery, affixes, active skills, boons, effects, and statuses. It serves Objectives 1.1–1.4 and addresses P1 and P3. [[task:#53]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/53)

The Goal 2 specification, [`docs/specs/goal-2-action-gameplay-spec.md`](../docs/specs/goal-2-action-gameplay-spec.md), defines movement and traversal, the shared combat pipeline, and enemy encounter requirements. It serves Objectives 2.1–2.3 and addresses P1 and P3. [[task:#65]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/65)

The Goal 3 specification, [`docs/specs/replayable-run-structure.md`](../docs/specs/replayable-run-structure.md), defines the three-Act route graph, node and reward progression, run-local tracking, and the build-variety playtest study. It serves Objectives 3.1–3.3 and addresses P2. [[task:#61]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/61)

Supporting design and testing documents include the [starting playable class diagram](../docs/design/combat-class-diagram.md), the [playtest protocol](../docs/testing/playtest-protocol.md), the [prototype guide](../prototype/README.md), the [system overview](../docs/design/system-overview.md), and sprint-review records. The playtest protocol defines readiness requirements, consistent instructions, a session-recording format, follow-up questions, and an analysis plan for Objective 3.3. [[task:#48]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/48) [[task:#60]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/60)

### Objective implementation summary

Objective 1.1 defines Knight, Mage, and Thief as the three starting classes. Each class has a distinct starting attribute/resource profile and class-specific traversal capability, while equipment remains unrestricted by class.

Objective 1.2 defines Vigor, Strength, Dexterity, Mind, and Constitution together with Health, Stamina, and Mana. Run-local leveling awards three Attribute Points per level, and respec returns invested Attribute Points for reassignment.


### Weapon progression (Objective 1.3)
 
 Objective 1.3 defines one active weapon at a time, replaceable weapons, S/A/B/C/D/E scaling grades, family-based Mastery retained across same-family replacements, randomized affixes, and up to three equipped active weapon skills.

#### Purpose and approach
 
Weapon progression is the part of the build system that makes a new weapon a decision and not only a larger number. The implementation,and is in `prototype/ProjectRogue/Assets/Scripts/Weapons/`. It supports one active weapon at a time, replacement during a run, S to E attribute scaling grades, weapon-family Mastery that is retained across replacements within a family, randomized affixes, and up to three equipped active skills. It builds on the combat module and adds nothing to it except an interface implementation.

#### Data model
 
![Figure 6: Data model of the weapon system](../proposal/Images/fig6.png)
 
*Figure 6. Weapon system data model. Green classes are new in this objective.*
 
Figure 6 shows the central design decision, which is the separation of a weapon's permanent definition from an individual copy of it. `WeaponData` is a data asset that records the weapon's family, base damage, a scaling grade for each attribute that matters, its basic attack, the skills its family can use, and a pool of possible affixes. `WeaponInstance` is a plain object created from a definition, and it rolls its own affixes at creation. The separation is needed because an asset is shared: if random affixes were stored on the asset, every copy of a sword would change together. With instances, two copies of the same sword can differ, which is what makes drops interesting.
 
`EquipmentManager` holds exactly one `WeaponInstance` and three skill slots, and it implements the `IWeaponSource` interface that `PlayerCombat` already knows how to use. `MasteryTracker` is separate from the equipment on purpose, because Mastery must outlive any one weapon.
 
#### Scaling grades
 
Each weapon assigns a grade from S to E to each attribute that affects it. A grade is worth a number of damage points per attribute point, so the same attributes produce different damage on different weapons.
 
| Grade | S | A | B | C | D | E |
|---|---|---|---|---|---|---|
| Damage per attribute point | 1.0 | 0.8 | 0.6 | 0.4 | 0.25 | 0.1 |
 
The multipliers are placeholders to be tuned in playtesting; they step down evenly and stay above zero so that even a poor grade still contributes. The four test weapons demonstrate the range (attributes all 5, no affixes).
 
| Weapon | Family | Base | Scaling | Scaled base |
|---|---|---|---|---|
| ShortSword | Sword | 10 | Strength A, Dexterity C | 10 + 5×0.8 + 5×0.4 = 16 |
| RustySword | Sword | 10 | Strength E, Dexterity E | 10 + 5×0.1 + 5×0.1 = 11 |
| HuntingBow | Bow | 9 | Dexterity A, Strength D | 9 + 5×0.8 + 5×0.25 = 14.25 |
| ApprenticeWand | Wand | 8 | Mind S, Dexterity E | 8 + 5×1.0 + 5×0.1 = 13.5 |
 
Raising Strength from 5 to 15 increases the ShortSword's scaled base from 16 to 24, a gain of 8, because its Strength grade is A, but increases the RustySword's from 11 to 12, a gain of 1, because its grade is E. This difference is how the system rewards investing in the attribute a weapon values.
 
#### Randomized affixes
 
An affix is a data asset with a stat type, flat damage or percent damage, and a minimum and maximum. Four test affixes are defined: Sharpened (flat, 2 to 6), Keen (flat, 1 to 3), Fierce (percent, 5 to 15), and Brutal (percent, 10 to 25). When a weapon instance is created it chooses a random number of affixes between its configured minimum and maximum, here one to three, limited by the size of the pool. It draws them from a copy of the pool and removes each one it picks, so a weapon never rolls the same affix twice, and it draws each affix's value uniformly between that affix's minimum and maximum. The pool needs more than three entries or every roll would look alike, and having both flat and percent types demonstrates both ways an affix can change damage. Only these two types exist because they are the only ones that currently have an effect.

#### How damage is composed
 
![Figure 7: How weapon damage and ability damage are combined](../proposal/Images/fig7.png)
 
*Figure 7. Damage composition from weapon base to final damage.*
 
Figure 7 shows how the weapon's contribution joins the combat pipeline. The weapon computes its own damage, its scaled base plus flat affixes, multiplied by one plus the sum of percent affixes divided by one hundred, and returns it through `IWeaponSource`. `CombatResolver.ComputeDamage` then treats that value as the base damage of the attack, so the ability's own scaling and multiplier apply on top. For example, a ShortSword with a rolled Sharpened +4 and Fierce +9% has weapon damage (16 + 4) × 1.09 = 21.8, and a SwordSlash with Strength scaling of 0.5 then deals (21.8 + 2.5) × 1 = 24.3. One consequence is that an attribute can count twice, once through the weapon's grade and once through the ability's own scaling. This has not been decided as intended, and the ability scaling can be set to zero if the team wants weapons to be the only source.

#### Equipment, skills, and Mastery
 
![Figure 8: Equipping a weapon and preserving skill loadouts and Mastery](../proposal/Images/fig8.png)
 
*Figure 8. What happens when the active weapon is replaced.*
 
Figure 8 shows what the equipment manager does when a weapon is replaced. It first saves the current three skill slots under the previous weapon's family, sets the new weapon as current, and then restores the loadout saved for the new weapon's family, or starts with three empty slots if none exists. This means a player can switch to a bow and back to a sword without losing the sword's skills. A skill can only be placed in a slot if it belongs to the current weapon's skill list, and a slot index outside the three available is rejected.
 
Mastery is stored per weapon family on the player and not on the weapon, and it is not touched when a weapon is replaced. That is what satisfies the requirement that Mastery be retained across replacements within the same family while a different family keeps its own separate progress. Mastery is earned by landing hits: the tracker listens to the combat module's `DamageResolved` event, ignores hits not dealt by the player, and adds experience to the family of the equipped weapon, five per hit with one hundred needed per level, both placeholders. This means the weapon system uses combat only through its public event, with no change to the combat code.
 
#### Design decisions and rejected alternatives
 
| Decision | Alternative considered | Reason for the choice |
|---|---|---|
| Separate definition and instance | Storing rolls on the shared asset | Copies of one weapon must be able to differ |
| Mastery per family on the player | Mastery stored on each weapon | Required for Mastery to survive replacement in the same family |
| Arrays of attribute and grade pairs | A dictionary of attribute to grade | Unity cannot show or save dictionaries in the Inspector |
| Mastery from landed hits | Mastery from enemy kills | Works before enemies exist and reads the combat event directly |
| Skill loadout saved per family | One shared set of three slots | Switching weapons does not destroy a player's choices |
| Only flat and percent affix types | Also an attack-speed affix | An affix with no effect would be misleading, so it was removed |
 
#### Verification
 
Each acceptance criterion was checked in a test scene using a helper script that swaps weapons with a key and reports the equipped weapon, scaled damage, affixes, skill slots, and Mastery level in the Console. [Replace the Observed column with your recorded results.]
 
| Criterion | Method | Expected |
|---|---|---|
| One active weapon at a time | Swap weapons and read the equipped weapon | Exactly one weapon equipped, and damage matches it |
| Replacement during a run | Swap several times in play mode | New weapon takes effect with no restart |
| S to E scaling | Compare scaled base values and change Strength | ShortSword rises by 8, RustySword by 1 |
| Mastery kept within a family | Hit 20 times, then swap sword to sword | Level 1 after 20 hits and still 1 afterwards |
| Mastery separate across families | Swap to the bow and wand | Their levels are 0 | [result] |
| Randomized affixes | Roll five copies of one weapon | Different affixes and values, inside their ranges, no repeats |
| Three skill slots | Fill slots and press 1, 2, 3 | Three different skills fire through the combat pipeline |
| Fourth slot rejected | Try to set a fourth slot | Returns false |
| Other family's skill rejected | Try a bow skill while holding a sword | Returns false |
| Loadout kept per family | Swap to the bow and back | Sword skills are restored |
 
The main limitations are the double scaling described above, placeholder numbers for grades, Mastery thresholds, and affix ranges, and Mastery that unlocks nothing yet.


### Boons, effects, and statuses (Objective 1.4)

 Objective 1.4 defines shared boons, effects, and statuses that can modify attacks, resources, and status behavior. The system demonstrates multiple build interactions and tracks source/proc depth to prevent uncontrolled recursive triggers.

#### Purpose and approach

Boons are temporary build modifiers that a player can obtain during a run. A boon can change a status and responds to events that occur during combat. Each boon is a data asset that defines its stat modifiers and triggers. Since they can trigger other effects, every attack on a target will carry an `EffectContext` that tracks the proc depth and prevents it from infinitely looping. Statuses are a shared system that boons, weapons, and enemies will use to cast a lasting effect onto a target. 

#### Data model
![Figure 9: Data model of the boon, effect, and status system](../proposal/Images/fig9.png)

*Figure 9. Boon, effect, and status data model. Green classes are new in this objective, blue classes are shared contracts, and grey classes belong to the combat module.*

Figure 9 shows the three types of assets and components of the prototype that use them. A `BoonDefinition` has stat modifiers and triggers. A `BoonTrigger` will wait for a combat event then names the effect that gets applied. The asset `EffectDefinition` has a single method `Execute`. Two effects have been implemented and adding a new effect only requires adding one subclass before any boon can use it. `ExplosionEffect` applies damage to every target within a radius and `ApplyStatusEffect` will apply a status to a target.

A `StatusDefinition` defines a status, its stacks, duration, and damage per tick. It can apply modifiers on the entity affected by the status. A status may define a threshold payoff such as Chill triggering a Freeze effect after reaching a certain amount of stacks. A `StatusController` is attached to any entity that can be affected by a status and keeps one `StatusInstance` for each active status and tracks who applied it.  

`BoonController` is attached to the player next to `CombatStats`. When a boon is added, its modifiers are added to CombatStats and tagged with the boon as their source. Removing the boon from the entity removes only these modifiers. Statuses use the same method to remove modifiers when the duration expires.

#### Combat stats and modifiers

`CombatStats` holds the combat numbers that the boons change. Critical chance starts at 0.05 and the multiplier starts at 1.5. The resource cost multiplier starts at 1. Each stat is evaluated as:
 
final value = (base + sum of flat modifiers) × (1 + sum of percent add modifiers) × product of (1 + each percent multiply modifier)
 
Each modifier is one of three types that gets applied in a fixed order. Flat bonuses are added to the base first. PercentAdd bonuses are summed before they are applied to ensure growth at a slower rate. Bonus stats including critical chance are considered flat modifiers. For example, a boon that states critical chance +1 will increase the chance from 0.05 to 1.05.

#### How one attack passes through the system

![Figure 10: How attacks pass through boons and where the proc-depth limit stops a chain](../proposal/Images/fig10.png)

*Figure 10. One attack passes through the boon system. Each effect a boon triggers gets a child context one level deeper and no boon may trigger at proc depth 3.*

Figure 10 follows a single sword attack moving through the boon system. `PlayerCombat` starts at a depth of 0. Before applying any damage, the resolver raises a `PreDamage` event and the `BoonController` listens for this event. It then applies conditional damage bonuses before the resolver applies critical hits and calculates the total damage. Finally, it raises result events such as Crit, Hit, and Kill. 

For every event, `BoonController.Fire` will find the boons that respond to it. Before executing an effect it makes a child context on a level deeper than the current hit and adds the boon to the chain. Any damage dealt by the effect will inherit this child context and also become one level deeper. With logging enabled, the chain will print the boon names and the depth. 

Two rules in `EffectContext` keep the the chains in check. The `MaxProcDepth` is 3 and `Fire` will not trigger a boon from a context at this depth. Since player actions start at a depth of 0, a single attack can trigger up to three effects. Damage can still be dealt at depth 3 but will not trigger any further effects. Each context also carries flags that determine what it can trigger. A child will recieve default flags based on its source. Permissions control which interactions are allowed while the maximum depth will guarantee that every chain will eventually end.

#### Statuses

Statuses are applied onto a target and its stacks can increase to the maximum threshold before the duration resets. The controller records the applier's context and updates the target's modifiers with the stack count. It raises a `StatusApplied` event that boons can react to. In each frame, the controller has a timer for every active status and deals damage as its tick interval passes. Burn in the test scene ticks for 2 damage for each second and expires after 3 seconds. A status is removed when its duration is depleted or if the target dies. Ticks use the same resolver as attacks but they can only deal damage and do not trigger and on hit boons.

#### Design decisions and rejected alternatives

| Decision | Alternative considered | Reason for the choice |
|---|---|---|
| Boons as data with reusable effect assets | One script per boon | Most boons need no new code, effects are shared between boons and statuses |
| Context object carried with every hit | Global counter during a chain | Works when several chains run at once and accounts for full source chain |
| Hard depth limit plus permissions | Permissions only | the depth limit guarantees an end to a loop even if a boon is configured incorrectly |
| Modifiers labelled with their source | Recomputing stats from scratch | A boon or status only removes its own modifiers |
| Combat stats separate from attributes | Storing crit and cost in `AttributeSet` | Attributes belong to the player's build and combat stats can also be put on enemies |
| Boons hook in through events | Calling boons from inside the resolver | The combat module stays independent |
| Tick damage through the shared resolver | Subtracting Health directly | Status damage follows the same single damage path as every other hit |

#### Verification
 
The objective required four distinct builds which were verified through Unity Play Mode against a training dummy.
 
| Check | Method | Expected |
|---|---|---|
| Existing combat unchanged | Use the sword basic attack with no boon components added | 10 damage as base value |
| Boons modify attacks | Add a boon with CritChance +1 | Hits deal 15 instead of 10 (×1.5 increase) |
| Boons modify resources | Add a boon with ResourceCostMultiplier −0.5 | Wand skill cost decrease 15 to 7.5 |
| Status system | Apply Burn to training dummy | Ticks 2–3 times for 2 damage each then stops after 3 seconds |
| Proc depth | Add Explosion boon that triggers itself | Chain stops at depth 3 and no loop |

#### Limitations

Dodge triggers exist but have not been tested and conditional damage and context overrides are also untested. Only two types of effects exist so far and boons are not offered as a reward for clearing a node yet. Stat values such as critical chance and cost reductions are currently placeholders used for playtesting.


### Movement and traversal (Objective 2.1)

Objective 2.1 defines horizontal movement, jumping, gravity, ground detection, and class-specific traversal utilities. The acceptance test follows the player from the entrance of the handcrafted traversal room to its exit.

#### From input to landing

A jump request and a landing are separate events. PlayerMovement records a request until the physics step, then checks the space immediately below the player's capsule. A collision with the side of a platform can occur while the player is still falling. Treating any contact as a landing would let the player climb a wall by repeatedly pressing jump. The controller checks the direction of the contact surface and the player's vertical velocity before it allows another jump.

The ground check casts the capsule downward against the configured ground layers. The vertical component of the surface normal must reach 0.65, and upward velocity must be at most 0.01. The velocity check matters just after takeoff, when the floor can still be within the cast distance. The controller consumes the request even if the character is airborne. A failed attempt in midair should therefore leave the character standing after landing until the player presses jump again.

The controller expresses jump height in world units. For a target height h and effective downward acceleration g, the launch speed is the square root of 2gh. A designer can adjust gravity to shorten the time in the air while keeping the target height fixed. The timing still affects how far the character can travel horizontally. A room check must therefore include the approach and landing on the next platform as well as the height of the jump.

#### Class utility and shared movement

PlayerMovement passes the current motion to ClassTraversal. When a utility takes control, it supplies velocity and gravity for that step. Applying ordinary horizontal acceleration again in the same step could steer a character out of a forced movement. The controller returns after applying the utility motion. Outside that interval it moves horizontal speed toward the input target and limits falling speed.

| Class | Test in the traversal room | Expected observation |
|---|---|---|
| Knight | Dash in the air, then request another dash before landing after the cooldown expires. | The first dash spends the airborne use. A second airborne dash requires a landing first. |
| Mage | Request a slam on the floor, then repeat from the air. | Only the airborne request starts the slam. |
| Thief | Face the same direction on the ground and in the air and request a hop in each state. | The grounded hop moves opposite the facing direction. The airborne request cannot start a hop. |

For each run, record the class, starting position, input sequence, expected landing and actual landing. Repeat a failed crossing from the same position with ordinary movement before changing a utility parameter. If the player reaches the platform but cannot jump again, inspect ground detection. If the player never reaches the edge, compare horizontal travel and time in the air. This separates a landing defect from a gap that the current movement settings cannot clear. [[task:#72]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/72)

Objective 2.2 defines the shared combat pipeline: attacks check cooldowns, spend resources, apply scaling, resolve damage, and hit valid targets. A player can defeat a target with both a basic attack and an active ability.

#### Purpose and approach
 
The combat system is the part of Project Rogue that turns a character's build into something the player can feel. Attribute investment, weapon scaling grades, and resource costs only matter if an attack visibly changes because of them, so the combat code was written first and every later system was designed to plug into it. The code is in `prototype/ProjectRogue/Assets/Scripts/Combat/`, and the behavior can be inspected in `Assets/Scenes/Test_Combat.unity`.

Three design goals shaped the implementation. The first is a single damage path: every basic attack, active ability, and later enemy attack ends in the same two functions, so a rule about damage is written once and verified once. The second is data-driven content: an attack is a data asset that can be created and tuned in the Unity Inspector, so adding an ability does not require writing code. The third is independence: the combat module compiles and runs without the weapon system, the attribute system, or the enemy system being present, because those are built by different people in separate pull requests.

#### Components
 
| Component | Kind | Responsibility |
|---|---|---|
| `DamageInfo` | Struct | One hit's record: source object, final amount, damage type, and tags |
| `IDamageable` | Interface | One method, `TakeDamage(DamageInfo)`; anything that can be hurt implements it |
| `Health` | Component | Current and maximum health, damage handling, `Damaged` and `Died` events, optional destruction on death |
| `ResourcePool` | Component | Stamina and Mana with regeneration, and `TrySpend(type, cost)` |
| `AbilityData` | Data asset | One attack or skill: shape, resource and cost, cooldown, multiplier, damage type, attribute scaling, hitbox, and projectile settings |
| `CombatResolver` | Static class | `ComputeDamage` and `Apply`, and the `DamageResolved` event |
| `Projectile` | Component | Arrow or bolt that damages the first valid target and then disappears |
| `PlayerCombat` | Component | Reads input, checks cooldowns, spends resources, and performs the attack |
| `AttributeSet` | Component | Temporary stand-in for the attribute system (Objective 1.2) |
| `IWeaponSource` | Interface | Lets `PlayerCombat` use a weapon system without referencing it |

#### The attack pipeline
 
![Figure 4: The attack pipeline from player input to events](../proposal/Images/fig4.png)

*Figure 4. Every attack follows the same sequence of checks before any damage is applied.*
 
Figure 4 shows what happens when the player presses an attack key. `PlayerCombat.TryUse` first confirms that an ability is assigned, then checks that the ability's cooldown has elapsed, and only then asks `ResourcePool.TrySpend` to pay its cost. The order is deliberate: a player who presses a key too early loses nothing, because the cooldown check comes before the resource is spent, and a player who cannot afford an attack does not start its cooldown. If any check fails, the attack is ignored and no state changes.
 
Once the checks pass, the next ready time is recorded and the base damage is chosen. If a weapon is equipped, the base damage comes from the weapon through the `IWeaponSource` interface; otherwise a fallback value is used, which is what made the combat module testable before weapons existed. `CombatResolver.ComputeDamage` then produces the final amount, and the ability's shape decides how the hit is delivered. A melee ability queries a box in front of the attacker, and a projectile ability spawns a projectile that carries the already computed damage. Both routes end in `CombatResolver.Apply`, which builds a `DamageInfo` record, passes it to the target's `TakeDamage`, and raises the `DamageResolved` event. `Health` subtracts the amount, clamps at zero, and raises `Damaged`, and raises `Died` when health reaches zero.

#### Module structure
 
![Figure 5: Component diagram of the combat module and its neighbors](../proposal/Images/fig5.png)
 
*Figure 5. Combat module components (green), shared contracts (blue), and systems owned by other objectives (grey).*
 
Figure 5 shows how the module is organized. `PlayerCombat` depends on `ResourcePool`, `AbilityData`, `Projectile`, and `CombatResolver`, and the resolver depends only on the `IDamageable` interface and the `DamageInfo` record. `Health` implements `IDamageable`, so the resolver never needs to know whether it is hitting the player, a training dummy, or an enemy. The two dashed connections from `PlayerCombat` are optional. `AttributeSet` supplies attribute values for scaling and is a temporary stand-in for Objective 1.2, and `IWeaponSource` is implemented by the equipment manager from Objective 1.3. Because `PlayerCombat` asks for these through components and interfaces, it behaves correctly when they are absent. The grey `EnemyController` from Objective 2.3 uses the same resolver and the same ability assets as the player, which is how enemy attacks are verified in the same place as player attacks.
 
#### Damage model
 
The final damage of an attack is computed as follows:
 
> final damage = (base damage + attribute value × the ability's per-point scaling) × the ability's damage multiplier
 
The attribute used for scaling is chosen per ability, so a sword skill can scale with Strength while a wand skill scales with Mind. Setting the per-point scaling to zero removes attribute scaling from an ability. The table shows the six test abilities used in the combat scene, with all attributes set to 5 and the fallback base damage of 10.
 
| Ability | Shape | Cost | Cooldown (s) | Multiplier | Scaling | Final damage |
|---|---|---|---|---|---|---|
| SwordSlash | Melee | 5 Stamina | 0.4 | 1.0 | Strength × 0.5 | (10 + 2.5) × 1 = 12.5 |
| SwordPowerSlash | Melee | 20 Stamina | 2.0 | 2.5 | Strength × 1.0 | (10 + 5) × 2.5 = 37.5 |
| BowShot | Projectile | 5 Stamina | 0.6 | 1.0 | Dexterity × 0.5 | (10 + 2.5) × 1 = 12.5 |
| BowPowerShot | Projectile | 25 Stamina | 2.5 | 2.5 | Dexterity × 1.0 | (10 + 5) × 2.5 = 37.5 |
| WandBolt | Projectile | 2 Mana | 0.5 | 0.8 | Mind × 0.5 | (10 + 2.5) × 0.8 = 10 |
| WandBlast | Projectile | 15 Mana | 2.0 | 3.0 | Mind × 1.0 | (10 + 5) × 3 = 45 |
 
Raising Strength from 5 to 15 changes SwordSlash to (10 + 7.5) × 1 = 17.5 and SwordPowerSlash to (10 + 15) × 2.5 = 62.5, which is the check used to verify that scaling is applied. [Confirm these values against the merged ability assets.]
 
#### Melee and projectile attacks
 
A melee attack resolves at the moment of the swing. `PlayerCombat` queries every collider inside a box positioned in front of the attacker, using the ability's hitbox size and offset, which mirror with the direction the attacker faces. Colliders belonging to the attacker are skipped, a layer mask restricts the query to the layers the attack may hit, and a set of already-hit targets ensures that an object with several colliders is damaged once per swing. This keeps the result deterministic and testable, because the outcome depends on the frame of the swing and not on animation timing.
 
A projectile attack spawns a prefab at the ability's offset point and launches it with the ability's speed. The projectile is a kinematic body with a trigger collider, so it is unaffected by gravity and by collisions with other bodies but still detects what it touches. On contact it ignores the attacker's own colliders and any layer outside the mask, ignores objects that are not damageable, and otherwise applies its damage once and destroys itself. A projectile also destroys itself after its lifetime so that missed shots do not accumulate. Its damage is computed when it is fired and not when it lands, so a later change in attributes does not alter a projectile already in flight.
 
#### Resources and cooldowns
 
`ResourcePool` holds Stamina and Mana, with maximums of 100 and 50 and regeneration of 15 and 3 per second. These numbers are placeholders chosen so that physical attacks are sustainable and spells are limited. `TrySpend` returns a boolean and changes nothing when the player cannot afford the cost, which lets the caller cancel the attack cleanly. Free abilities use a resource type of none. Cooldowns are stored per ability, so each ability has its own timer. Health is kept in the separate `Health` component, because enemies use health but not resources.
 
#### Design decisions and rejected alternatives
 
| Decision | Alternative considered | Reason for the choice |
|---|---|---|
| One shared resolver for all damage | Damage code inside each weapon or enemy | A rule written once is verified once, and boons and effects have a single place to hook in |
| Abilities as data assets | Hard-coded numbers in scripts | Tuning needs no code change, and teammates can add abilities in the Inspector |
| Damage computed when a projectile is fired | Computing damage on impact | Predictable behavior and a simpler contract; the trade-off is that impact-time effects such as falloff are not possible |
| Melee hit resolved by a box query at the swing | A persistent hitbox collider driven by animation | No dependency on animation; the trade-off is that the attack has no sweep over time |
| Weapons and attributes reached through interfaces | Direct references to those systems | The combat module compiles and runs on its own while those systems are built elsewhere |
| Static resolver with a global event | A resolver component on each object | Simple call sites; the trade-off is that the event is shared across the whole game and needs care in tests |
| Cooldown checked before the cost is spent | Spending first | A player who presses early loses nothing |
 
#### Verification
 
Verification is manual and was performed in `Test_Combat.unity`, where a training dummy with 500 health stands in front of a test player. Each check below compares an observed value with the value predicted by the damage model.
 
| Check | Method | Expected |
|---|---|---|
| Basic attack defeats a target | Attack the dummy with a basic attack until its health reaches zero | Dummy is destroyed |
| Active ability defeats a target | Repeat with an ability only | Dummy is destroyed |
| Damage scaling | Raise Strength from 5 to 15 | SwordSlash damage changes from 12.5 to 17.5 |
| Resource cost | Use an ability and read the pool | Stamina drops by 20 for SwordPowerSlash |
| Unaffordable attack | Spend Stamina to near zero and press again | Nothing fires, nothing is spent |
| Cooldown | Press an ability twice in quick succession | The second press does nothing |
| Melee and projectile | Use the sword, the bow, and the wand | Each hits the dummy |
| Projectile expiry | Fire away from the dummy | Projectile disappears after its lifetime |
 
The limitations are that projectiles do not stop at walls, projectiles travel only left or right, attribute values come from a stand-in component, input is a temporary debug mapping, and all numbers are placeholders. There are no automated tests; the checks are manual.


### Enemies and encounters (Objective 2.3)

Objective 2.3 expands the shared combat foundation into enemy encounter configurations in which enemies engage the player, attack, take damage, die, and trigger encounter completion and rewards.

#### Purpose and approach

Enemies and encounters give a player direct feedback on how powerful their build is. It creates a sense of challenge and the triumph of overcoming that challenge. It's about how the system affects the player, rather than just the medium for how they do things and how they interact with it. There is little purpose for having combat capabilities without enemies to use them on. Enemies can also encourage different builds. Bosses are intense challenges that can end a run. Common enemies need to know how/when to notice the player, and how they respond. Available movement paths and how to approach the player. They also need to know how close they must be to trigger their attack. (For ranged enemies, this would encourage them to back away if the player gets close.) If something specific needs to happen when an enemy's health reaches a certain threshold, like a second phase, or ending combat early, then the enemy needs to keep track of that.

#### Data model

#### Design decisions and rejected alternatives

| Decision | Alternative considered | Reason for the choice |
|---|---|---|
|Each type of enemy has its own stats and abilities, instead of by individuals, and any variations for subcategories would be children of the parent enemy|Each individual variation or different appearance would be its own unique enemy with its own behavior and abilities|It is far more efficient to do it with a parent enemy because the variations are likely minimal|
|One of the bosses has a large health pool, and damage done to it carries over across runs.|All bosses' health pools reset to full after a run.|It gives players a sense of progression even when they lose.|
|Some enemies might gain a resistance to whatever killed them in a previous run.|Enemies' resistances and weaknesses are predetermined by their type.|It encourages new playstyles and makes the world seem more responsive.|
|Enemy projectiles might hurt each other.|Enemies are immune to their own attacks and each other's attacks.|A projectile that misses someone has the risk of hitting whoever is behind them, regardless of friend or foe in real life. Melee attacks are easier to control, but once a projectile is fired, it is out of their control. Allowing friendly fire between enemies enables clever positioning by the player to get them to attack each other, but it also puts the player at risk.|

### Branching three-act route (Objective 3.1)

Objective 3.1 defines a three-Act branching route graph with at least two route choices per Act. Selected nodes load handcrafted rooms, and completed rooms advance the run without fast-travel backtracking.

#### Purpose and approach

Choosing where to go gives the player agency and allows them to make optimal decisions based on their location in a given run. This also includes stuff like shops and (non-combative) NPC interactions.

#### Data model

#### Design decisions and rejected alternatives
| Decision | Alternative considered | Reason for the choice |
|---|---|---|
|Rooms will consist of rectangular platforms, straight walls, and floors|Curved walls, diagonal slopes, or otherwise unusual angles|While curved walls, slopes, and unusual angles might seem visually interesting, they don't significantly add to the gameplay experience and are extremely difficult to code.|
|A node or symbol to represent the type of room on the map.|Preview image of the room itself.|Since rooms are randomly generated, not seeing exactly what the player is getting into adds suspense and reduces the cost of determining the appearance of the room that wasn't selected beforehand.|
|Hanging platforms have ropes/chains that can be destroyed to drop or land on enemies.|Platforms will be stable and won't disappear.|It gives players an opportunity to be clever to defeat enemies, but at the risk of losing their platform and making traversal more difficult, or potentially dropping themselves.|
|Different environments might affect the player and enemies. (e.g., ice is slippery, lava burns, spikes hurt, or a springy surface might increase how high they jump, water reduces fire damage but increases conductivity.)|Generic blocks that don't affect the player or enemies|Encourages environmental awareness.|
|Node options won't be visible until the player can choose between them.|Player can see all node options across the acts, and plan accordingly.|It allows the run to secretly provide surprise mercy options when the player is struggling to save their run, but taking that option might prevent a more powerful build later on, and makes planning difficult.|

### Node rewards and run progression (Objective 3.2)
 
 Objective 3.2 defines at least four node/reward types and run-local tracking for Gold, XP, Attribute Points, and Mastery. Completing nodes grants rewards that can affect later build or route decisions.

#### Purpose and approach

Run progression and node rewards is the part of the game system that makes completing a node important for the rest of the run. Each room the player chooses to clear is considered a node that will grant the player rewards upon clearing. Various rewards are available (Gold, XP, Attribute points, and Mastery) and allow the player to unlock different choices and previously locked nodes. This feedback loop is the core of the code implemented in `prototype/ProjectRogue/Assets/Scripts/Run/`.

The implementation is defined by three design goals. The first goal is that all the nodes are data assets that contain the entry requirements, completion rewards, and choices offered to the player. This is necessary for testing in the Unity Inspector so other teammates can add a new event or example node. The second goal is that the run state is cleared when the run ends. This ensures that Gold, XP, Attribute points, and Mastery are run-local. The class’ starting attributes are never modified while other aspects of the build are contained in one object at the start of the run and thrown away when the next run begins. The third goal is that the reward system is independent from the map. `RunSession` checks requirements, grants rewards, and marks a node as cleared but does not check where a node sits or which nodes it is connected to. The three-Act route graph from Objective 3.1 is still open and a temporary debug panel was created to offer nodes and choices to the player. This allows the whole loop to be played and tested. 
 
#### Data model

![Figure 11: Data model of the run-progression system](../proposal/Images/fig11.png)

*Figure 11. Run-progression data model.*

Figure 11 shows the main separation in the design. What a node is and what happens during a run is stored separately. `NodeDefinition` is a shared data asset. Each time a player enters a room, `RunSession` will create a `NodeVisit` with a unique instance ID. This allows the same node to appear multiple times during a run with each visit and rewards tracked independently.

`RunSession` manages the rules  of the run and owns `RunProgress` which stores the run's numerical data. Only `RunManager` interacts with the player by listening to session events and writing the results to `AttributeSet` and `Health`. Requirements are checked in the `IRunStats` interface which allows one requirement type to work with both a node and its choices.

#### Node and reward types

The prototype defines seven different reward types listed below. 

| Reward type | Effect | Where it goes |
|---|---|---|
| Gold | Adds Gold | `RunProgress.Gold`, spent on choices |
| Experience | Adds XP and may level up | `RunProgress.Xp`; each level adds three unspent Attribute Points |
| AttributePoints | Adds unspent Attribute Points directly | Reserved for rare events |
| MasteryPoints | Adds unspent Mastery | Invested by the player into a weapon family |
| Heal | Restores Health | `Health` on the player, through `RunManager` |
| AttributeRespec | Returns Attribute Points allocated in the current run | Class baseline left untouched |
| MasteryRespec | Returns invested Mastery points | Points become unspent |
 
The objective asks for at least four node or reward types. The prototype content in `RunNodes` defines different node types and uses six of the seven reward types. All numbers are placeholders for playtesting.
 
| Node | Type | Entry requirement | Completion rewards | Choices |
|---|---|---|---|---|
| Skirmish | Combat | none | 20–30 Gold, 40 XP | none |
| Warden | Elite | none | 55–75 Gold, 100 XP, 1 Mastery | none |
| Wandering Merchant | Shop | none | none | Healing Draught (25 Gold, Heal 40, repeatable), Mastery Tome (90 Gold, +1 Mastery), Sword Drills (60 Gold, needs Sword Mastery 1, +1 Mastery), Unlearn Mastery (40 Gold, Mastery respec) |
| Campfire | Rest | none | none | Rest (Heal 50) or Reflect (attribute respec) |
| Trial Shrine | Shrine | Level 3 | 2 Mastery, 50 XP | none |
| Arcane Vault | Secret | Mind 8 | 90–120 Gold, 30 XP | none |
| Act 1 Boss | Boss | none | 120–150 Gold, 200 XP, 2 Mastery | none |

#### The node lifecycle

![Figure 12: Entering, playing, and completing a node](../docs/design/diagrams/run-room-reward-flow.png)

*Figure 12. Run, room, and reward flow.*

Figure 12 shows how a player progresses through a run. A run begins when the character selects a class and a starting passive. The player will enter an Act and open the map to see available routes. Each reachable node is represented by a door and walking through the door commits the player to the branch.

The rooms are divided into five groups each with their own clear condition. For example, a combat room will end when all enemies are defeated and a shop node will end when the player leaves the room. Each finished room will lead to a rewards step. This is where XP, Gold, and Mastery are granted and levelling up rewards the player with Attribute points. After recieving rewards, the player can explore the room for secret nodes or exit. As long as the room does not contain the Act Boss, the player can continue on to the next node. Health dropping to 0 will reset the run.

#### How rewards reach the player

![Figure 13: How rewards are routed to run progress and to the player](../proposal/Images/fig13.png)
 
*Figure 13. Reward sources, reward types, run-local storage, and the player components affected.*

Figure 13 shows that all rewards pass through a single method called `RunSession.Grant`. This method uses the seeded random generator to  the reward amount and routes it by type. It `RewardGranted` event that lists the source. Similar to the combat resolver, this provides a centralized place to validate and log rewards. XP is converted into levels using the equation 

> XP to next level = 100 + 50 × (current level − 1)

so the next level will need 100 XP in total and level 3 will need 250 XP. Each level adds three Attribute points for the player to use. `RunManager` writes the new totals to `AttributeSet` which are then read by combat and weapon scaling. Class baselines attributes are stored separately to ensure they are unaffected by a respec.

#### Design decisions and rejected alternatives

| Decision | Alternative considered | Reason for the choice |
|---|---|---|
| Nodes as data assets | A subclass for each node type | New nodes need no code |
| Completion recorded for each instance ID | A flag on the room or asset | The same node can appear again and rewards cannot be granted twice |
| One `Grant` path for every reward | Each source changes the numbers | One place to log, check, and extend |
| Run state in plain C# classes | Storing it in a component | Testable without a scene and discarded when the run ends |
| Separate random source for route and rewards | One shared generator | Spending choices does not change which nodes are offered |
| Player allocates points | Automatic allocation on level-up | The allocation decision is part of the build customization factor |

#### Verification

Checks were run in Unity Play Mode using the debug panel which shows every tracked value and logs each reward granted. XP rewards, Gold rewards, and the choice flow were confirmed during development.
 
| Check | Method | Expected |
|---|---|---|
| Completion grants rewards | Enter and complete combat using the debug panel | Gold rises by 20–30 and XP rises by 40 |
| Kill rewards | Press Simulate kill | +15 XP and 3–8 Gold; no Mastery |
| Shop choice | Enter the Merchant and make a choice | Gold cost is spent and reward is logged |
| No double rewards | Complete a node then try to enter the same room again | Door shows "Already cleared" and no reward granted |
| Level-up | Gain 100 XP at level 1 | Level 2 and +3 unspent Attribute Points |
| Level requirement | Trial Shrine below or at level 3 | Locked with "Requires Level 3" then opens on level up |
| Attribute respec | Take Reflect at the Campfire | Allocated points are refunded and class baseline remains unchanged |
| New run | Press New Run | Run values cleared and attributes are set back to baseline |
 
#### Limitations

`RunManager` reaches `AttributeSet` and `Health` by reflection which should be implemented in the future as a small interface. The route is displayed through a temporary debug panel rather than the three-Act branching map. The current prototype has no save data and all numbers, prices, and the XP curve are placeholder values.


### Build variety and player decisions (Objective 3.3)

Objective 3.3 is the build-variety playtest study. At least five sessions will record starting class, weapon choices/replacements, route choices, major build decisions, and adaptations made in response to rewards or route options. [[task:#48]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/48)

#### Preparing comparable sessions

The study asks two separate questions. How many mechanically different builds do players produce? When a player changes direction, which option influenced that choice? The final inventory can answer part of the first question. It cannot tell us what the player intended before seeing a reward. The observer therefore records a build snapshot and a sequence of decisions for each session.

Before recruiting a session into the comparison, the observer records the build commit and checks that a player can receive a starting weapon and element, see a build change, choose a reward and select a route. The observer uses the same starting instructions and explains the controls without recommending a build. If a missing route or a broken reward screen prevents a choice, the session becomes a pilot. The observer records the interruption and uses the pilot to improve the procedure. It does not count toward the five full sessions.

#### Recording a decision

| When | Evidence to record | Purpose |
|---|---|---|
| At the start | Session ID, commit, class, weapon, element and intended build | Establish the starting point for later comparisons. |
| Before a choice | Current plan and the options the player can see | Distinguish an intended choice from an explanation given afterward. |
| After a choice | Selected route or reward, stated reason and resulting change | Connect the choice to an observable effect. |
| At the end | Final equipment, attributes, abilities and unresolved observations | Compare builds and identify evidence gaps. |

For example, suppose a player plans to keep a weapon, sees a replacement and equips it. If the player explains that the offered skill changed the plan, the observer records a changed decision and links it to that reward. If the observer missed the earlier plan, the same equipment change receives an unclear classification. A player who explicitly decides to keep the original weapon has maintained the plan. These examples describe how to classify observations. They are hypothetical.

#### Comparing sessions

Two players may take different paths and finish with the same available actions. The observer compares the effects of their weapons, elements, upgrades and abilities before counting separate builds. A different appearance or route alone is insufficient. For every distinction, the report names the action or effect that differs. If the observer cannot verify the effect, the comparison remains uncertain.

The report will give the number of full sessions, the number of individual testers and the number of pilots separately. For each decision category, it will report how many full sessions contain at least one example and give the total number of full sessions as the denominator. A player may keep a plan at one reward and revise it at the next, so the category counts can overlap. Session IDs and decision entries will support each example. With a small sample, the findings describe the choices observed in the tested build and leave long-term replayability open.

### Planned activities and Preview status

The table below summarizes the objective-level work at the November 29 Preview. “Completed” means the corresponding GitHub objective is closed as completed; “Open” means additional acceptance criteria remain.

| Goal | Objective | Planned activity | Preview status |
|---|---|---|---|
| Goal 1 | 1.1 | Starting classes, distinct profiles, traversal utilities, unrestricted weapon families | **Completed** |
| Goal 1 | 1.2 | Five attributes, Health/Stamina/Mana, leveling, Attribute Points, respec | **Completed** |
| Goal 1 | 1.3 | Weapon replacement, scaling grades, Mastery, affixes, active skills | **Completed** |
| Goal 1 | 1.4 | Boons, effects, statuses, build interactions, controlled proc behavior | **Completed** |
| Goal 2 | 2.1 | Movement, traversal utilities, handcrafted traversal room | **Completed** |
| Goal 2 | 2.2 | Shared combat, ability costs, damage scaling, target defeat | **Completed** |
| Goal 2 | 2.3 | Three enemy encounter configurations with completion and rewards | **Open** |
| Goal 3 | 3.1 | Three-Act branching routes and handcrafted-room progression | **Open** |
| Goal 3 | 3.2 | Node/reward types and run-local Gold, XP/AP, and Mastery tracking | **Completed** |
| Goal 3 | 3.3 | Five-session playtest study and build-variety analysis | **Open — Sprint 4** |

The remaining CPSC 490 work therefore focuses on completing the open encounter, route, and playtest objectives, integrating those systems with the menu-enabled prototype, and preparing a stable Preview build and documentation baseline for CPSC 491.

### Supporting work for Appendix A

The following tasks connect the proposal to the team’s planning, design and revision history. Appendix A lists the issue titles and links.

- Sprint review and planning [[task:#47]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/47) [[task:#51]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/51) [[task:#59]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/59)
- Specifications and design [[task:#56]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/56) [[task:#58]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/58) [[task:#74]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/74) [[task:#76]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/76)
- Prototype effects [[task:#64]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/64)
- Proposal drafting and review [[task:#49]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/49) [[task:#87]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/87) [[task:#88]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/88) [[task:#89]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/89) [[task:#90]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/90) [[task:#91]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/91) [[task:#93]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/93)
- Final revisions [[task:#99]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/99) [[task:#101]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/101) [[task:#102]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/102) [[task:#103]](https://github.com/austin2578/CPSC490-G18-ProStrats/issues/103)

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

### Finish diagrams for proposal section 4 and update section 7 — task #103

AI assitance was used to create system diagrams and assist with some markdown formatting.


## 8. References

[1] Motion Twin. “Dead Cells.” Official game website. https://dead-cells.com/. Accessed October 2, 2026.

[2] Supergiant Games. “Hades.” Developer-published game description on Steam, “About This Game.” https://store.steampowered.com/app/1145360/Hades/. Accessed October 2, 2026.

[3] Ska Studios. “Salt and Sanctuary.” Official game website. https://ska-studios.com/games/salt-and-sanctuary/. Accessed October 2, 2026.

[4] Mega Crit. “Slay the Spire.” Developer-published game description on Steam, “About This Game.” https://store.steampowered.com/app/646570/Slay_the_Spire/. Accessed October 2, 2026.
