# SRL KiCad Project Template

Standardized KiCad project repository and template featuring a custom SRL schematic and PCB drawing sheet and structured project folders. Dedicated folders are provided for both **KiCad 9** and **KiCad 10**.

---

## Which Setup Should I Use?

Choose **one** of the two workflows below:

- **Option 1 — Full Git Repository (Recommended):** Start a version-controlled GitHub project with pre-configured folders (`PCB_KiCad9/`, `PCB_KiCad10/`, `lib/`, `datasheets/`, `docs/`, `exports/`) and `.gitignore`. You do **not** need to install the template inside KiCad.
- **Option 2 — Local KiCad Template Only:** Install only the template folder for your KiCad version locally to create standalone projects directly inside KiCad without using the full repository structure.

---

## Option 1: Use as a GitHub Repository Template (Recommended)

1. Click the green **Use this template** button at the top right of this repository and select **Create a new repository**.
2. Name your new repository (e.g., `sensor-board-v1`) and create it.
3. **Wait ~20 seconds** for the automatic GitHub Action to complete (check the **Actions** tab). It automatically:
   - Renames the `.kicad_pro`, `.kicad_sch`, and `.kicad_pcb` files inside both `PCB_KiCad9/` and `PCB_KiCad10/` to match your repository name.
   - Removes `meta/` from both folders and deactivates the one-time setup workflow.
4. Clone your new repository locally:
   ```bash
   git clone git@github.com:<your-user-or-org>/<your-repo-name>.git
   ```
5. **Delete the KiCad version folder you are not using**, and optionally rename the remaining folder to `pcb/`.
6. Open `pcb/<your-repo-name>.kicad_pro` (or `PCB_KiCad<version>/<your-repo-name>.kicad_pro`) in KiCad.

### What to Keep vs. Delete (Option 1)

| Path | Action | Purpose |
|---|---|---|
| `PCB_KiCad9/` or `PCB_KiCad10/` | **Keep one, delete the other** | KiCad project files and `.kicad_wks` drawing sheet for your version (rename the kept folder to `pcb/` if preferred) |
| `.gitignore` | **Keep** | Ignores KiCad caches, lock files, local view settings, and auto-backups |
| `lib/` | **Keep** (optional) | Project-local symbols, footprints, and 3D models (delete if unused) |
| `datasheets/` | **Keep** (optional) | Component datasheets for parts used on this board |
| `docs/` | **Keep** (optional) | Block diagrams, calculations, and mechanical drawings |
| `exports/` | **Keep** (optional) | Local folder for Gerbers, BOMs, and fabrication outputs |
| `README.md` | **Replace** | Overwrite with documentation for your own project |

---

## Option 2: Install as a Local KiCad Template (KiCad-Only)

Expand the section matching your installed KiCad version:

<details>
<summary><strong>KiCad 9 — Local Template Setup & Usage</strong></summary>

### 1. One-Time Installation

1. Clone or download this repository as a ZIP.
2. Open **KiCad 9** and go to **Preferences > Configure Paths**.
3. Note the path listed next to `KICAD_USER_TEMPLATE_DIR` (typically `Documents/KiCad/9.0/template/`).
4. Copy **only the `PCB_KiCad9/` folder** into that `template` directory. *(Renaming the folder is optional.)*
   - **Keep inside that folder:** `meta/`, the `.kicad_pro` / `.kicad_sch` / `.kicad_pcb` files, and the `.kicad_wks` file.
   - **Ignore/delete everything else** from the downloaded repository (`PCB_KiCad10/`, `.github/`, `datasheets/`, `lib/`, `docs/`, `exports/`, etc.).

### 2. How to Start a New Project

1. In the main KiCad 9 window, go to **File > New Project from Template**.
2. Switch to the **User Templates** tab at the top of the window.
3. Select this template, click **OK**, and choose a save location and name for your new project.
4. KiCad will automatically copy and rename the project files for you.

</details>

<details>
<summary><strong>KiCad 10 — Local Template Setup & Usage</strong></summary>

### 1. One-Time Installation

1. Clone or download this repository as a ZIP.
2. Open **KiCad 10** and go to **Preferences > Configure Paths**.
3. Note the path listed next to `KICAD_USER_TEMPLATE_DIR` (typically `Documents/KiCad/10.0/template/`).
4. Copy **only the `PCB_KiCad10/` folder** into that `template` directory. *(Renaming the folder (for example to `SRL_Template`) is optional, but recommended since the folder name will be used as the template name in KiCad.)*
   - **Keep inside that folder:** `meta/`, the `.kicad_pro` / `.kicad_sch` / `.kicad_pcb` files, and the `.kicad_wks` file.
   - **Ignore/delete everything else** from the downloaded repository (`PCB_KiCad9/`, `.github/`, `datasheets/`, `lib/`, `docs/`, `exports/`, etc.).

### 2. How to Start a New Project

1. In the main KiCad 10 window, go to **File > New Project**.
2. Switch to the **User Templates** tab at the top of the window.
3. Select this template, click **OK**, and choose a save location and name for your new project.
4. KiCad will automatically copy and rename the project files for you.

</details>

---

## Configuring Your Title Block in KiCad

1. Open the **Schematic Editor** (and later the **PCB Editor**).
2. Go to **File > Page Settings**.
3. Fill in the project-specific fields (**Title**, **Revision**, **Issue Date**, and **Comment1 (=Author)** lines) so they populate the title block automatically.
4. **Do not delete or rename the `.kicad_wks` file** inside your project folder.

---

## Note

This template is as sparse as possible to allow adaptability to all projects.

---

## Credits

- **Template & Custom Drawing Sheet Design:** Thierry Robin Marti (B.Sc. Student)
- **Date:** December 2026
