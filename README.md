# Stellaria Games

Welcome to the **Stellaria Games** GitHub organization.

Stellaria Games is an independent game development studio focused on building immersive, systems-driven games with strong atmosphere, memorable characters, and gameplay that rewards player agency.

## Our Focus

We build games around:

* Strong core gameplay loops
* Data-driven and modular systems
* Maintainable, scalable architecture
* Distinct visual identity and atmosphere
* Meaningful player choice and interaction
* Efficient development workflows that support small teams

## Current Projects

### Inti’s Path

A third-person stealth action game set in Peru during the early Spanish conquest.

Development focuses on systemic stealth, survival, crafting, exploration, narrative, and historically inspired environments.

### Project Clay

A multiplayer museum-heist and social-deception game centered around hiding in plain sight.

Players use clay-based transformation mechanics to alter their appearance, disguise themselves as museum exhibits, and evade detection while opposing players attempt to identify the impostors.

Core gameplay includes:

* Sampling and stealing materials from the environment
* Reshaping a clay character’s silhouette, scale, and orientation
* Disguising yourself as a believable museum exhibit
* Moving carefully and bluffing during inspections
* Guards-versus-thieves multiplayer
* Short, replayable rounds focused on deception, suspicion, and discovery

### Scrap Paws

A first-person, low-poly scrapyard management game where the player takes ownership of a struggling scrapyard and builds it into a successful operation.

Core gameplay includes:

* Receiving customer drop-offs
* Sorting waste and salvage
* Processing materials
* Managing money and upgrades
* Expanding the scrapyard
* Procedural customers, dialogue, and item generation

## Engineering Principles

Repositories under this organization should favor:

* Clear separation of systems and responsibilities
* Data-driven design where practical
* Reusable components over duplicated logic
* Small, reviewable changes
* Descriptive branches and commits
* Source control for all project-critical work
* Documentation for systems that are not immediately obvious
* Preservation of existing functionality when extending third-party systems or frameworks

For gameplay systems, prefer architecture that can grow without requiring unnecessary rewrites.

## Repository Standards

Repositories should generally include:

```text
README.md
.gitignore
.gitattributes
LICENSE or project-specific legal documentation where applicable
```

Game repositories should avoid committing generated files, engine caches, temporary build outputs, or other machine-specific artifacts.

Large binary assets should use **Git LFS** where appropriate.

## Branching

Use `main` as the stable primary branch.

Feature work should be developed on dedicated branches such as:

```text
feature/player-interaction
feature/procedural-customers
feature/inventory-system
fix/item-pickup
fix/save-loading
refactor/dialog-data
```

Avoid making substantial gameplay changes directly on `main`.

## Commit Messages

Keep commits concise and descriptive.

Examples:

```text
Add customer interaction prompt
Implement recyclable waste validation
Fix duplicate item pickup
Add procedural dialogue definitions
Refactor item generation data
```

Prefer commits that represent one logical change rather than large collections of unrelated work.

## Pull Requests

Pull requests should explain:

* What changed
* Why the change was needed
* Important implementation decisions
* Known limitations or follow-up work
* How the change was tested

Changes affecting shared systems should be reviewed carefully for regressions before merging.

## Project Organization

Individual repositories may establish their own architecture and conventions, but organization should remain predictable and easy for another developer to understand.

For Godot projects, a typical structure may include:

```text
res://
├── assets/
├── player/
├── items/
├── systems/
├── ui/
├── world/
├── resources/
└── project.godot
```

For Unreal Engine projects, favor clear separation between project-owned systems, third-party systems, data assets, UI, and gameplay code.

## Collaboration

When contributing:

1. Pull the latest changes before beginning work.
2. Work from a dedicated branch.
3. Avoid modifying unrelated systems.
4. Test your changes locally.
5. Commit meaningful checkpoints.
6. Push your branch.
7. Open a pull request when the work is ready for review.

If you are unsure whether a change affects another developer's work, communicate before restructuring or replacing shared systems.

## Intellectual Property

Unless otherwise specified by an applicable written agreement, project repositories and original project work are proprietary to Stellaria Games.

Third-party software, plugins, libraries, assets, APIs, and other licensed material remain subject to their respective licenses and ownership terms.

Do not commit credentials, private keys, API tokens, licensed source packages, or other sensitive material to repositories.

## Security

Never commit:

```text
.env
API keys
access tokens
private keys
passwords
production credentials
personal account credentials
```

Secrets should be stored through approved local environment configuration or repository/CI secret-management systems.

## Development Philosophy

Build the smallest robust solution that satisfies the gameplay requirement.

Prefer:

**Understand → Design → Implement → Test → Review**

over introducing complexity before it is necessary.

The goal is not simply to make a feature work once. The goal is to build systems that remain understandable, testable, and extendable as each project evolves.

---

**Stellaria Games**
Independent games built with purpose, systems, and atmosphere.
