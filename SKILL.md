---
name: soft-circuit
description: Create static, pressure-seamed 3D product icons in the Soft Circuit Pearl Light style for AI, SaaS and Web3 interfaces. Use for a new workflow, status or business concept intended to read at 64 and 128 px.
metadata:
  version: "1.0.0"
  delivery_contract_revision: "2"
---
# Soft Circuit · Pearl Light

**Deliver an idea that reads before its material does.** One large, buoyant silhouette explains the noun; contact, overlap or movement explains the verb. At full size the skin has a narrow welded perimeter and a taut, uninterrupted belly. In the interface it remains a simple, unmistakable sign.

## Start here
Read this file, then [the specimen card](examples/README.md), [construction and material recipes](presets/BUILD.md) and the numeric [specification](presets/style-spec.json). The six supplied PNGs are the collection's own finished visual anchors. Inspect them for inflation, surface response and framing, not as source shapes to trace. You need no outside image, prior session or mesh library. Model a new subject from first principles. The lighting and surface maps under `presets/maps/` are optional implementation assets, not model components.

## Renderer and delivery
This is a renderer-agnostic PBR construction guide. Designers can use any PBR + HDRI tool, including Blender, Cinema 4D, Houdini or Maya.
1. Agents first check `blender --version`, then `/Applications/Blender.app/Contents/MacOS/Blender` on macOS. Prefer Blender's headless CLI, Cycles and native glTF 2.0 export.
2. Otherwise check installed scriptable engines such as Bob (`bob version`, `bob spec`, then `bob eval --scene` for the complete scene) or a user-specified renderer.
3. If none works, offer [Blender](https://www.blender.org/download/) (macOS: `brew install --cask blender`) or [Bob v1.0.3](https://github.com/bndrwe/bob/releases/tag/v1.0.3). Wait for approval. Never simulate a 3D result with flat artwork.
Bob is [MIT licensed](https://github.com/bndrwe/bob/blob/v1.0.3/LICENSE). The release has one executable, `bob-linux-x86_64`. On Linux x86-64 download it with SHA256SUMS, run `sha256sum -c SHA256SUMS` before `chmod +x bob-linux-x86_64`, then place it on PATH as `bob`. See [platform instructions](https://github.com/bndrwe/bob/blob/v1.0.3/README.md) for Docker on macOS or WSL on Windows. No renderer is bundled.

**Project work** — Save PNG or PNG + GLB as requested in the user's output directory. Leave the collection untouched.
**Collection release** — Pair approved masters with portable models. Update the asset manifest (paths, formats and SHA-256), README, spec and applicable LICENSE. Keep the Skill resource index separate.

## Cross-renderer setup
In Z-up space the unposed front faces -Y. Place the camera and key on the -Y side looking at the origin. Pose the object after mapping.
Read `coral.hdr`, `iris.hdr` and `warm.hdr` as linear periodic dye ramps. Across the local front from left to right use u = 0.75 → 0.25 (dark to light), v = 0.5. Do not mirror the ramp with the camera.
Key / fill / bounce / rim use relative power 27:22:25:29. For a 2 m wide subject, try normalized Cycles rectangle lights at 270 / 220 / 250 / 290 W with the specified dimensions in metres. These are starting values, not a measured unit conversion.
Keep the ratios and adjust the common scale against the brightness of the six examples. Match the foil highlights and shadow detail at +0.20 EV. Prefer ACES, use Filmic if ACES is unavailable and recheck the anchors.
For jelly connect a tinted Volume Absorption shader to the closed solid's volume. Tune density for the actual thickness until the thin edge transmits and the thick center saturates. Recheck after scaling.

## What fits
AI operations, SaaS actions and Web3 business concepts viewed in a product interface. Pick a meaning that is visible without a label. A chip can mean compute; it is not permission to build a product catalog. Exclude literal consumer objects unrelated to a workflow, animals, plants, mascots, decorative trophies, full scenes and brand marks. This is a **Light-only** collection. Do not manufacture a Dark edition by changing the preview background.

## Build the next icon
1. **Choose the reading.** Write one verb–object phrase, its nearest mistaken reading and the spatial difference between them. An attachment touches the host; an insert crosses its receiving plane; a transfer bridges a visible gap. Design this difference before decorating. Do not put every concept on a square pillow.
2. **Create a fresh silhouette.** Sketch the contour in front view in local coordinates. Select a cushion, stepped group, short swept tube, radial body or purposeful assembly. Preserve a hierarchy: one dominant shape and only the pieces necessary to read it. Give significant controls, supports and symbols real depth, not decals. If it is meant to have a hole, build a through opening and inspect the back.
3. **Put the air in the geometry.** For a solid primary body, make total back-to-front depth **40–55% of unposed front width**, excluding projecting controls. Use two convex skins that meet at a visibly pinched weld; let the shoulder and quiet belly bulge smoothly. Generate short, tapered creases nearly perpendicular to the weld, concentrated at restraints and concave turns. Leave the central surface relaxed in texture but taut in volume. Quilt only when it articulates the subject. For an open loop, keep the section fat and the aperture legible; the solid-body ratio does not describe a multi-loop assembly. See the normalized profile and real-contact checklist in [BUILD.md](presets/BUILD.md).
4. **Assign a material because of its role.** A large carrier usually gets dyed satin; a control may be tactile flock; a mechanical interface may be pearl silver; a translucent link can be jelly. One finish is valid for an intrinsically strong contour. A secondary mark must retain enough value difference at 64 px. Do not create a rainbow to differentiate neighboring parts.
5. **Use the Pearl Light palette only.** Coral/blush **#FF4F6B → #FF8CA6**; iris/lilac **#7662FF → #B2A4FF**; apricot/peach **#FF9E7D → #FFD6C2**. Milk supports are **#F9F7FF**. Tiny deep marks are **#523AE3** or **#E03460**. Silver is pale lavender pearl, not graphite. Ice jelly uses **#7CC4FF → #9A85FF**; a peach or coral jelly pair is also valid. Keep dye ramps adjacent: coral may flow into apricot and pale cream **#FFE3D6**, never across to green. Separate satin, metal, knit and jelly using physical response, not an applied highlight or drop shadow.
6. **Pose for recognition.** Use 75–85 mm equivalent on a 36 mm gate; yaw 12–20° either side, pitch −6° to +8°, art roll 0–15°. Set meaningful direction first, then art roll. Keep wide panels within roughly 5° of level. Hold a recognizable frontal silhouette while revealing the swollen sidewall and real overlap. Fit the major projected extent at roughly 69–86% of the 1:1 square; tend toward three quarters, adjusting for the optical weight and protrusions. Keep air on all four sides. Do not widen the lens to fake volume.
7. **Photograph in a pearl light tent.** Use a broad front key, cool-lilac side fill, soft rose lower bounce and narrow rear strip. A broad, softly graded midtone describes the curvature of foil; neither vacant white nor black bars. Use a clean transparent camera, no floor, ACES and gentle exposure. Give dyed satin and flock subtle subsurface response or a restrained hue-compatible fill; keep cavities colored, not black or brown. Glass and gel express optical thickness through transmission, not a cutout. Check the material at normal brightness on the application ground.
8. **Prove it before export.** Render a low-sample image, inspect it directly, then revise only the feature causing a failure. Check another angle for false holes or floating parts. Compare native-scale surface, a full-square 128px downsample and a full-square 64px downsample against the supplied anchors. If identification needs zooming, fix contour or part hierarchy. If the mark reads but the form looks pinched, fix geometry, not lighting. Move a reflector, not the whole color grade, to recover clean shadow-side volume.
9. **For collection releases only.** Supply each approved icon as a 1024×1024 transparent RGBA Light master in `assets/png/light/` and one self-contained **portable GLB** in `assets/glb/light/`, sharing an asset stem. Preserve a standalone Skill, README, scoped license and asset manifest (`manifest.json` in the asset library). Keep editable scenes and dependencies, renderer metadata and application composites outside the distributable asset package. Inspect the transparent image on #FAFAF8; the preview is not a second master. A renderer-native intermediate is for conversion and verification only. Do not promise that a portable PBR scene looks pixel-identical to the rendered image, or that an RGBA layer refracts arbitrary UI content.

An icon is ready only when the sculpt, semantic relationship, clean color, contact and actual-size reading all work. Do not make an external publication or installation step part of asset creation.
