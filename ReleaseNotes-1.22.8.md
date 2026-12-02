# MIE 1.22.8

The Master Equipment List now stores B-eye, TVI and Heading independently. The 3D bullseye follows B-eye and Heading. Historical readings retain their meaning, and a blank TVI remains distinct from zero.

Ctrl+F locates matching cells in the active table while preserving sorting and filters. The floating panel stays open during editing. Enter and Shift+Enter move between results.

Synchronization checks revision ancestry when a transferred workspace rejoins a shared project. Scene and table changes made independently can merge. Concurrent changes go through conflict review, and deletions survive synchronization with an older copy.

### Updating a shared project

Back up the shared repository and offline workspaces before rollout. Update every PC that writes to the repository. Older builds can still write using the previous synchronization logic.

### Windows downloads

The Portable EXE downloads its version-matched runtime modules on demand. For offline use, extract the runtime ZIP into `%LOCALAPPDATA%`, preserving the enclosed directory structure. The x64 MSIX is unsigned for Store submission.

[Public 1.22.8 on-demand runtime packages](https://github.com/elma-iot/ELMA-IoT-MIE/releases/tag/mie-runtime-v1.22.8-7dc3d6c2d228aae0)
