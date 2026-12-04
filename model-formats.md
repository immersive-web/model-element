# Formats and sizing for the HTML `<model>` element

This proposal defines a browser profile for model formats and real-world sizing. A conforming browser must implement the required GLB and USDZ capabilities below. Individual assets use the features they need.

| Format | Role in this proposal | File extension | MIME type | Real-world length mapping |
| --- | --- | --- | --- | --- |
| Binary glTF 2.0 (GLB) | Baseline | `.glb` | `model/gltf-binary` | 1 meter per unit, defined by glTF. |
| Universal Scene Description package (USDZ) | Baseline | `.usdz` | `model/vnd.usdz+zip` | Use the stage's `metersPerUnit`. The default is 0.01 meters per unit (1 centimeter). |
| Stereolithography (STL) | Proposed addition | `.stl` | `model/stl` | Proposed default of 0.001 meters per unit (1 millimeter). |

GLB and USDZ carry real-world dimensions through their unit conventions. A 10 cm span is `0.1` units in GLB, `10` units in USDZ at the default scale, and `100` units in STL under the proposed rule. These are model-space dimensions before viewport fitting or immersive placement scaling.

## External assets

Model dependencies must be contained in the model file or its package. A model that depends on an external asset is invalid, and the browser must reject the entire model. External dependencies include same-origin and cross-origin URLs, absolute file paths, and relative paths to files outside the package.

## GLB

This profile uses self-contained GLB 2.0 files with geometry and textures embedded in the binary chunk. Core glTF provides triangle meshes, metallic-roughness materials, PNG and JPEG textures, skins, morph targets, and animation. glTF defines meters and a Y-up coordinate system. [glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)

### Required browser support

A core glTF asset can leave `extensionsUsed` and `extensionsRequired` empty. An asset declares the extensions it uses in `extensionsUsed` and adds those it depends on to `extensionsRequired`. A browser needs to support every extension in the asset's `extensionsRequired` array to render that asset. [glTF extension declarations](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#specifying-extensions)

Conforming browsers must implement the following extensions and accept them in both `extensionsUsed` and `extensionsRequired`.

| Feature | Required extension support |
| --- | --- |
| Geometry and compression | `KHR_draco_mesh_compression`, `KHR_mesh_quantization`, `EXT_meshopt_compression`, `KHR_meshopt_compression` |
| Instancing | `EXT_mesh_gpu_instancing` |
| Textures | `KHR_texture_basisu`, `EXT_texture_webp`, `KHR_texture_transform` |
| Lighting | `KHR_lights_punctual` |
| Material workflows | `KHR_materials_unlit`, `KHR_materials_pbrSpecularGlossiness` |
| Surface properties | `KHR_materials_anisotropy`, `KHR_materials_clearcoat`, `KHR_materials_diffuse_roughness`, `KHR_materials_emissive_strength`, `KHR_materials_iridescence`, `KHR_materials_sheen`, `KHR_materials_specular`, `EXT_materials_bump` |
| Transmission and refraction | `KHR_materials_dispersion`, `KHR_materials_ior`, `KHR_materials_transmission`, `KHR_materials_volume` |

Assets using `KHR_mesh_quantization` must declare it in `extensionsRequired`. Assets using Basis Universal textures in KTX2 or WebP textures declare `KHR_texture_basisu` or `EXT_texture_webp`, respectively. For `KHR_materials_pbrSpecularGlossiness`, the required rendering subset maps the diffuse color and texture to base color, sets metallic to zero, and sets roughness to `1 − glossiness`. [Khronos glTF registry](https://registry.khronos.org/glTF/)

The following capabilities are also required for browsers. Assets in this profile declare these three extensions only in `extensionsUsed`.

| Extension | Required behavior |
| --- | --- |
| `KHR_animation_pointer` | Animate node translation, rotation, scale, and visibility, plus core material factors and texture transforms. |
| `KHR_node_visibility` | Apply node visibility and allow it to be animated through `KHR_animation_pointer`. |
| `MOZ_lightmap` | Sample a baked lightmap and apply its intensity. |

### Asset validation

Embed buffer data in the GLB binary chunk and reference images through buffer views. A `uri` field on a buffer or image is invalid, including a `data:` URI. The browser must reject a GLB that contains any such field.

## USDZ

This profile uses USDZ packages with a binary USD Crate root layer as the first entry and referenced textures included in the archive. The root layer can be named `.usdc` or `.usd`. Browsers convert stage coordinates to meters using `metersPerUnit` and use the stage's `upAxis` to orient the scene. For example, a stage with `metersPerUnit = 0.001` supplies dimensions in millimeters. [USDZ specification](https://openusd.org/release/spec_usdz.html) · [USD linear units](https://openusd.org/release/api/group___usd_geom_linear_units__group.html)

### Required browser support

USDZ expresses these capabilities through USD schemas and shader nodes. Conforming browsers must support the following subset.

| Capability | Required schema or behavior |
| --- | --- |
| Geometry and transforms | `UsdGeom` polygon meshes, geometry subsets, and transforms, including time-sampled transforms. |
| Materials | `UsdShade` material bindings and `UsdPreviewSurface` inputs for diffuse color, metallic, roughness, normal, occlusion, emissive color, and opacity. |
| Textures | Packaged images through `UsdUVTexture`, with UV coordinates from `UsdPrimvarReader_float2` and UV transforms from `UsdTransform2d`. |
| MaterialX texture inputs | Resolve packaged images through `ND_image_*` and `ND_tiledimage_*`, with UV coordinates from `ND_geompropvalue_vector2`. |
| Skeletal animation | `UsdSkel` skeletons, skin bindings, and joint animation. |
| Stage composition | Resolve selected variants and references to prims in the same root layer. |

### Asset validation

Textures used by the selected scene must resolve to entries in the same USDZ archive. Missing entries, external URLs or paths, and references to another package are invalid and cause rejection. The profile uses a single composed root layer. A selected scene that depends on sublayers, payloads, or references to another USD layer must be rejected.

## STL (proposed)

STL stores tessellated triangle geometry in ASCII or binary form. Its coordinates are unitless, so the file leaves the intended physical scale to the application. [W3C discussion](https://www.w3.org/2026/12/01-immersive-web-minutes.html#5634)

### Proposed sizing rule

Interpret each coordinate unit as **1 millimeter**. Convert to model-space meters by multiplying each coordinate by `0.001`. Orbit previews can frame the mesh using its bounds with their own display scale. The discussion identified millimeters as a common convention in 3D printing and called for verifying it with STL vendors. [W3C discussion](https://www.w3.org/2026/12/01-immersive-web-minutes.html#5634)

### Format extensions

The proposed baseline uses standard STL triangle geometry. Colors, textures, and material definitions are outside that geometry payload. The discussion raised HTML material definitions as a separate topic. [GitHub issue](https://github.com/immersive-web/model-element/issues/189) · [W3C discussion](https://www.w3.org/2026/12/01-immersive-web-minutes.html#5634)

## Format selection and fallback

Authors can provide several `<source>` entries with their MIME types. A browser skips entries with an unsupported type, so an STL source can be followed by a GLB or USDZ source. An image inside `<model>` can serve as fallback content. [HTML model element proposal](https://immersive-web.github.io/model-element/)
