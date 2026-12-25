# Phrolova: Beyond Nomad Fix

A nomadic empire compatibility patch for the Stellaris mod [Phrolova Beyond](https://steamcommunity.com/sharedfiles/filedetails/?id=3834610699).<br>
<br>
The changes focus on archaeological-site access, moving Solaris content onto a nomadic empire's capital arkship, and replacing some within border checks with Waystation in system checks.<br>
<br>
The current working branch is `main`. Mod version 0.9.

## Usage
Download the files, paste and overwrite at steamapps\workshop\content\281990\3834610699.<br>
<br>
To prevent mod updates breaking a save, it is recommended to create an offline copy of the mod at Documents\Paradox Interactive\Stellaris\mod.

## Changes

- **Archaeological-site access** — Removed a redundant system-ownership restriction from the shared Phrolova archaeological sites and adjusted route-specific `can_excavate` checks to permit excavation in unowned systems when the player owns a starbase there. Corrected the affected trigger placement. ([3c30197](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/3c30197), [b567bdc](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/b567bdc), [826c6bc](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/826c6bc))
- **Solaris migration to the capital arkship** — Added `Phrolova_event.328`, triggered after completion of the Solaris archaeological site for nomadic empires. It transfers Solaris flags, features, and blockers to the capital arkship. ([a00264d](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/a00264d), [adcba1a](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/adcba1a3199b33702747f14120c4ff671fdf5972))
- **Special-project ship requirement** — Replaced a construction-ship requirement with a science-ship requirement for a special project, accommodating nomadic empires whose corresponding construction role is handled by a logistics ship. ([9437c57](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/9437c57))
- **Megastructure waystation compatibility in C route** — Updated C route Anchor site detection so nomadic empires can qualify through an owned Waystation in the Aleph system. Project registration and Anchor megastructure spawning now use the same Waystation-owner check for nomads, while regular empires retain the original system-ownership requirement. ([4a03474](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/4a03474), [dc3a332](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/dc3a332), [fe75073](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/fe75073))
- **Colossus weapon in C route** — Added a colossus weapon for sacrificing colonies in the C route. Nomadic empires cannot use the sacrifice decision on arkships, so the process can otherwise be excruciatingly slow. The component is currently available to regular empires as well. ([ce45fe9](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/ce45fe9), [b0c5197](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/b0c5197), [972bc02](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/972bc02), [5918992](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/5918992), [4ee09d9](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/4ee09d9), [fc85441](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/fc85441), [186911d](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/186911d), [b17d8ef](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/b17d8ef), [96b06a5](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/96b06a5), [e092eb4](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/e092eb4), [4ad3e03](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/4ad3e03), [f9a8f42](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/f9a8f42), [7ba4308](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/7ba4308))
