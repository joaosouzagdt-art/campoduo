# CampoDuo — Low-poly survivor prototypes

Two original, lightweight humanoid prototypes for movement and gameplay blockout.

- `survivor_male.gltf`: muted green jacket, dark trousers, backpack.
- `survivor_female.gltf`: earth-tone jacket, dark trousers, backpack.

## Technical notes
- glTF 2.0 JSON with embedded geometry; no external textures or binary files.
- Approximate human scale: 1.8 m.
- Low-poly geometry and simple material colors.
- Arms and legs are separate mesh nodes under named shoulder, elbow, hip and knee pivot nodes.
- This is a modular articulated blockout, **not a deforming skinned rig**. Rotate the named pivot nodes for basic movement tests; add skinning/weights later if required.
- Assets are not yet connected to the live Render deployment because the repository currently reports no existing game source files.

## Integration
Load each `.gltf` asset in the game's 3D renderer, position the root node at the player spawn, and connect input to the root transform. Animate shoulder and hip pivots for a basic walk cycle.
