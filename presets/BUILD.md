# Construction and material recipes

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

## Build a real sewn volume
Model the front outline independently for each subject. For a typical solid cushion, choose local width W and total depth D from 0.40W to 0.55W. Find a meaningful center, then define successive rings from that center to the rim. For an approximately star-convex outline, an example section (radius fraction; height as fraction of D/2) is (0,1), (.46,.981), (.73,.902), (.88,.738), (.951,.494), (.979,.256), (.992,.059), (1,.019). It is a *section*, not a mesh or a subject template. Resample with denser stations near the shoulder and weld. Loft each face, reverse winding on the back, join the two narrow end rings, cap the poles. Curved or perforated bodies may require multiple sections or swept surfaces. A single front-to-back extrusion with rounded edges reads like rubber, not an inflated membrane.

A crease must run from a restraint into the shoulder, then disappear. As a starting profile, taper displacement with a narrow smooth envelope centered around normalized radius .92, width about .09, modulating depth by the seam’s local tension. Vary period, extent and taper rather than engraving uniform bars. Keep the middle roughly two-thirds free of fold lines; only purposeful quilting or a physical contact dent is allowed there. Use sufficient tessellation to keep the silhouette rounded, and independent per-part signed volume and watertight checks. For pressure feel this is static modeled geometry, not a requirement for a cloth simulation.

## Physical relation
For an insertion, locate the receiving plane in local coordinates before building the insert. Cross it slightly; depress the front skin locally, not the whole assembly. Let part of the entering piece disappear by genuine occlusion. Build the protruding section and its own rounded terminus as real solids. Inspect the meeting point from the opposite side and test again at 64px. For links, preserve a real aperture and an over/under order, not two overlapping outlines. Do not subtract a painted black shape to fake a hole. For surfaces in contact, avoid z-fighting; unrelated neighboring objects need a visible gap.

## Material roles
Use the *numbers in style-spec.json* as practical starting values. Roughness, grain and reflection are independent of the material’s dye.
- **Dyed satin:** supply one of the adjacent-hue dye maps in linear color space. Add fine nylon grain and slight directional sheen. The center has a broad clean return; neither a white airbrush stamp nor cross-hue noise.
- **Pearl foil:** base #F4F0FC, metallic .963, roughness .182, with independent subtle grain and roughness maps. Gradients in a foil face come mostly from the environment and geometry, not a printed stripe.
- **Micro-flock:** milk #F9F7FF, soft apricot #FFB69A or a high-purity deep sign on a lighter base. Roughness .76, restrained micro-height, subsurface .045. Keep the fiber effect subordinate to the silhouette.
- **Jelly:** use either an ice-cool pair or an adjacent warm pair. Transmission .56, IOR 1.39, roughness .115. Optical density increases naturally at thickness; never use uniform alpha to impersonate transmission.

## Reuse the light, not a model
`maps/` holds a pearl reflection tent, three original dye ramps and four original fine-surface maps. All HDR files have linear pixel values; use the appropriate color-management import. They can be reused on an entirely new shape. In a Z-up studio, start with the subject approximately 2 scene units wide at the origin. Use the four area positions/sizes/powers in style-spec.json, facing the origin. Match the reflected softbox shape when changing renderer units. Camera background transparent, no ground, eight final bounces, modest +0.20 EV, ACES, no bloom. Wider wash is not a substitute for a small strip that separates the lower shoulder. If silver is too dark, soften the dark reflection bands or broaden the lower fill; do not turn on emission. For a flat or blown-out pearl, reintroduce a soft midtone reflector before lowering all exposure.

## Technical checks
For Blender use Cycles with Film Transparent, RGBA PNG and, if requested, glTF 2.0 binary export with embedded textures. Only for the Bob fallback, consult `bob spec` and use this example. Keep maps beside the new scene using relative paths; the table in style-spec.json names each map. Generate the full scene, not the last evaluated part:
```sh
bob eval --scene --json --out new-icon.glb --render new-icon.png new-icon.pipe > new-icon.json
```
Use a small proof at 360×360, 18 spp, 6 bounces; visually inspect on the neutral application ground and at 128/64px. For a final use 1024×1024, around 160 spp, eight bounces and denoising; pearl and gel may benefit from up to 230 spp. Never upscale a proof. Confirm every part is a closed positive-volume solid, directions and openings survive angle changes, the whole object fits within the alpha silhouette, outer corners are zero-alpha and interior translucent areas are handled honestly. A standard portable GLB may bake dyes or approximate renderer-specific effects, so check scene contents in a clean viewer before calling it portable; do not promise cross-viewer pixel equality.
