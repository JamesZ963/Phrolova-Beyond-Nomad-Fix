# Phrolova: Beyond Nomad Fix

A Stellaris compatibility patch for nomadic empires using content from the Phrolova mod. The changes focus on archaeological-site access, moving Solaris content onto a nomadic empire's capital arkship, and allowing Anchor megastructure projects to use owned Waystations.

The current working branch is `main`.

## Changes

- **Anchor / Waystation compatibility** — Updated C-route Anchor site detection so nomadic empires can qualify through an owned Waystation in the Aleph system. Project registration and Anchor megastructure spawning now use the same Waystation-owner check for nomads, while regular empires retain the original system-ownership requirement. ([4a03474](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/4a03474), [dc3a332](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/dc3a332))
- **Special-project ship requirement** — Replaced a construction-ship requirement with a science-ship requirement for a special project, accommodating nomadic empires whose corresponding construction role is handled by a logistics ship. ([9437c57](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/9437c57))
- **Solaris migration to the capital arkship** — Added `Phrolova_event.328`, triggered after completion of the Solaris archaeological site for nomadic empires. It transfers Solaris flags, features, and blockers to the capital arkship. ([a00264d](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/a00264d))
- **Archaeological-site access** — Removed a redundant system-ownership restriction from the shared Phrolova archaeological sites and adjusted route-specific `can_excavate` checks to permit excavation in unowned systems when the player owns a starbase there. Corrected the affected trigger placement. ([3c30197](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/3c30197), [b567bdc](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/b567bdc), [826c6bc](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/826c6bc))
- **Update to Phrolova 0.9 content** — Updated the event scripts and the common script definitions in four parts, covering the mod's event content and its common game definitions (including scripted effects and triggers, special projects, megastructures, systems, and related content). ([3fdba6e](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/3fdba6e), [c451233](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/c451233), [5039f0e](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/5039f0e), [55e0ca7](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/55e0ca7), [96d9a2a](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/96d9a2a))
- **Repository setup** — Added the license, core `common` definitions and root mod files, followed by the event scripts. ([b810c8a](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/b810c8a), [96aa3a3](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/96aa3a3), [b8a435e](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/b8a435e))

Commit references use the first seven characters of each commit SHA.
