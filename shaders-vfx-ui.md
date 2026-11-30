Godot 4 can take these directly. Shaders have to be Godot’s own `.gdshader` language (Godot 4.7 is the current stable docs). PNG and flipbook sheets are ordinary textures: put them on a `GPUParticles3D` quad with Billboard set to Particle Billboard. Unity and Unreal shader graphs do not drop in.

For a phone build, develop on the Mobile renderer. The Compatibility renderer is the wider net for old phones and the web, and it has no particle trails. A full-screen paper pass works on all three renderers and costs fill-rate. Anything that needs the normal buffer is Forward+ only.

Commercial use below means the license text I opened allows a paid game. CC0 needs nothing. MIT means keep the notice. CC-BY means a credit line. SIL Open Font License means you may sell the game with the font inside it, and you ship the copyright line plus `OFL.txt` with the build. I did not download every zip.

## Shaders

- **Godot’s built-in toon**
  - URL: https://docs.godotengine.org/en/stable/classes/class_basematerial3d.html
  - License: engine, MIT (https://godotengine.org/license)
  - What it provides: `StandardMaterial3D` diffuse mode Toon and specular mode Toon. Roughness softens the lighting cut. No download.
  - Quality/style fit: the fastest flat low-poly shade. No ink outline and no paper grain.
  - Caveats: an outline is a second pass you add yourself. Toon here is a lighting cutoff, not halftone.

- **Godot Shaders**
  - URL: https://godotshaders.com/ — license https://godotshaders.com/license/ — FAQ https://godotshaders.com/faq/
  - License: per post. Submitters pick CC0, MIT, or GPL v3. A “Shadertoy port” does not grant a new license; Shadertoy’s default is CC BY-NC-SA 3.0.
  - What it provides: copy-paste Godot shader code, including the paper shaders below.
  - Quality/style fit: the right catalog for a paper or toon look, after you filter.
  - Caveats: GPL v3 is a poor fit for a closed-source game. CC BY-NC-SA is non-commercial and share-alike. The license covers shader code only; screenshots, videos, and textures in those images are not included. The about page still says only CC0, MIT, and GPL v3, while the license page adds the Shadertoy case. Godot 3 posts use `.shader` and `hint_color`; Godot 4 wants `.gdshader` and `source_color` (https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html).

- **Manga Screentone Toon Shader**
  - URL: https://godotshaders.com/shader/manga-screentone-toon-shader-dots-lines-crosshatch/
  - License: MIT. Keep the notice in the shader. Commercial use is allowed.
  - What it provides: a spatial shader. Two-tone cel shading with dots, lines, or crosshatch in screen pixels, so the pattern stays a constant print size.
  - Quality/style fit: the closest per-mesh match to printed paper on low-poly models.
  - Caveats: one `DirectionalLight3D` is the intended light. Tested by the author in Godot 4.7 on Forward+, Mobile, and Compatibility. Written with AI assistance. Demo repo linked from the page: https://github.com/johnisking/godot-manga-screentone

- **Manga Screentone Post-Process**
  - URL: https://godotshaders.com/shader/manga-screentone-post-process-dots-lines-crosshatch-ink-outlines/
  - License: MIT. Same notice requirement.
  - What it provides: one full-screen `ColorRect`. Flat tone steps, screentone, a paper color, and ink edges from brightness.
  - Quality/style fit: turns the whole frame into a printed page, including UI if the rect sits above it.
  - Caveats: author tested Godot 4.7 Forward+ only. It samples the screen several times, so it is the expensive way to get this look on a phone. Edges come from brightness, so texture detail can outline too.

- **Comic Book Shader for Godot**
  - URL: https://fcidade.itch.io/comic-godot-shader-free
  - License: CC0, stated on the page and in `LICENSE.txt` in the zip. Credit is optional.
  - What it provides: halftone or hatch materials, a pen-pressure outline, and a screen pass with posterization, print misregistration, paper color, and grain. Godot 4.x. The material and outline are stated to work on Compatibility, Mobile, and Forward+. Direct zip, about 208 KB for the project.
  - Quality/style fit: the strongest ready-made paper look. Flat color, ink, and print grain on 3D meshes.
  - Caveats: the full-screen pass is extra fill-rate. The example graveyard uses Kenney models under their own CC0 file. Ambient light is ignored on purpose.

- **Cartoon Toon Shader for Godot 4**
  - URL: https://lowendplay.itch.io/cartoon-toon-shader-for-godot-4
  - License: CC0. No credit required.
  - What it provides: a flat toon plus outline, a small low-poly water shader, and helper nodes. Tested by the author in Godot 4.7, Forward+. Zip is about 13 KB.
  - Quality/style fit: made for low-poly cartoon models. Flat and graphic. No halftone.
  - Caveats: Mobile and Compatibility were not tested by the author. Built for a single sun. Omni and spot lights look wrong. Transparent materials are unsupported.

- **REEBOO Stylized VFX Free Sample**
  - URL: https://godotengine.org/asset-library/asset/5561 — paid set https://reebo0.itch.io/stylized-vfx-godot
  - License: MIT for the free sample.
  - What it provides: three Godot 4 effects built from shaders and GPU particles: Hit Spark, Sword Slash, Pickup Sparkle. Under 100 particles each. Requires Godot 4.4 or newer, Forward+ or Mobile.
  - Quality/style fit: stylized combat juice for an action game. Preview it before you commit; the page does not describe a paper texture.
  - Caveats: three effects only. The 25-effect pack is paid. Compatibility renderer is not supported. Glow is recommended. Code was written with an AI assistant. Visuals are procedural.

- **VFX 2D Free**
  - URL: https://godotengine.org/asset-library/asset/5496 — itch https://heyheythere.itch.io/vfx-2d-free
  - License: CC BY 4.0. Credit line is specified on the page. Commercial use is allowed.
  - What it provides: explosion, smoke, spark, and a looping fire. Each is one shader on one 2D node. Godot 4.3 through 4.7, all three renderers, including mobile and web.
  - Quality/style fit: flat, with a pixel mode. Useful as HUD juice. These are 2D nodes, so they do not sit in the 3D world by themselves.
  - Caveats: attribution required. The 16-effect version is a separate itch product. Page says code and text were made with AI assistance.

## Particle and flipbook textures

Godot 4 flipbook setup, stable 4.7 docs: https://docs.godotengine.org/en/stable/tutorials/3d/particles/process_material_properties.html. Billboard mode Particle Billboard, set H/V frames, then set Animation Speed above 0 on the process material. A speed of 1 plays the sheet once per particle lifetime.

- **Kenney Particle Pack**
  - URL: https://kenney.nl/assets/particle-pack — Godot 4.1 package https://godotengine.org/asset-library/asset/784
  - License: CC0 on the pack page. Site-wide confirmation: https://kenney.nl/support. No attribution required.
  - What it provides: 80 sprites at 512×512 for particles, light cookies, and shaders. Direct zip, no account. The Asset Library package is the same art, prepacked for Godot.
  - Quality/style fit: circles, stars, and streaks tint cleanly into flat low-poly hits. Soft puffs are rounder than paper.
  - Caveats: shapes only. You build the particle systems.

- **Kenney Smoke Particles**
  - URL: https://kenney.nl/assets/smoke-particles
  - License: CC0.
  - What it provides: 70 smoke and explosion sprites. Released 2014.
  - Quality/style fit: cartoon smoke. Fine at low opacity and a flat tint. Less “cut paper” than the splat pack.
  - Caveats: same as the particle pack. Older art, still listed as CC0.

- **Kenney Splat Pack**
  - URL: https://kenney.nl/assets/splat-pack
  - License: CC0.
  - What it provides: 30 splat textures. Released 2022.
  - Quality/style fit: hard-edged blots read as ink or paper stamps on a low-poly hit.
  - Caveats: decal-like stamps, not animated flipbooks.

- **Kenney, everything else on those asset pages**
  - URL: https://kenney.nl/assets/series:VFX
  - License: CC0 for every game asset on the asset pages, per the support page.
  - What it provides: the VFX series index, including the packs above.
  - Quality/style fit: consistent flat vector look.
  - Caveats: the paid All-in-1 bundle is a convenience download of the same free files (https://kenney.itch.io/kenney-game-assets). You do not need it.

- **Raffaele Picca particle and VFX textures**
  - URL: https://github.com/RPicster/Godot-particle-and-vfx-textures
  - License: CC0. README and `LICENSE` both say so. No attribution required.
  - What it provides: glows, flares, and soft particle shapes at 1024, 256, and 64, black-and-white and alpha. Direct GitHub zip.
  - Quality/style fit: soft additive sparks and lens-style glows. Tint them and keep them small so they do not turn the game photoreal.
  - Caveats: there is a Godot demo in the repo. I could not confirm its Godot version: `project.godot` is not at the repository root. Use the PNGs in a Godot 4 `GPUParticles3D`. The repo dates from 2020.

- **Brackeys’ VFX Bundle**
  - URL: https://brackeysgames.itch.io/brackeys-vfx-bundle
  - License: the page says CC0, including commercial use, no attribution. It is a remix of Kenney, Picca, Thomas Iché, and CodeManu.
  - What it provides: particle textures, flipbooks, and spritesheets used in a Godot VFX video. Direct itch download.
  - Quality/style fit: mixed. Kenney shapes fit. Iché’s sheets are photographic smoke and fire.
  - Caveats: it is a repackage. CodeManu’s own page disagrees with itself on the license (next entry). Prefer the original Kenney and Picca zips when the sheet came from them.

- **Unity Labs VFX flipbooks (Thomas Iché)**
  - URL: https://unity.com/blog/engine-platform/free-vfx-image-sequences-flipbooks
  - License: the live page says CC0 and “use them in your projects.”
  - What it provides: smoke, cloud, flame, and explosion sequences as flipbook sheets plus EXR and TGA frame zips. Engine-agnostic textures.
  - Quality/style fit: photographic fire and smoke. A weak paper fit unless you posterize and crush the palette.
  - Caveats: I confirmed the page text and the list of download links. I did not download each zip. Skip the Unity Image Sequencer. Prefer the smaller TGA sheets over HDR EXR on mobile. These are not a Unity-engine lock on the page I read.

- **Free Retro 3D Effects**
  - URL: https://cs5475.itch.io/free-retro-3d-effects
  - License: CC0. No credit required.
  - What it provides: six effects (explosion, smoke, flame, hit spark, magic burst, ground aura). Each is a 4×4 sheet, 128×128, with soft, 1-bit, and grey-for-tint copies, plus JSON. Godot 4 scenes use `AnimatedSprite3D`. Author says they load in Godot 4.6.
  - Quality/style fit: chunky low-poly and N64/PS1, not stationery paper. The 1-bit copies read as graphic stamps and stay cheap on a phone.
  - Caveats: six effects. Scenes are billboard sprites, not `GPUParticles3D`. Page says procedural drawing, no image-generation AI; code and page text had AI help. Published days before this research.

- **PVFX Foundry**
  - URL: https://nerijs.itch.io/pvfx-foundry
  - License: CC0 for the sprite sheets and metadata. Credit is optional.
  - What it provides: 253 pixel-art effects, grid sheets plus JSON (frame timing, pivots). A browser studio can recolor and export. Zip is about 28 MB. Nearest filtering.
  - Quality/style fit: pixel art, so it matches a low-poly game only if you already use chunky pixels. The “strict” binary-alpha versions are flatter and more graphic.
  - Caveats: not Godot scenes. You slice the sheets. Author disclosure: AI assisted the tool and some complex effects. Sheets are still marked CC0.

- **CodeManu Free VFX Asset Pack**
  - URL: https://codemanu.itch.io/vfx-free-pack
  - License: conflict. The description says public domain, personal and commercial, no credit. The itch Asset license field says Creative Commons Attribution 4.0. A comment on the page points out that mismatch, and the author did not correct the description.
  - What it provides: 22 pixel-art effects, spritesheets at 30 and 60 fps, plus frames and GIFs. About 90 MB.
  - Quality/style fit: pixel combat effects. Same pixel caveat as PVFX.
  - Caveats: because the two license strings disagree, keep a CC BY credit if you ship them. I would not treat this as clean CC0.

## Fonts

Godot 4 imports TTF, OTF, WOFF, and WOFF2 as dynamic fonts, and they stay sharp when resized: https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html. Download the files and ship them inside the game. Do not call Google’s web API from a mobile build.

- **Google Fonts**
  - URL: https://fonts.google.com/ — FAQ https://fonts.google.com/faq — files also at https://github.com/google/fonts
  - License: per family. The FAQ says every family is free and may be sold inside a product. Most are SIL OFL 1.1. Some are Apache 2.0 or the Ubuntu Font License. The zip contains the license file. OFL rules for bundling: https://openfontlicense.org/how-to-use-ofl-fonts/
  - What it provides: the practical font library. Direct family downloads.
  - Quality/style fit: pick a heavy display face for titles and a rounded sans for HUD.
  - Caveats: OFL lets you embed the font in a proprietary game. You still ship the copyright statement and the OFL text with the app. Do not sell the font by itself. If you modify a font, you cannot keep a Reserved Font Name. A credits screen is optional and does not replace `OFL.txt`. Check the family page, not the site banner.

- **Families whose OFL files I opened**, all commercial-OK under that license:
  - Lilita One, chunky display. Reserved Font Name “Lilita”. https://fonts.google.com/specimen/Lilita+One — https://github.com/google/fonts/blob/main/ofl/lilitaone/OFL.txt
  - Baloo 2, soft rounded display and UI. No reserved name in the copyright header. https://github.com/google/fonts/blob/main/ofl/baloo2/OFL.txt
  - Nunito, many weights, readable HUD. https://fonts.google.com/specimen/Nunito — https://github.com/google/fonts/blob/main/ofl/nunito/OFL.txt
  - Patrick Hand, handwritten. https://github.com/google/fonts/blob/main/ofl/patrickhand/OFL.txt
  - Style fit: Lilita One or Baloo 2 for titles, Nunito for buttons, Patrick Hand for notes and paper scraps.
  - Caveats: Lilita One’s reserved name matters only if you edit and rename the font file.

- **Kenney Fonts**
  - URL: https://kenney.nl/assets/kenney-fonts — index https://kenney.nl/assets/tag:font
  - License: covered by the site-wide CC0 statement on https://kenney.nl/support. The fonts page itself did not show a CC0 badge in the text I fetched, unlike the particle pages. Open the `License.txt` in the zip before you ship.
  - What it provides: a small font pack. Kenney’s All-in-1 file list counts it as 15 font files. I could not see the file names on the page.
  - Quality/style fit: Kenney’s usual blocky game lettering, which matches their UI art.
  - Caveats: file list unverified from the page alone. CC0 would mean no OFL notice, which is simpler than Google Fonts if the zip’s license file agrees.

## UI

- **Kenney UI Pack**
  - URL: https://kenney.nl/assets/ui-pack
  - License: CC0 via the support page. This pack page’s fetched text did not repeat the license line.
  - What it provides: the general button, panel, and slider set. Remade as 2.0.
  - Quality/style fit: clean vector UI. Easy to recolor toward paper and ink.
  - Caveats: confirm the license file in the zip. Nine-slice the panels in a Godot `StyleBoxTexture`.

- **Kenney UI Pack – Adventure**
  - URL: https://kenney.nl/assets/ui-pack-adventure
  - License: CC0, printed on the pack page. 130 files. Released 2024.
  - What it provides: buttons, panels, and sliders in an adventure style.
  - Quality/style fit: closer to a stylized action game than the sci-fi UI pack.
  - Caveats: still flat vector UI, so pair it with a handwritten font if you want paper.

- **Kenney Input Prompts**
  - URL: https://kenney.nl/assets/input-prompts — guide https://kenney.nl/knowledge-base/game-assets-2d/using-input-prompts
  - License: CC0 on the pack page and in the guide.
  - What it provides: about 1,500 keyboard, mouse, touch, and controller glyphs, PNG and SVG, including touch gestures. Version 1.5a.
  - Quality/style fit: white glyphs that you tint. Touch icons matter on mobile. They are UI chrome, not paper.
  - Caveats: CC0 does not grant trademark rights in the console marks. Kenney’s guide, dated 18 March 2026, says a platform can still reject the icons, and you should follow that platform’s rules. Godot rasterizes SVG on import (https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html), so set a large import scale rather than expecting a live vector.

- **Game-icons.net**
  - URL: https://game-icons.net/ — terms https://game-icons.net/about.html
  - License: CC BY 3.0. Commercial use is allowed. Credit the author, for example “Icons made by {author}. Available on https://game-icons.net”.
  - What it provides: thousands of black SVG and PNG game symbols. Direct download, including zip builds of the whole set.
  - Quality/style fit: single-color silhouettes that recolor into ink stamps. Better game-HUD fit than a general app icon set.
  - Caveats: attribution is required and is per author. The GitHub license file (https://github.com/game-icons/icons/blob/master/license.txt) marks a few contributors CC0 and the rest CC BY 3.0. I read that file through search, not as a raw download.

- **Font Awesome Free**
  - URL: https://fontawesome.com/license/free — download via https://github.com/FortAwesome/Font-Awesome
  - License: icons as SVG and JS are CC BY 4.0. Icon font files are SIL OFL 1.1, with Reserved Font Name “Font Awesome”. Other code is MIT. Their page says you may embed it in a commercial mobile app, and you should not strip the attribution comments already in the files.
  - What it provides: a large general icon set, including a font Godot can import.
  - Quality/style fit: standard app icons. Weak paper fit. Fine for settings and pause if you recolor them.
  - Caveats: do not put “Font Awesome” in the game’s name. Brand icons are trademarks and should only refer to that brand. Their page treats OFL as needing attribution; SIL’s own FAQ treats a credit line as optional and the bundled license text as required. Follow Font Awesome’s page for their files.

- **Material Symbols**
  - URL: https://fonts.google.com/icons — license statement https://github.com/google/material-design-icons — guide https://developers.google.com/fonts/docs/material_symbols
  - License: Apache 2.0. The README says you may use them in products, and an about-screen credit is appreciated and not required. If you redistribute the font files, keep the Apache license text.
  - What it provides: outlined, rounded, and sharp icons as SVG, PNG, and variable fonts. Material Icons, the older set, is no longer updated.
  - Quality/style fit: geometric product icons. Useful, not papery. Rounded is the softer of the three.
  - Caveats: I did not verify that Godot 4.7 exposes every variable-font axis. The safe path is individual SVGs imported at a large size. Do not load these from Google’s servers in the shipped game.

## Godot Asset Library, as a shelf

- URL: https://godotengine.org/asset-library/asset
- License: per asset. The listing shows the license on the card. I saw MIT, Apache-2.0, GPL, and Proprietary side by side on 28 November 2026.
- What it provides: in-editor installs, including the Kenney particle package, REEBOO, and VFX 2D Free above.
- Quality/style fit: depends on the asset. Read the card.
- Caveats: “free” on this shelf is not one license. Skip Proprietary and GPL unless you mean to comply with them. PopcornFX, on that same front page, is marked Proprietary. Install from the editor’s AssetLib dock when you can. The website is the catalog.

## Best first stops

1. Set `StandardMaterial3D` to Toon, then download Kenney’s Particle Pack, Splat Pack, and UI Pack – Adventure (CC0, direct zips) and build hits from flat stamps.
2. For the paper look, drop in the Comic Book Shader (CC0, all three renderers) or the Manga Screentone material (MIT, already tested on Mobile).
3. Ship Lilita One or Baloo 2 plus Nunito from Google Fonts, and put each family’s `OFL.txt` in the build.