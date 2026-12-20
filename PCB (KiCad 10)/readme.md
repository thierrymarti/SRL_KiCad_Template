# Company KiCad Project Template

Standardized KiCad project template featuring custom SRL schematic and PCB drawing sheet.

---

## 1. One-Time Installation (How to Add This Template to KiCad)

1. Open KiCad and go to **Preferences > Configure Paths**.
2. Note the path listed next to `KICAD_USER_TEMPLATE_DIR` (typically `Documents/KiCad/<version>/template/`).
3. Copy this entire folder into that `template` directory.
   > **Note:** Make sure the `meta/` subfolder and the `.kicad_wks` file remain inside this folder.

---

## 2. How to Start a New Project

1. In the main KiCad window, go to **File > New Project from Template**.
2. Switch to the **User Templates** tab at the top of the window.
3. Select this template, click **OK**, and choose a save location and name for your new project.
4. KiCad will automatically copy and rename the project files for you.

---

## 3. Configuring Your Title Block

1. Open the **Schematic Editor** (and later the **PCB Editor**).
2. Go to **File > Page Settings**.
3. Fill in the project-specific fields (**Title**, **Revision**, **Issue Date**,  and **Comment1 (=Author)** lines) so they populate the title block automatically.
4. **Do not delete or rename the `.kicad_wks` file** inside your project folder.

---

## Credits

* **Template & Custom Drawing Sheet Design:** Thierry Robin Marti (B.Sc. Student)
* **Date:** December 2026
