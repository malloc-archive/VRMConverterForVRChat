# VRM Converter for VRChat — modified fork

Based on [esperecyan/VRMConverterForVRChat](https://github.com/esperecyan/VRMConverterForVRChat), version 41.5.2.

## Changes

- Enable sparse accessors for blend shape export to reduce buffer size and mitigate export failures on large avatars.
- Retain blend shape normals.
- Respect disabled lilToon emission when replacing toon shaders with MToon.
- Disable rim lighting on newly converted MToon materials to avoid excessive brightness caused by incompatible rim settings. Existing supported MToon materials are left unchanged.

## Installation with VRChat Creator Companion (VCC)

**Unofficial VPM release: 41.5.3 (based on upstream 41.5.2).**

Repository URL: [`https://raw.githubusercontent.com/malloc-archive/VRMConverterForVRChat/vpm/index.json`](https://raw.githubusercontent.com/malloc-archive/VRMConverterForVRChat/vpm/index.json)

1. Open VCC and go to **Settings > Packages > Add Repository**.
2. Paste the repository URL above and confirm the addition.
3. Open **Manage Project** for your Unity project and select version **41.5.3** of **VRM Converter for VRChat (malloc-archive fork)**. This fork uses the original package ID, so it replaces the original package rather than installing alongside it.
4. If necessary, select the version explicitly in the version dropdown. The repository lists compatible UniVRM 0.128.1, UniGLTF 0.128.1 and UniVRMExtensions 10.4.0 from upstream; VRChat SDK dependencies come from the official VRChat repository.

VCC deep link (paste into a browser or Windows Run if custom URI links are blocked on GitHub):

```text
vcc://vpm/addRepo?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmalloc-archive%2FVRMConverterForVRChat%2Fvpm%2Findex.json
```

[Download the VPM ZIP directly](https://raw.githubusercontent.com/malloc-archive/VRMConverterForVRChat/vpm/packages/jp.pokemori.vrm-converter-for-vrchat-41.5.3.zip). The listing and ZIP are hosted on the [`vpm` branch](https://github.com/malloc-archive/VRMConverterForVRChat/tree/vpm). The original source remains on `master`. The VCC installation path itself has not yet been tested in a live Unity/VCC environment.

## Manual installation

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
