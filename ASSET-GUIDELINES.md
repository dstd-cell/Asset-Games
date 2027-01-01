# Asset Guidelines

## Folder rules
- `vehicles/`: vehicle models, grouped by make.
- `circuits/`: complete tracks and maps, grouped by type.
- `characters/`: drivers and NPCs.
- `environment/`: buildings, nature, and terrain.
- `props/`: racing and general props.
- `textures/`: reusable PBR textures, grouped by surface.

## File rules
- Use lowercase kebab-case for asset IDs and filenames.
- Keep source files and optimized runtime files clearly separated when both exist.
- Put large binary assets (especially GLB/GLTF files above GitHub's browser upload limit) in GitHub Releases, not ordinary Git commits.
- Use versioned Release tags such as `assets-v1` and never silently replace an existing asset URL.
- Record the exact Release download URL in `asset-manifest.json`.

## Required metadata
Every asset entry must include a unique `id`, `name`, `category`, `format`, `url`, `version`, `fileSizeBytes`, `author`, `source`, and `license`. Add scale, orientation, spawn, collision, and wheel-node metadata when relevant.

## Licensing
Do not assume third-party assets are free to redistribute. Record the exact license and attribution requirements. If the license is unknown, use `UNVERIFIED - permission required` and do not redistribute publicly until verified.

## Runtime recommendations
Prefer GLB for packaged models. Optimize polygon count and texture dimensions for Android. Use compressed textures/geometry only when the game loader supports the required decoder. Test every asset in the target game before marking it production-ready.
