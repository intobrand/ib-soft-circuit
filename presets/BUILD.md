# Construction and material recipes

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
For Bob 1.0.3 use the installed language specification for geometry and materials. Keep maps beside the new scene using relative paths; the table in style-spec.json names each map. Generate the full scene, not the last evaluated part:
```sh
bob eval --scene --json --out new-icon.glb --render new-icon.png new-icon.pipe > new-icon.json
```
Use a small proof at 360×360, 18 spp, 6 bounces; visually inspect on the neutral application ground and at 128/64px. For a final use 1024×1024, around 160 spp, eight bounces and denoising; pearl and gel may benefit from up to 230 spp. Never upscale a proof. Confirm every part is a closed positive-volume solid, directions and openings survive angle changes, the whole object fits within the alpha silhouette, outer corners are zero-alpha and interior translucent areas are handled honestly. A standard portable GLB may bake dyes or approximate renderer-specific effects, so check scene contents in a clean viewer before calling it portable; do not promise cross-viewer pixel equality.
