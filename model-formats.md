# Formats and sizing for the HTML `<model>` element

This proposal defines the model formats and real-world sizing requirements for `<model>`. A conforming browser must implement the required GLB, USDZ, and STL capabilities below. Individual assets use the features they need.

| Format | Role in this proposal | File extension | MIME type | Real-world length mapping |
| --- | --- | --- | --- | --- |
| Binary glTF 2.0 (GLB) | Baseline | `.glb` | `model/gltf-binary` | 1 meter per unit, defined by glTF. |
| Universal Scene Description package (USDZ) | Baseline | `.usdz` | `model/vnd.usdz+zip` | Use the stage's `metersPerUnit`. The default is 0.01 meters per unit (1 centimeter). |
| Stereolithography (STL) | Baseline | `.stl` | `model/stl` | 0.001 meters per unit (1 millimeter), defined by this profile. |

GLB and USDZ carry real-world dimensions through their unit conventions. A 10 cm span is `0.1` units in GLB, `10` units in USDZ at the default scale, and `100` units in STL. These are model-space dimensions before viewport fitting or immersive placement scaling.

## External assets

Model dependencies must be contained in the model file or its package. A model that depends on an external asset is invalid, and the browser must reject the entire model. External dependencies include same-origin and cross-origin URLs, absolute file paths, and relative paths to files outside the package.

## Resource and complexity limits

These figures record current implementation limits for consideration in this proposal. Counts and budgets apply per model unless a different scope is given.

| Resource | Maximum |
| --- | --- |
| Encoded model file | 64 MiB (67,108,864 bytes), including GLB chunks, USDZ archive entries, or STL records. A larger file is rejected. |
| Decoded texture dimensions | 4,096 pixels in either dimension. |
| Decoded texture budget | 67,108,864 texels across texture uploads. Authored mip levels count toward the budget. Uploading an image in both sRGB and linear color spaces counts it twice. Automatically generated mip levels add no charge. |

If an image exceeds the decoded dimension limit or the remaining texel budget, a usable embedded fallback can be used where the format provides one. Otherwise the model renders without that texture.

## GLB

