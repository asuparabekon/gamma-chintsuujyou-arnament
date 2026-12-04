# Chintsuujyou Armament

Weapons for S.T.A.L.K.E.R. GAMMA. Needs GAMMA and nothing else.

| Item | Section |
| --- | --- |
| HK416D CAG | `wpn_hk416_cag` |
| HK416D 10.4" | `wpn_hk416d` |
| HK416D 14.5" FDE | `wpn_hk416d_14` |
| HK416D CAG Conversion Kit (turns either HK416D into the CAG) | `hk416_cag_kit` |
| Glock 19 Gen 5 | `wpn_glock19_g5` |
| SCAR-H: new animations and sounds for GAMMA's own `wpn_scar_siber` | |

The rifles take GAMMA's sights and suppressors, including the Overhauled Optics G33 magnifier combos and the Razor HD.

## Install

1. Download the `.7z` from [Releases](../../releases).
2. In Mod Organizer 2, use *Install a new mod from an archive* and pick your options.
3. Put the mod at the bottom of the left pane, below every GAMMA mod.

Options:

- **Guns**: install any of HK416, SCAR-H and Glock 19.
- **Spawns**: *World spawns* adds the guns to traders, NPC loadouts and stashes, the way GAMMA's own HK416 and Glock 17 spawn. *Debug spawn only* leaves those out. Either way the guns are in the debug menu's item spawner.

With the [Bodycam engine](https://github.com/asuparabekon/xray-monolith-bodycam) and its [GAMMA Patch](https://github.com/asuparabekon/xray-monolith-bodycam-gamma-compatibility-patch), WPO jams on these guns happen after the shot instead of blocking it, so the stuck case you see was really fired, and the last round never jams. On a regular GAMMA install, WPO jams them like any other gun.

The mod also ships a patched `fluid_aim.script` (from Fluid Aim, included in GAMMA) so that a pistol draw timed to its own sound plays to the end instead of being cut off after 0.3 s.

## Credits

- YURXA: CAG HK416 assets.
- [GAMMA Overhauled Optics and Furnitures](https://github.com/jessengxyzn-glitch/GAMMA-Overhauled-Optics-and-Furnitures): overhauled optics. Its original models are by YURXA (EXPS3), smolpash (XPS3) and ParallaxGameStudios/Cody Cudmore (G33, G33 STS mount, SpecterDR, ACOG TA31, Aimpoint CompM4s and PRO).
- Grokitach and the GAMMA team: GAMMA and the base weapon configs.
- Redotix99, Andtheherois and party50 (3DSS for GAMMA): the SCAR-H model and sights.
- Skieppy: Fluid Aim.

Models, textures, animations and sounds belong to their authors. The MIT license covers this repository's own scripts and configs.
