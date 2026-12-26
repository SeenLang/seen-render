# seen/render

Scene culling, hybrid rendering path, mesh clusters, smooth voxels, and model assets/renderer.

## Morph targets (0.1.1)

HMDL v6 adds a morph target table after the animations (`HMODEL_FLAG_MORPHED`,
128): `targetCount u32`, then per target `nameHash u32`, `defaultWeight f32`,
position deltas `vertexCount * 3` f32 and normal deltas `vertexCount * 3` f32
in model space. `ModelInstance.morphWeights` starts at the asset defaults;
`modelInstanceSetMorphWeight` / `modelInstanceSetMorphWeightByName` override
them, animation weight channels (path 3) drive them, and `modelAnimationEvaluate`
deforms the skinned or unskinned CPU output before skinning. The converter in
HeartOn (`tools/convert_gltf_model.py`) writes v6 from glTF `mesh.targets` and
`extras.targetNames` (ARKit 52 face models use their standard target names).
