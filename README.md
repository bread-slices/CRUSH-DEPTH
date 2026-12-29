# CRUSH DEPTH

A deep-sea submersible construction, exploration and salvage simulator built with [KELD](https://github.com/bread-slices/KELD).

**[Project website](https://bread-slices.github.io/CRUSH-DEPTH/) · [Look 9.9.18 release](https://github.com/bread-slices/CRUSH-DEPTH/releases/tag/look9.9.18) · [Download the full game for Windows](https://github.com/bread-slices/CRUSH-DEPTH/releases/download/look9.9.18/CRUSH-DEPTH-look9.9.18.zip)**

## Look 9.9.18 — Bug Fixes & Performance Optimizations

**Recommended download.** This build supersedes Look 9.9.4.

- Corrected reef cache indexing to avoid redundant procedural generation.
- Improved coral LOD, normal maps, visibility culling, shadow submission and rendering order.
- Improved fish navigation and schooling.
- Fixed the waterline mask texture binding conflict and water surfaces appearing inside the cabin.

All existing expeditions remain available.

## Look 9.9.4 — Expedition refinements

A substantial quality update for construction, instrumentation and deep-sea exploration.

- **Workshop data sheet:** visualize weight, buoyancy, trim, estimated vertical speed and the effects of each ballast release before launching.
- **Independent ballast release:** assign weights to DROP 1 and DROP 2 individually.
- **Cabin computer:** optional live depth, speed, altitude above ground, remaining iron, battery endurance, oxygen, CO₂, water ingress, pressure, damage and dive history.
- **Exploration lighting:** adjustable lamp orientations, steerable swivel lamp and four replenishable flares.
- **Expedition handling:** return to the workshop without losing the boat; refinements to hull damage, trim and saved-dive telemetry.
- **History:** a short film available from the main menu.

All existing expeditions remain available, including the Titanic and the real-time Trench mission.

## Look 9.2 — The Trench is ready

**10,900 metres · €800,000 scientific expedition · Four permanent instruments**

![The Meridian trench submersible descending into the deep ocean](trench-meridian.webp)

Reach full ocean depth in a dedicated trench submersible, constructed in a new second workshop bay. Build a titanium pressure sphere inside an external frame and fit specialized deep-rated equipment. Keep both boats and choose which to launch.

- Establish a permanent scientific station: battery hub, seismometer, current meter and baited camera.
- Navigate a trench wall with sediment ledges, deep-sea wildlife and currents.
- Earn €140,000 per instrument with a €240,000 completion bonus.
- Descend for approximately 50 minutes and ascend for another 50 minutes, without time acceleration. Save and quit mid-dive, then resume where you left off.

![Meridian descending alongside the trench wall](trench-wall.webp)

<details>
<summary>More trench screenshots</summary>

[![Meridian illuminating a sediment ledge and deep-sea wildlife](meridian-trench-ledge.webp)](meridian-trench-ledge.webp)

[Open the interactive screenshot gallery](https://bread-slices.github.io/CRUSH-DEPTH/#screenshots).

</details>

## Look 8.14 — The Titanic

**3,800 metres · €160,000 photography contract · 8 survey targets**

Descend into the abyss to survey the Titanic's bow and stern, separated by 600 metres. The wreck is modelled from scratch. Build for the extreme depth, test your submersible unmanned on the cable, then follow the yellow sonar contact and photograph the targets before returning to the surface vessel. Plan on approximately 25 minutes descending and 40 minutes ascending in the game.

![Inside the submersible during the Titanic mission](titanic-cockpit.webp)

The mission introduces deep-water challenges including foam compression, reduced effectiveness of blowing ballast, and releasable descent weights. All construction and diving advice refers to the game, not real-world engineering.

## The simulator

![Build a custom submersible in the workshop](workshop.webp)

Build a submersible in the yard, select jobs, launch from a surface vessel and undertake deep-sea expeditions.

- Modular hull construction: material, geometry, plate thickness, welding and bolted seams.
- Pressure testing and leak detection, ballast, trim, power, oxygen, lights and thrusters.
- Working first-person cockpit and sonar; external views.
- Repeatable wreck survey, photography and salvage contracts, including the five-station Long Round.
- The Garden: a kilometre-wide coral reef at 10–190 metres, with a €22,000 photography contract and recoverable jars.
- The Drowned Halls: a €46,000 cavern contract through connected halls, with a moving sonar contact.
- Manipulator arms, salvage baskets and lift bags.
- Keyboard and controller input, with an in-game guided tutorial.

![The glass-bubble submersible on the surface vessel](deck.webp)

![A glass-bubble submersible diving underwater](underwater.webp)

![Exploring a wreck at 777 metres](wreck-777m.webp)

![Cockpit view exploring the Drowned Halls](drowned-halls.webp)

## System requirements

| | Minimum | Recommended |
|---|---|---|
| Plays at | 1080p, Low | 1440p, High |
| Windows | 10, 64-bit | 10 or 11, 64-bit |
| Processor | Intel Core i5-6500 / AMD Ryzen 3 1200 | Intel Core i5-10400 / AMD Ryzen 5 3600 |
| Memory | 8 GB | 16 GB |
| Graphics card | GeForce GTX 1050 Ti / Radeon RX 560, 4 GB | GeForce RTX 2060 / Radeon RX 5600 XT, 6 GB |
| Graphics API | OpenGL 3.3 | OpenGL 4.3 |
| Disk space | 500 MB | 500 MB |
| Controls | Keyboard and mouse | Controller or keyboard and mouse |
| Sound | Any | Headphones |

Estimated system requirements from the included `SPECS.txt`. Listed hardware has not been individually benchmarked. Actual performance may vary by hardware, settings and scene.

## Play Look 9.9.18

1. Download [CRUSH-DEPTH-look9.9.18.zip](https://github.com/bread-slices/CRUSH-DEPTH/releases/download/look9.9.18/CRUSH-DEPTH-look9.9.18.zip).
2. Extract the entire ZIP.
3. Run `CRUSH-DEPTH.exe` from the extracted directory.
4. Follow the in-game tutorial or refer to the included `README.txt`. See `SPECS.txt` for estimated system requirements.

Windows x64; early development build. The full release archive includes the standalone executable, project assets, editable `crush.keld` and supporting KELD files. To edit/build the project, use KELD 0.22.1. The repository's automatically generated source archives contain only the website files; use the named game ZIP for the game source and executable.

SHA-256: `f2ab903c3cd064127aa9d5a4569006f8a6dfd7f0e5985b6bbe8967073ac38f85`

[Older releases (historical) — Look 9.2](https://github.com/bread-slices/CRUSH-DEPTH/releases/tag/look9.2) · [Look 8.14](https://github.com/bread-slices/CRUSH-DEPTH/releases/tag/look8.14) · [Look 7.4](https://github.com/bread-slices/CRUSH-DEPTH/releases/tag/look7.4) · [Look 6](https://github.com/bread-slices/CRUSH-DEPTH/releases/tag/look6)

## Made with KELD

[Explore the KELD language and toolchain](https://bread-slices.github.io/KELD/).
