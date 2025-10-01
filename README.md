# Smart Home Automation Controller

**KiCad project** — PCB design for a Smart Home Automation Controller.

---

## Overview

This repository contains the KiCad project files, PCB layout, schematic, and a printable PDF of the board for the *Smart Home Automation Controller*. The design includes relay driver circuits and Wi‑Fi communication components (see schematic for detailed parts and net connections).

This README explains the project structure, how to open and build the board in KiCad, fabrication export steps, and housekeeping notes for contributors.

---

## Contents of this repository

Files included in the repo:

- `smart_home_automation_controller.kicad_pcb` — PCB layout file.
- `smart_home_automation_controller.kicad_sch` — KiCad schematic file.
- `smart_home_automation_controller.kicad_pro` — KiCad project file (project metadata).
- `smart_home_automation_controller.kicad_prl` — Project resource/library file (local machine/paths).
- `smart_home_automation_controller.pdf` — Printable/exported PDF of the PCB (for quick review/printing).

---

## Recommended repository files to keep

Keep the following in the repo since they are needed to reproduce and edit the project:

- `*.kicad_sch` — schematic sources.
- `*.kicad_pcb` — PCB layout.
- `*.kicad_pro` — project metadata (useful for collaborators).
- `*.pdf` (optional) — board print or notes (only include if you want a quick preview in the repo).

---

## How to open the project in KiCad

1. Install KiCad (recommended version used when designing this board was KiCAD 8.0).
2. Open KiCad and use **File → Open Project** to open the `*.kicad_pro` file in the project root.
3. Confirm library paths if KiCad prompts; update symbols/footprints if you store custom libs separately.

---

## Exporting Gerbers (for fabrication)

1. In KiCad PCB Editor (Pcbnew) go to **File → Plot** to generate Gerber files. Use the manufacturer’s recommended settings (usually RS-274X with included drill files).
2. Also export the drill file: **Plot → Generate Drill File (Excellon)**.
3. Zip the generated Gerber files and provide them to your PCB manufacturer.

---

## Generating a Bill of Materials (BOM)

- Use KiCad's **BOM** plugin or `kicad-cli` tools (or a script) to export a CSV/BOM. Verify component footprints, values, and manufacturer part numbers before ordering.
- Include a `BOM/` folder if you want to track part numbers and costs as the project matures.

---

## Fabrication & Assembly notes (examples)

- Board thickness: 1.54 mm (default) — confirm with your manufacturer.
- Surface finish: HASL / ENIG — choose based on budget and lead-free requirements.
- Silkscreen: check for overlaps with pads; keep critical markings for assembly.
- Test points: include or mark them in the schematic for easy debugging after assembly.

(Adjust the above to match your intended manufacturing choices.)

## Conclusion

This repository serves as a complete reference for designing, maintaining, and fabricating a Smart Home Automation Controller PCB using KiCad. By following the provided guidelines for file management, version control, and project documentation, collaborators and manufacturers can efficiently reproduce the design. Proper use of .gitignore, BOM tracking, and GitHub Releases ensures the project remains clean, scalable, and useful for future iterations or community contributions.