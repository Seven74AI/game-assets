Photoreal PBR libraries will not look like paper if you drop the maps in at full resolution. For a low-poly, paper-styled Godot 4 mobile game, download the small sizes (about 512–2K), use albedo plus a light normal or none, and keep roughness high. HDRIs are for lighting, not for a visible photographic sky. Godot’s `ORMMaterial3D` reads ambient occlusion in red, roughness in green, and metallic in blue, and it expects OpenGL normals (green channel up). DirectX normals need that green channel flipped. Normal maps cost extra on mobile GPUs.

Checked against each site’s own pages on 29 November 2026. This is not legal advice.

- **Name:** Poly Haven (formerly HDRI Haven, Texture Haven, and 3D Model Haven)
- **URL:** https://polyhaven.com/ — license https://polyhaven.com/license
- **License:** CC0. Commercial use, no attribution, and you may ship the files inside a product you sell. You cannot claim authorship or re-license them. Logos, example renders, and site copy are not CC0.
- **What it provides:** Seamless photoscanned PBR materials and unclipped equirectangular HDRIs. No account. A representative texture (`square_tiles`) downloads at 1K, 2K, 4K, and 8K as JPG, PNG, or EXR, with albedo, roughness, AO, displacement, metalness when needed, both OpenGL and DirectX normals, and a packed ARM map. Publishing standard is at least 8192×8192, seamless on all axes (sometimes one axis only), and some maps are non-square. A representative HDRI (`kloofendal_48d_partly_cloudy_puresky`) downloads at 1K, 2K, 4K, 8K, and 16K as `.hdr` and `.exr`. The homepage advertises HDRIs at 16K and above. HDRIs do not tile; they light the scene.
- **Quality/style fit:** Excellent scan quality, wrong look if used raw. Take the 1K JPG, the `nor_gl` normal, and the ARM map, then grade the color toward paper. A 1K–2K overcast or clear HDRI is enough to light a mobile level.
- **Caveats:** Masters are far too heavy for a phone. The site forbids scraping. Firefox with “delete cookies on close” breaks the in-browser zip. Patreon and the paid Blender add-on are optional.

- **Name:** ambientCG (the library often still called CC0 Textures)
- **URL:** https://ambientcg.com/ — license https://docs.ambientcg.com/license/
- **License:** CC0 1.0. Copy, modify, and use commercially with no attribution, including the raw files inside a game. Preview renders on the asset pages are covered too.
- **What it provides:** The widest free PBR set: materials, atlases, decals, plain photos, Substance graphs, 3D models, terrain, and HDRIs. Direct zip links, no account. Materials commonly come as 1K, 2K, 4K, and 8K JPG or PNG. `PavingStones092` also has 12K. `Paper001` stops at 4K. Recent HDRIs (`DaySkyHDRI072A`, `NightEnvironmentHDRI011`) come in 1K, 2K, 4K, 8K, 12K, and 16K. Docs describe HDRIs as unclipped equirectangular panoramas, so they are not surface tiles. Several material pages say the color map was reprocessed for better tiling. There is no single sentence that every material is seamless.
- **Quality/style fit:** Mostly photogrammetry or Substance. `Paper001` is approximated photo paper, not illustrated paper. Use 1K or 2K JPG as flat color, and ignore displacement on mobile.
- **Caveats:** Resolution is per asset, not a guarantee of 8K. 8K PNG zips are often hundreds of megabytes. Patreon bulk sync is optional.

- **Name:** TextureCan
- **URL:** https://www.texturecan.com/ — terms https://www.texturecan.com/terms/
- **License:** The terms page says Creative Commons CC0 1.0 (they spell it “Universe”), free for any purpose including commercial, no attribution, and redistribution “together with your projects and 3D assets.”
- **What it provides:** Seamless, tileable PBR sets. The cling-film page lists downloads for 1K, 2K, and 4K maps plus an SBSAR. Typical maps are base color, normal, roughness, displacement, AO, metallic on metals, and sometimes opacity. There is a paper category, including crumpled A4 paper whose color, roughness, and wrinkle size the SBSAR can change. No HDRI library showed up on the pages opened.
- **Quality/style fit:** The closest photoreal-adjacent paper and pattern set of the big libraries. Crumpled paper and wrapping patterns can read as paper craft if you keep the normal weak and the roughness high. Still CG-clean rather than hand-painted.
- **Caveats:** SBSAR needs Substance Player or compatible software; Godot cannot load SBSAR directly, so export maps. The terms page is the grant. Do not treat brands or logos inside a photo as cleared.

