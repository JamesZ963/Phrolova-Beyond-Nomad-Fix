# Phrolova: Beyond Nomad Fix

A nomadic empire compatibility patch for the Stellaris mod [Phrolova Beyond](https://steamcommunity.com/sharedfiles/filedetails/?id=3834610699).<br>
<br>
The changes focus on archaeological-site access, moving Solaris content onto a nomadic empire's capital arkship, and replacing some within border checks with Waystation in system checks.<br>
<br>
The current working branch is `main`. Mod version 0.9.

## Usage
Download the files, paste and overwrite at steamapps\workshop\content\281990\3834610699.<br>
<br>
To prevant mod updates breaking a save, it is recommended to create an offline copy of the mod at Documents\Paradox Interactive\Stellaris\mod.

## Changes

- **Archaeological-site access** — Removed a redundant system-ownership restriction from the shared Phrolova archaeological sites and adjusted route-specific `can_excavate` checks to permit excavation in unowned systems when the player owns a starbase there. Corrected the affected trigger placement. ([3c30197](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/3c30197), [b567bdc](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/b567bdc), [826c6bc](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/826c6bc))
- **Solaris migration to the capital arkship** — Added `Phrolova_event.328`, triggered after completion of the Solaris archaeological site for nomadic empires. It transfers Solaris flags, features, and blockers to the capital arkship. ([a00264d](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/a00264d), [adcba1a](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/adcba1a3199b33702747f14120c4ff671fdf5972))
- **Anchor / Waystation compatibility** — Updated C-route Anchor site detection so nomadic empires can qualify through an owned Waystation in the Aleph system. Project registration and Anchor megastructure spawning now use the same Waystation-owner check for nomads, while regular empires retain the original system-ownership requirement. ([4a03474](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/4a03474), [dc3a332](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/dc3a332))
- **Special-project ship requirement** — Replaced a construction-ship requirement with a science-ship requirement for a special project, accommodating nomadic empires whose corresponding construction role is handled by a logistics ship. ([9437c57](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/9437c57))
- **Megastrucure System Ownership Check in C Route** — Special projects building and upgrading the megastructure in C route now also checks for waystaion ownership if the system is no owned. ([4a03474](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/4a03474303aa19854f0998c41fe79e53cb5dc135), [dc3a332](https://github.com/JamesZ963/Phrolova-Beyond-Nomad-Fix/commit/dc3a3321d10807020b52a98711f3c38e4f14cf3a))
- **Colossus Weapon in C Route** — Added a colossus weapon for sacrificing colonies in the C route. Nomadic empires cannot use the sacrifice decision on arkships, so the process can otherwise be excrutiatingly slow. The component is currently available to regular empires as well. 
