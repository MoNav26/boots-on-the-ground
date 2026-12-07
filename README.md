# Boots on the Ground

An archaeological field-survey and excavation simulation game set across five ancient concessions—**Gandhāra**, **Rome**, **Egypt**, **Mesopotamia**, and **Greece**—playable directly in the browser with zero build steps or external dependencies.

> **Walk the ground with your eyes down, and it will start handing you pottery. Where the pottery thickens, something is under you.**

---

## Highlights

- **Dual 2D Top-Down & 2.5D Isometric Diorama Views**
  - Switch seamlessly at any time between the classic **Top-Down Survey View** and a full-bleed **Age of Empires II-style 2.5D Isometric View** (`I`), with 3D terrain relief, directional hillshading, shimmering rivers, coursed stone ruins, multi-tiered stupas, regional villages, and sunken stratigraphic excavation pits.
  - Every located site in the **Bound Notebook** also features an interactive **2.5D Cutaway Diorama Plate** with exposed geological strata, drag-to-orbit camera, relief scaling, buried-plan preview, and standing-walls reconstruction.
- **Authentic Archaeological Method**
  - **Fieldwalking & Surface Survey**: Walk transects, spot surface scatters, and log sites once density thickens.
  - **Gridded Collection & Geophysics**: Grid squares for artifact density maps and push the magnetometer/resistivity meter to reveal buried walls and kilns.
  - **Trial Trenches & Stratigraphy**: Cut narrow test trenches through real stratigraphic deposits (*ploughsoil, hillwash, tumble, occupation, makeup, burnt, earlier, natural*).
  - **Open-Area Excavation & Consolidation**: Expand square by square, manage crew workmen, wash and date finds at camp, write short reports and monographs, present at conferences, and leave finished monuments standing clear.
- **Five Distinct Concessions**
  - **Gandhāra** — stupas, monasteries, towns, kilns, and rock shelters along frontier river terraces.
  - **Rome** — villas, forums, forts, bathhouses, and farmsteads in a western provincial valley.
  - **Egypt** — temples, tombs, settlements, and desert shrines between the black land and the red.
  - **Mesopotamia** — tells, ziggurats, workshops, and canal-side villages.
  - **Greece** — sanctuaries, poleis, cemeteries, and watchtowers.
- **Living Landscape & Seasonal Economy**
  - Dynamic day/night cycle, weather and seasonal river flooding, living villages that remember how you treat them, nocturnal looters threatening unguarded digs, crew wages, permits, equipment wear, and multi-slot `localStorage` saves (+ JSON export/import and Sandbox mode).

---

## Controls

| Input | Action |
| :--- | :--- |
| `W` `A` `S` `D` / Arrow keys | Walk (`Shift` to jog) |
| `E` `C` `G` `T` `X` | Survey · Collect · Geophysics · Trench · Open area |
| `Space` | Peg a trench, open a square, or hold to dig |
| `I` | Toggle **2.5D Isometric Diorama** ↔ **2D Top-Down** |
| `Q` / `Z` (or Right-drag / `Shift`-drag) | Rotate / orbit the 2.5D camera |
| `H` / Scroll wheel | Cycle terrain relief (`0.8×`, `1.35×`, `2.0×`) / Zoom |
| `Tab` / `[` `]` | Cycle ground overlays (Density / Geophysics) · filter materials |
| `R` / `V` / `F` | Assign or recall crew · Ask at a village · Plant a torch |
| `N` / `Esc` | Open Bound Notebook (Sites) · Camp & Pause |
| `M` | Toggle procedural Web Audio soundscape |

Touch controls (drag to walk, tap Field Satchel for tools, context action buttons) are built in for tablets and mobile browsers.

---

## Included Documentation

- [Boots on the Ground - Field Manual.pdf](Boots%20on%20the%20Ground%20-%20Field%20Manual.pdf)
- [Boots on the Ground - Field Manual supplement - the new look.pdf](Boots%20on%20the%20Ground%20-%20Field%20Manual%20supplement%20-%20the%20new%20look.pdf)
- [Boots on the Ground - Style Sheet.pdf](Boots%20on%20the%20Ground%20-%20Style%20Sheet.pdf)

---

## Playing Locally

Simply open `index.html` in any modern web browser—everything (engine, procedural terrain, sprites, Web Audio soundscape, and UI) is self-contained in a single HTML file.