- **Name:** 3DTextures.me
- **URL:** https://3dtextures.me/ — license https://3dtextures.me/about/
- **License:** CC0. Commercial use, no attribution, redistribution allowed. Do not claim authorship.
- **What it provides:** A large blog of seamless PBR sets aimed at Blender, Unreal, Unity, and Godot. The category list includes Stylized Textures (89), Paper and Cardboard (10), and Hand Painted (6), plus ordinary wood, metal, stone, and tile. Posts opened (`Stylized Card 001`, `Paper Wrinkled 001`) are free at 1024×1024 with color or diffuse, normal, displacement, roughness, and AO. Some also have metallic, emission, and opacity. 4K uncompressed PNG and SBS/SBSAR are Tier 3 Patreon. Downloads are one texture at a time. They tile.
- **Quality/style fit:** Best ready-made match for a paper or stylized surface among the PBR sites. 1K is already a sensible mobile size. Hand-painted and card sets will sit on low-poly geometry better than a Poly Haven scan.
- **Caveats:** The same domain sells packs such as “100 Sci-fi PBR 4K.” The FAQ says every texture on the site is CC0, but those product pages were not opened, so treat paid SKUs as unverified. Bulk “all textures” folder is a Ko-fi perk.

- **Name:** cgbookcase
- **URL:** https://www.cgbookcase.com/textures
- **License:** The textures page says CC0 1.0, free without credit. The homepage says “100% free, no restrictions.” `https://www.cgbookcase.com/license` returned 404, so there is no separate license page.
- **What it provides:** Photoscanned and authored PBR textures. Catalog labels include 4K, 6K, and 8K. Asset pages have a tiling preview. `White Hexagonal Tiles 01` includes base color, height, DirectX normal, roughness, and AO, plus experimental channel-packed maps. Map sets vary. A patron Google Drive holds the whole library. Individual pages are presented as free.
- **Quality/style fit:** Natural surfaces (bark, rock, moss, fabric, tiles). Useful as graded albedo. Too photographic and too sharp for paper unless heavily simplified. No HDRIs found.
- **Caveats:** Normals are DirectX. In Godot, flip the green channel or the bumps invert. Whether every file is offered below 4K was not verified. The exact per-file download control did not appear in the fetched text.

- **Name:** ShareTextures
- **URL:** https://www.sharetextures.com/ — license https://www.sharetextures.com/p/license
- **License:** Their own “Custom CC0,” not plain CC0. Personal and commercial use, modification allowed, no attribution. You may not redistribute the files on other sites, in plugins, or in collections without written permission, and you may not hotlink or auto-download them. The grant applies only to files downloaded from their site.
- **What it provides:** The homepage says 1700+ textures, up to 4K, no registration. The license page does not list map types. Whether a given texture tiles was not verified on an asset page.
- **Quality/style fit:** Architectural wood, tile, and fabric are the usual contents. Treat them like any other photo PBR set: downsample and flatten for a paper look. Unverified as a stylized source.
- **Caveats:** Shipping maps inside your own game is the intended use. Republishing them as a texture pack is not. “Custom CC0” is a real restriction, so do not file these next to Poly Haven in a license spreadsheet.

- **Name:** Kenney
- **URL:** https://kenney.nl/assets/category:Textures — license FAQ https://kenney.nl/support
- **License:** CC0. The support page says every game asset on the asset pages is public domain, including commercial projects, with no attribution. The site logo is not part of that grant.
- **What it provides:** Small game textures, not scanned PBR. Verified packs: Prototype Textures (75 files, CC0) and Pattern Pack (80 seamless tiles at 256×256, CC0, plus vectors). Pattern Pack Pixel is 16×16. The texture category also lists pattern lines, road textures, retro textures, and skyboxes. Skybox resolution was not on the fetched page. The support page’s CC0 statement covers asset-page packs. These tile (pattern packs say seamless). They are albedo and pattern art, not roughness or normal sets. Direct zip download.
- **Quality/style fit:** The best style match for blockout and paper-craft patterns: grids, flat colors, pixel and line patterns. They will not carry a hero surface on their own, and they are the right scale for mobile.
- **Caveats:** No PBR maps and no HDRIs in these packs. Skyboxes are illustrated skies, not lighting HDRIs. Confirm the license line on each pack page before you download. The skybox page fetch did not repeat the CC0 badge.

