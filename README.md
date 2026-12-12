# Isaac Phone - Fabric 26.2 port (in progress)

Port of RowletDev's Isaac Phone (Forge 1.20.1, v1.12.0) to Fabric on Minecraft 26.2.
Ported with the original author's permission (per the person doing the port). Do not redistribute without the author's okay.

- `src/` - the new Fabric code (what actually gets compiled)
- `port-reference/forge-1.20.1-decompiled/` - decompiled original, read-only reference, NOT compiled
- `licenses/` - font and icon licenses (Plex Sans Thai, Space Grotesk, Lucide)

Build: push to GitHub, the `build` workflow compiles it, jar lands in the Actions artifacts.
Needs JDK 25 locally (`./gradlew build`).

## Port status
- [x] Stage 1: toolchain + empty entrypoints
- [ ] Stage 2: item (+ new item definition + recipe format), config, networking base
- [ ] Stage 3: server logic (calls, messaging, data)
- [ ] Stage 4: client UI, camera, shaders (rewrite to 26.x post-effect format), voice hooks

Old recipe, item models, and shaders are parked in `port-reference/old-resources/` because their 1.20.1 formats do not load on 26.x. They get rewritten in the matching stage.
