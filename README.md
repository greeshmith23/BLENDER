
# 🌷 Man with a Flower: Blender 3D Scene

A 3D character scene made in **Blender** for the Computer Graphics course (AIE23106, Semester 7). It shows a realistic human character holding a hand-modelled **tulip**, posed and animated with a rigged skeleton. The flower is also kept in its own file, so you can reuse it in other scenes.

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `man_with_a_flower.blend` | Main scene: a rigged human character holding a tulip, with a pose animation, ground planes and props |
| `tulip.blend` | The tulip on its own, with its own camera, sun light and world setup |

---

## 🎬 Scene Breakdown

### `man_with_a_flower.blend`
- **Character:** human model made in **MakeHuman** and imported into Blender
  - Body, eyebrows, eyelashes, hair (`short04`), casual suit (`male_casualsuit01`) and shoes (`shoes06`)
  - Skin, eye, clothing and hair textures, plus a normal map for the suit
- **Rig:** `CMU compliant skeleton` armature
- **Animation:** `ManTulipPoseAction`, the keyframed pose of the man holding the tulip
- **Flower:** the tulip from `tulip.blend`
- **Environment:** ground or backdrop planes and simple cube props, lit by an HDRI world (`forest.exr`)

### `tulip.blend`
- **Tulip mesh** with three materials:
  - `TulipPetal`: petals
  - `TulipCenter`: inner part of the flower
  - `TulipGreen`: stem and leaves
- Daisy materials (`DaisyPetal`, `DaisyCenter`, `DaisyGreen`) kept from an earlier version of the project
- Scene setup: **Camera**, **Sun** light and **World**

---

## 🛠️ Tools & Tech

- **Blender 5.2**, rendered with the **EEVEE** engine
- **MakeHuman** for the base character, its clothes and its textures
- **CMU skeleton** for rigging and posing
- **Shader nodes** for the materials

---

## 🚀 How to Open

1. Install **Blender 5.2 or newer** from [blender.org](https://www.blender.org/download/).
   > These files were saved in Blender 5.2. Older versions may not open them correctly.
2. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
3. Open `man_with_a_flower.blend` or `tulip.blend` in Blender.
4. Press **Space** to play the animation, or **F12** to render a frame.

---

## ⚠️ Note on Textures

The character's textures were linked from a local MakeHuman folder (`Makehuman/textures/`) and are **not packed** into the `.blend` file. If the character turns up **pink or untextured**, do one of these:

- **Option A (recommended, done before uploading):** in Blender go to **File → External Data → Pack Resources** and save, so the textures are stored inside the `.blend` file.
- **Option B:** add a `textures/` folder to this repo with the files listed below, then use **File → External Data → Find Missing Files** and point it to that folder.

Texture files the scene needs:
```
middleage_lightskinned_male_diffuse2.png
male_casualsuit01_diffuse.png
male_casualsuit01_normal.png
short04_diffuse.png
shoes06_diffuse.png
eyebrow012.png
eyelashes02.png
brown_eye.png
forest.exr
```

---

## 📸 Preview

<!-- Add a render here: save one with F12 → Image → Save As, then upload it to the repo -->
![Render preview](renders/preview.png)

---

## 👤 Author

**Jayavardhan Reddy Munagala**
B.Tech, Artificial Intelligence & Data Science
Amrita Vishwa Vidyapeetham, Bengaluru

---

## 📄 License

This project was made for academic purposes. The MakeHuman assets fall under the [MakeHuman license](http://www.makehumancommunity.org/content/license.html) (CC0 for exported assets).
