# EP 01 — Sculta 3D Starter Kit

Build clean 3D props, desks, and rooms in **0.2 seconds** using a single lightweight command — no 950 MB install required.

## 1-Click Quickstart

Make sure you have Node.js installed, then run:

```bash
# 1. Create a tiny starter scene
cat << 'EOF' > desk.sculta
top = box(1.4, 0.06, 0.7) | bevel(0.01) | at(0, 0.75, 0)
leg_fl = box(0.06, 0.75, 0.06) | at(-0.62, 0.375, 0.28)
leg_fr = box(0.06, 0.75, 0.06) | at(0.62, 0.375, 0.28)
leg_bl = box(0.06, 0.75, 0.06) | at(-0.62, 0.375, -0.28)
leg_br = box(0.06, 0.75, 0.06) | at(0.62, 0.375, -0.28)
scene = top + leg_fl + leg_fr + leg_bl + leg_br
EOF

# 2. Render a preview + export a ready-to-use 3D .glb model
npx -y sculta-3d eval --scene --out desk.glb --render desk_preview.png --view iso --size 1024 desk.sculta
```

## What You Get
- `desk.glb` — a watertight 3D model you can drop straight into Three.js, Blender, or any web viewer.
- `desk_preview.png` — an instant 1024px isometric preview.

---

Watch the 60s breakdown on **[@robertkithq](https://instagram.com/robertkithq)**!
