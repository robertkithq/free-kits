# Robert's Free 1-Click Starter Kits (`@robertkithq`)

Welcome! Every kit in this repo matches a 60-second breakdown on **[@robertkithq](https://instagram.com/robertkithq)** — built so you can test a free AI tool or open-source repo in **under 5 minutes**, with zero coding headaches.

## Kits Index

| Episode | Kit | What it does | Link |
| :--- | :--- | :--- | :--- |
| **EP 01** | **Sculta 3D Starter** | Generate clean 3D props & rooms in 0.2s from plain text (1.7 MB CLI, no heavy install) | [Open Kit →](./ep01-sculta-3d-starter/) |
| **EP 02** | **Sketch to 3D print** | Turn a sketch into an editable cable clip with Claude and OpenSCAD. | [Copy the prompts →](#ep-02--sketch-to-3d-print) |
| **EP 07** | **WrapYourGit** | See your year on GitHub as a city. | [Build your city →](#ep-07--wrapyourgit) |

## EP 02 · Sketch to 3D print

Start with a cable clip. Measure your cable across its widest point. A sketch helps, but the diameter is enough to start.

1. Open [Claude](https://claude.ai/), attach your sketch if you have one and paste the prompt below. Replace 4 mm with your measurement.
2. Paste the returned code into [OpenSCAD](https://openscad.org/). Preview with F5. Check that the slot opens all the way through and the base sits flat.
3. Render with F6, export as STL, then check the dimensions and layers in your slicer. Print one test piece before making more.

**Starter prompt**

> Make a one-piece C-shaped cable clip for a 4 mm cable with a flat base. Give me plain OpenSCAD code. Put cable diameter, clearance, slot width, wall thickness and base thickness at the top in millimeters. Explain how each changes the fit. Ask me about missing dimensions before guessing. Keep the shape connected and printable without supports.

**Too tight?**

> Increase the inside diameter by 0.4 mm. Keep the slot width and wall thickness unchanged. Show the updated code and tell me which dimensions changed.

Previewing checks the shape. Test the fit on a spare cable before using it.

## EP 07 · WrapYourGit

1. Open [WrapYourGit](https://wrapyourgit.com) and enter your GitHub username, without the @.
2. Pick the year you want to revisit and play the recap. Each building represents a day.
3. Find a tall building. Look up that date on your GitHub contribution calendar. What were you working on that day?

**Quiet skyline?** Start with your public username. Private work may be missing. Review the permissions before signing in to include private contribution counts.

[Created by habibiahmada](https://github.com/habibiahmada/wrapyourgit). The desk city in the episode is an illustration.

*New starter kits are added here every week as new episodes drop.*

---

### Want a tool or repo broken down next?
Follow **[@robertkithq](https://instagram.com/robertkithq)** on Instagram, TikTok, or YouTube and comment the tool name on any video!