- **Name:** 3DTexel, handmade library only
- **URL:** https://3dtexel.com/ — license https://3dtexel.com/asset-license/ (version 16 October 2026)
- **License:** Two licenses. Free handmade assets are CC0: commercial use, no attribution, redistribution allowed. Everything else, including AI generations, community assets, premium assets, and subscription downloads, uses the 3DTexel License: commercial use inside a finished game is allowed, attribution is not required, and you may not resell or share the raw files, put them in another library, or train AI on them. Each product page has a badge. Read it.
- **What it provides:** The homepage says 1,653 free handmade assets with a free account: 1,079 seamless 4K PBR textures, 49 real HDRIs, plus decals, models, foliage atlases, and IES lights. AI tools can make painterly materials, but those outputs are not CC0. Downloads need an account. Plugins exist for Unreal, Blender, and Substance, not Godot.
- **Quality/style fit:** Handmade 4K materials are still realistic. The stylized look lives mostly in the paid generator. Useful if you want extra CC0 surfaces after Poly Haven and ambientCG, not as the paper-art source.
- **Caveats:** Account wall. Easy to download an AI asset and assume it is CC0. 4K is larger than a mobile paper game needs.

- **Name:** OpenHDRI
- **URL:** https://openhdri.org/ — license https://openhdri.org/license
- **License:** CC0. Any purpose, including commercial, no attribution required. Their license page also says you must not present the HDRIs as your own original capture.
- **What it provides:** Environment maps only. The homepage lists 60 free HDRIs, no login and no ads: unclipped, 32-bit OpenEXR, up to 29K, each with a color checker. They are equirectangular lighting maps, not tiling textures. A desktop app that chooses 1K through 29K and downloads the whole set is limited to the Patreon “Light Booster” tier (€5/month). An individual free web download’s resolution menu was not opened, so the 1K floor on the public site is unverified. The patron app page does state that range.
- **Quality/style fit:** Real captured light. A small overcast or clear exterior is the right kind of light for paper geometry. A 29K file is useless on a phone. Do not use the photo as the visible sky if the world is supposed to look illustrated.
- **Caveats:** Young, small library. Confirm the file you actually click is the free CC0 original and not a patron-only extra.

- **Name:** HDRMaps freebies
- **URL:** https://hdrmaps.com/freebies/ — terms https://hdrmaps.com/terms-of-use/
- **License:** Not CC0. Product pages say “Royalty-Free.” The terms grant use in games and commercial illustration, and let you edit the image. They keep copyright. You may not resell, redistribute, or bundle the file with a scene, model, or map meant for resale, and you may not relicense it as CC0 or GPL.
- **What it provides:** A long list of €0 HDRIs, direct download, no account stated on the freebies index. `Cloudy sky and sun` is 8192×4096. `Fly Studio 2.0` is listed at 10000×5000 and marks full resolution as Patreon, so the free file is not always the master. These are lighting panoramas, not tiles.
- **Quality/style fit:** Same role as OpenHDRI: light the scene, then hide or replace the photographic sky. Prefer OpenHDRI when you want a clean CC0 file.
- **Caveats:** Read the terms before a commercial release. The paid store (homepage collection, 99€) is a different product. Resolution and “full resolution on Patreon” vary per freebie.

- **Name:** FreePBR — skip for a commercial game unless you pay
- **URL:** https://freepbr.com/about-free-pbr/
- **License:** Free only when you do not use them commercially. The about page asks $19 for a license that covers commercial use of the library. Redistribution of the source zips is not allowed.
- **What it provides:** Game-oriented PBR sets at 2048×2048 PNG: albedo, normal, roughness, metallic, AO, sometimes height. The page says 600+ sets.
- **Quality/style fit:** Some sets are more game-like than a scan. The license blocks a commercial release.
- **Caveats:** This is the common trap. The downloads look as free as Poly Haven. They are not, for a game you might sell.

**Best first stops**

1. Poly Haven for lighting and any surface you will simplify: CC0, no account, 1K downloads, OpenGL normals, and an ARM map that matches Godot.
2. ambientCG when you need many tiling variants and want to pick 1K or 2K JPG directly.
3. For the paper look itself, start with 3DTextures.me stylized and paper sets at 1024, plus Kenney’s pattern and prototype packs. Use TextureCan’s paper SBSAR set if you are willing to export maps.