GLB is the binary file format for glTF 2.0. It stores the glTF document in a JSON chunk and can store resource data in a binary (BIN) chunk. The format permits external resource URIs. Standalone glTF JSON (`.gltf`, `model/gltf+json`) can also be self-contained by embedding resources as `data:` URIs. [glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) · [Binary glTF file format](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#glb-file-format-specification)

For `<model>`, glTF assets must use self-contained GLB files (`.glb`, `model/gltf-binary`). The BIN chunk holds resource data such as geometry, image bytes, and animation samples. The JSON chunk describes the scene and references that data.

Core glTF provides triangle meshes, metallic-roughness materials, PNG and JPEG textures, skins, morph targets, and animation. glTF defines meters and a Y-up coordinate system. [glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)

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

The following capabilities are also required for browsers. Assets in this profile declare these extensions only in `extensionsUsed`.

| Extension | Required behavior |
| --- | --- |
| `KHR_animation_pointer` | Animate node translation, rotation, scale, and visibility, plus core material factors and texture transforms. |
| `KHR_node_visibility` | Apply node visibility and allow it to be animated through `KHR_animation_pointer`. |

### Asset validation

Embed all buffer data in the GLB BIN chunk and reference images through buffer views. The browser must reject the entire file if any buffer or image has a `uri` field. This applies to absolute URLs, relative paths, and embedded `data:` URIs.

### Complexity limits

Exceeding these import limits causes GLB validation to fail.

| Resource | Maximum |
| --- | --- |
| JSON chunk | 4 MiB, including padding, with a nesting depth of 64. Each of `extensionsUsed` and `extensionsRequired` can list up to 64 extensions. |
| Buffers and accessors | 16 buffer definitions, 16,384 buffer views, 16,384 accessors, and 256 MiB of decoded meshopt buffer-view data. |
| Geometry | 4,096 meshes, 16,384 primitives, 4,194,304 decoded vertices, and 12,582,912 triangle-list indices. The index budget includes indices generated for non-indexed geometry and those produced by expanding triangle strips and fans. |
| Scene graph | 1,024 scene definitions and 16,384 node definitions. A node and its ancestors can occupy up to 64 levels. |
| Instancing and draw count | 65,536 GPU instance placements across the file. The default scene can contain up to 65,536 mesh placements and 25,165,824 triangle-list indices, counting every mesh instance. |
| Morph targets | 128 targets per primitive and 8,388,608 scalar displacement values across decoded positions, normals, and tangents. |
| Materials and images | 4,096 materials, 1,024 textures, 1,024 texture samplers, and 256 image declarations. The encoded image budget is 64 MiB and counts the bytes for each declaration, including declarations that share a buffer view. Each material can bind up to 12 distinct combinations of image, sampler, and color space. |
| Basis Universal images | KTX2 containers can declare up to 16,384 pixels on either side and up to a full mip chain. The shared 4,096-pixel limit applies when decoding for rendering. |
| Lights | 256 punctual light definitions and 16 light placements in the default scene. |
| Skinning | 1,024 skins and 1,024 joints per skin. |
| Animation | 1,024 animations, 16,384 channels across all animations, and 16,384 samplers per animation. The decoded budget is 16,777,216 scalar times and output values, counted per channel. |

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

### Complexity limits

USDZ applies limits to the archive, the Crate root layer, and the composed stage.

| Resource | Maximum |
| --- | --- |
| Archive | 4,096 entries, including the root layer. |
| Crate tables | 64 sections. Up to 1,048,576 entries each in the token, string, field, field-set, path, and spec tables, with up to 4,096 fields per field set. |
| Crate data | 256 MiB cumulative decoding budget. Checked array and list counts are limited to 67,108,864 elements. Encoded path traversal has a depth limit of 256, and each decoded path can be up to 65,536 bytes. Each attribute can have up to 65,536 authored time samples. |
| Composed stage | 262,144 prims and 64 hierarchy levels, both including the pseudo-root. |
| Composition per prim | 64 selected variant sets, 128 contributing source specs, and 64 in-layer reference expansions. A reference chain can be followed up to eight links deep. The whole stage can use up to 65,536 reference expansions. |

Exceeding the geometry, node, material, skin, joint, or animation budgets below causes loading to fail.

| Resource | Maximum |
| --- | --- |
| Geometry | 4,096 meshes, 16,384 primitives, and 12,582,912 source faces per mesh. Each face with at least three corners contributes one vertex per corner and is triangulated as a fan. The generated totals are limited to 4,194,304 vertices and 12,582,912 triangle-list indices. |
| Scene and materials | 16,384 render nodes, including generated joint nodes, and 4,096 materials. |
| Skinning | 1,024 skins and 1,024 joints per skeleton. Up to four joint influences are retained per point. |
| Animation | 16,384 generated channels and a budget of 16,777,216 generated keyframe samples. Transform channels generated together share their sample times for this count. |
| Packaged images | 256 distinct, supported image entries and 64 MiB of encoded image data retained. Additional images are omitted. |
| Material texture networks | A connection traversal depth of 16 and 65,536 texture-network attribute evaluations. A texture that cannot be resolved within these limits is omitted. |

## STL

STL stores tessellated triangle geometry in ASCII or binary form. A conforming browser must support both encodings in `<model>`. The format reference describes the 3D Systems STL layout. This profile specifies byte order and sizing for interoperable web assets. [The StL Format](https://www.fabbers.com/tech/STL_Format) · [IANA model/stl registration](https://www.iana.org/assignments/media-types/model/stl) · [Portability discussion](https://github.com/immersive-web/model-element/issues/192)

### Binary encoding

| Field | Size and encoding |
| --- | --- |
| Header | 80 bytes. The reader ignores the contents. |
| Facet count | A 4-byte unsigned little-endian integer, `N`. |
| Facet records | `N` records of 50 bytes each. Each record stores the normal, then three vertices. Each vector has X, Y and Z components stored as little-endian IEEE 754 binary32 values. The final two bytes are the facet attribute field. |

The file length must equal `84 + 50 × N` bytes. Identify binary STL by this layout even if the header begins with the ASCII bytes for `solid`. Authors must write zero in the facet attribute field. Readers ignore its value, including vendor-specific color data, and consume exactly two attribute bytes per facet.

### ASCII encoding

The text must contain one or more `solid` blocks. A block starts with `solid` and ends with `endsolid`. Either keyword can be followed by a name on the same line. Each facet has the following form.

```text
facet normal nx ny nz
  outer loop
    vertex x1 y1 z1
    vertex x2 y2 z2
    vertex x3 y3 z3
  endloop
endfacet
```

Keywords are lowercase. Numbers use decimal notation with an optional sign and exponent. Readers must accept ASCII whitespace between tokens, UTF-8 solid names and an optional UTF-8 byte-order mark at the beginning of the file.

### Geometry validation

All vertex and normal components must be finite. The vertex order defines the facet orientation by the right-hand rule. Derive the normal from the vertex order, including when the stored normal is zero. Discard zero-area facets and reject a file with no remaining triangles.

### Sizing

STL coordinates are unitless. Interpret each coordinate unit as **1 millimeter** and convert to model-space meters by multiplying each coordinate by `0.001`. Preserve the asset's coordinate axes and origin. Orbit previews can frame the mesh using its bounds with their own display scale. The discussion identified millimeters as a common convention in 3D printing and called for verifying it with STL vendors. [W3C discussion](https://www.w3.org/2026/12/01-immersive-web-minutes.html#5634)

### Complexity limits

The importer rejects files with more than 1,398,101 facets across all solids, derived from the 4,194,304-vertex budget at three vertices per facet. Facets count before zero-area facets are discarded. For binary STL, the 64 MiB file limit reduces the maximum to 1,342,175 facets after accounting for the 84-byte header and 50-byte records. ASCII STL is also subject to the 64 MiB file limit.

The model-space bounds must fit in finite 32-bit floats, including their side lengths, diagonal, and far corner.

### Format extensions

The baseline uses standard STL triangle geometry. Colors, textures, and material definitions are outside that geometry payload. The `<model>` element's `surfacecolor` attribute specifies the base (diffuse) color of the STL model's default material using CSS `<color>` syntax. Its alpha component is ignored, so the material remains fully opaque. If the attribute is absent, empty, or invalid, the default color is opaque white. [Surfacecolor attribute](https://immersive-web.github.io/model-element/#surfacecolor-attribute) · [GitHub issue #189](https://github.com/immersive-web/model-element/issues/189)

## Format selection and fallback

Authors can provide several `<source>` entries with their MIME types. A browser skips entries with an unsupported type, so an STL source can be followed by a GLB or USDZ source. An image inside `<model>` can serve as fallback content. [HTML model element proposal](https://immersive-web.github.io/model-element/)
