# Free Game Assets

An engine-agnostic free-asset catalog for games on any platform — browser, mobile, desktop, and console. Curated sources for audio, music, textures, 2D sprites, and 3D models, license rules, and asset-creation skills. Works with Godot, Unreal, Unity, Phaser, or any framework. Researched for a 3D action game but applies to any project — 3D action, top-down shooter, card game, incremental, or future titles. A short CC0-first list that reads as one coherent art direction, not a grab-bag.

Source pages were checked 29 November 2026. This is not legal advice: the license on the file you download decides it, because several catalogs are per-asset and several "free" grants still bar redistribution or paid use.

## The stack (CC0-first)

| Need | Source | License |
|---|---|---|
| Rigged characters, modular env | KayKit (kaylousberg.itch.io), Kenney (kenney.nl) | CC0 |
| Low-poly kits | Quaternius (quaternius.com) | CC0 or QAL per pack |
| PBR textures | Poly Haven (polyhaven.com), ambientCG (ambientcg.com) | CC0 |
| Stylized textures | 3DTextures.me | CC0 (4K is Patreon) |
| HDRIs (lighting) | Poly Haven | CC0 |
| SFX | Kenney | CC0 |
| Music | Incompetech (incompetech.com) | CC-BY |
| Particles / UI | Kenney Particle Pack, Splat Pack, UI Packs | CC0 |
| Toon shaders | Godot built-in Toon, Cartoon Toon Shader | MIT / CC0 |
| Fonts | Lilita One, Nunito (Google Fonts) | SIL OFL 1.1 |

## Source reports

- [2D Sprites](2d-sprites.md) — free 2D sprites and sprite sheets
- [3D models](3d-models.md) — free commercial 3D models and rigs
- [Textures & materials](textures-materials.md) — PBR/HDRIs and stylized textures
- [Audio](audio.md) — SFX and music by license
- [Shaders, VFX & UI](shaders-vfx-ui.md) — toon shaders, particles, fonts, UI

Each report is the full source list with URLs and per-site license notes. Read the one that matches the asset you need.

## Create assets

Asset-creation skills for building your own art, audio, and 2D/3D content are documented in [Create assets](create-assets.md) (coming; currently being built on the top-down-shooter repo).

## License rules (the part that matters)

**CC0 allows a paid game and needs no credit.** KayKit free tiers, Kenney asset pages, Poly Haven, ambientCG, 3DTextures.me, the Cartoon Toon Shader, and Kenney's particle/UI packs. You still may not claim authorship. Kenney's and Poly Haven's logos and site copy stay reserved. KayKit's "do not resell unmodified copies" request sits on top of CC0.

**CC-BY needs a visible credit.** Incompetech's line is the track title, then `"Kevin MacLeod (incompetech.com)"`, `"Licensed under Creative Commons: By Attribution 4.0"`, and `https://creativecommons.org/licenses/by/4.0/`, once per title. A credits screen does not stop Content ID on a stream.

**OFL fonts** may ship inside the game if you include the copyright line and `OFL.txt` and do not sell the font alone.

**Leave NC, ND, SA, and GPL out.** Freesound CC-BY-NC/Sampling+, Sketchfab NC/ND/SA, Shadertoy CC-BY-NC-SA 3.0, FreePBR (paid), ShareTextures "Custom CC0" (no republish), HDRMaps (royalty-free, not CC0). Mixkit effects allow games; Mixkit music does not.

**The license is on the file.** Poly Pizza, Sketchfab, OpenGameArt, Freesound, the Godot Asset Library, and Godot Shaders are per submission — verify each file you download. Sketchfab "Free Standard" is not CC0. Quaternius QAL forbids redistributing as an asset pack. Sonniss forbids redistributing as SFX. Pixabay items from 9 Jan 2019 onward use the Content License (no standalone resale); older items are CC0.

## Per game type

- **3D action** — full 3D stack: KayKit models + animations + dungeon, Poly Haven HDRI, 3DTextures.me stylized set, Kenney SFX/particles, Incompetech music, toon shader + fonts.
- **Top-down shooter** — Kenney 2D sprite/particle packs + Impact Sounds + fonts + (optional) Incompetech music.
- **Card / UI-heavy game** — Kenney UI packs + fonts + SFX.
- **Incremental (HTML/JS)** — UI + fonts + SFX only; keep the bundle small.

## Download-first for a new 3D action game

1. **Hero** — KayKit Adventurers (rigged characters + weapons, glTF/FBX/OBJ).
2. **Combat clips** — KayKit Character Animations (161 humanoid clips on Rig_Medium).
3. **Environment** — KayKit Dungeon Pack (200+ modular pieces); Kenney Prototype Kit for blockout.
4. **Textures** — 3DTextures.me stylized set at 1024 (color, normal, roughness, AO), lit by one 1–2K Poly Haven HDRI.
5. **SFX + music** — Kenney Impact Sounds; Incompetech Modern/Retro pack (with a credits screen).
6. **Fonts + particles** — Lilita One (titles) + Nunito (HUD), each with `OFL.txt`; Kenney Particle Pack + Splat Pack; a toon shader + outline on meshes.

Full URLs are in the source reports.
