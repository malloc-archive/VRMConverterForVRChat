# VRM Converter for VRChat — modified fork

Based on [esperecyan/VRMConverterForVRChat](https://github.com/esperecyan/VRMConverterForVRChat), version 41.5.2.

## Changes

- Enable sparse accessors for blend shape export to reduce buffer size and mitigate export failures on large avatars.
- Retain blend shape normals.
- Respect disabled lilToon emission when replacing toon shaders with MToon.
- Disable rim lighting on newly converted MToon materials to avoid excessive brightness caused by incompatible rim settings. Existing supported MToon materials are left unchanged.

## Installation

For an existing VRM Converter for VRChat 41.5.2 installation, back up and replace [VRChatToVRMConverter.cs](Editor/VRChatToVRM/VRChatToVRMConverter.cs) under `Packages/jp.pokemori.vrm-converter-for-vrchat/Editor/VRChatToVRM/` with the modified file from this repository. Package updates may overwrite local changes.

## Tested environment

- Unity 2022.3.22f1
- VRM Converter for VRChat 41.5.2
- UniVRM 0.128.1

VRChat-to-VRM conversion and visual results in Blender were confirmed on the fork maintainer's test avatar. Broader compatibility has not been established.

## Limitations

Intentional rim lighting is also removed from newly converted toon materials. This is not a complete lilToon-to-MToon shader translation; secondary emission layers, masks and other shader-specific effects may differ. Sparse accessors reduce data size but do not guarantee that all large avatars can be exported.

## License and credits

Original project by [esperecyan](https://github.com/esperecyan). The original license and notices are retained; see [LICENSE.md](LICENSE.md). Modified covered source remains subject to MPL-2.0. See the [original documentation](https://pokemori.booth.pm/items/1025226) for general usage and dependencies.
