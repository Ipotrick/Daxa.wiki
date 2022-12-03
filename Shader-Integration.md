Part of Daxa is making shader development easier.
This includes support for code sharing between GLSL/HLSL and C++, but also integration with the rest of Daxa.

NOTE: Currently only the GLSL shader integration is maintained!

# Bindless integration (GLSL)

# Motivation

The way Daxa does bindless is quite cumbersome with "normal" non-sugared GLSL syntax. To access a GLSL `texture2D` for example the user would need to do all this:

```glsl
#include <daxa/daxa.glsl>
layout(set = 0, binding = DAXA_SAMPLED_IMAGE_BINDING) uniform texture2D image2DTable[];
layout(set = 0, binding = DAXA_SAMPLER_BINDING) uniform sampler samplerTable[];

layout(push_constant, scalar) uniform Push
{
    uint texture_index;
    uint sampler_index;
};

void main()
{
    vec2 uv = ...;
    vec4 value = texture(
        sampler2D(
            image2DTable[nonUniformEXT(texture_index)], 
            samplerTable[nonUniformEXT(sampler_index)]
        ), 
        uv
    );
}
```
This is quite a mouthful compared to non-bindless GLSL:
```glsl
layout(set = 0, binding = 0) uniform texture2D t;
layout(set = 0, binding = 1) uniform sampler s;

void main()
{
    vec2 uv = ...;
    vec4 value = texture(sampler2D(t,s), uv);
}
```

Declaring the tables in this example might seem ok to do, but it can get unreadable and error prone. It is also unnecessary to declare the tables for every used type as all tables could get predefined. Another problem here is that we do not have any type safety, we just index with any uint into the table. One could accidentally give any old index into the tables and potentially read some random garbage from a table entry that has no value!

## Bindless resource access (Images and samplers)

Daxa has mirrored types for the host side ids for buffers, images and samplers to access resources in a bindless fashion. They are called `daxa_BufferId`, `daxa_ImageId` and `daxa_SamplerId` in shared files. The user can upload these ids via a push constant or buffer and then access them in the shader to get the GLSL side equivalent. 

Daxa provides the following functions for accessing:
```glsl
GLSL_IMAGE_TYPE       daxa_get_image(  GLSL_IMAGE_TYPE,       daxa_ImageId)
GLSL_TEXTURE_TYPE     daxa_get_texture(GLSL_TEXTURE_TYPE,     daxa_ImageId)
sampler               daxa_get_sampler(                       daxa_SamplerId)
```

If the user decides they want to declare their own table alias for any reason, Daxa also provides functions to get the table index from the id (the texture/sampled-image and image/storage-image indices into the tables are the same):

```glsl
daxa_u32 daxa_id_to_index(daxa_ImageId id);
daxa_u32 daxa_id_to_index(daxa_SamplerId id);
```

Now an example with the functions and ids described above:
```glsl
#include <daxa/daxa.glsl>

layout(push_constant, scalar) uniform Push
{
    daxa_ImageId image_id;
    daxa_SamplerId sampler_id;
};

void main()
{
    vec2 uv = ...;
    vec4 value = texture(
        sampler2D(
            daxa_get_texture(texture2D, image_id), 
            daxa_get_sampler(sampler_id), 
        ), 
        uv
    );
}
```

This is already a bit nicer, but still has some problems. First one is that the user needs to construct a samplerXY object every time they want to access a texture. They also need to name the exact GLSL type every time the image is sampled. 

## Typed bindless image handles

To improve on the syntax, Daxa provides typed image handles. They follow this naming scheme:
```
(daxa_)?(RW)?Image(1D|2D|3D|1DArray|2DArray|2DMS|2DMSArray)(f32|i32|u32|i64|u64)
```

Fist comes the "daxa_" prefix, that can be disabled with `#define DAXA_ENABLE_NAMESPACE 0`.

Then there is an optional "RW", which denotes if the image handle is referring to a storage image or a sampled image. RW stands for read-write here.

Then the name Image is followed by the type of image (1D/2D/3D/1DArray/2DArray/2DMS/2DMSArray). These match the GLSL equivalent directly. So for example a daxa_Image2Df32 would correspond to a GLSL texture2D.

The last thing is the scalar type.

Daxa also provides optional GLSL function overloads for all these types. These can be enabled by defining the following names:
```
DAXA_ENABLE_IMAGE_OVERLOADS_BASIC 1
DAXA_ENABLE_IMAGE_OVERLOADS_ATOMIC 1
DAXA_ENABLE_IMAGE_OVERLOADS_64BIT 1
DAXA_ENABLE_IMAGE_OVERLOADS_MULTISAMPLE 1
```

Now an example with the typed image handles:

```glsl
#include <daxa/daxa.glsl>
layout(push_constant, scalar) uniform Push
{
    daxa_Image2Df32 image;
    daxa_SamplerId sampler_id;
};

void main()
{
    vec2 uv = ...;
    vec4 value = texture(image, sampler_id, uv);
}
```

This syntax is heavily influenced by the GLSL extension by nvidia called GL_NV_bindless_texture, which allows very similar bindless syntax in shaders.

The host code equivalent of these strongly typed image handles is a `daxa::types::ImageId` or `daxa::types::ImageViewId`.

## Bindless Buffers

Buffers face an even greater problem with bindless at first glance. Daxa can not define things in advance for buffers, as they are user defined and not a finite set like images. So the user must do all the accessing themselves. An example:

```glsl
#include <daxa/daxa.glsl>

layout(set = 0, binding = DAXA_STORAGE_BUFFER_BINDING, scalar) readonly buffer BufferName
{
    int data;
} 
bufferTable[];

layout(push_constant, scalar) uniform Push
{
    daxa_BufferId buffer_id;
};

void main()
{
    int value = bufferTable[nonUniformEXT(daxa_id_to_index(buffer_id))].data;
}
```

This is error prone due to no type safety and ugly due to having to index the table every time the buffer is used. 

To fix those problems partly, Daxa provides the macro "DAXA_DECL_BUFFER(BUFFER_NAME, BODY)", which can be used to declare buffers like so:

```
DAXA_DECL_BUFFER(
    BufferName,
    {
        int data;
    }
)
```

This macro allows Daxa to declare a table alias and accessor function overloads behind the back, inside the macro expansion! An example with the macro:

```glsl
#include <daxa/daxa.glsl>

DAXA_DECL_BUFFER(
    MyBuffer,
    {
        int data;
    }
)

layout(push_constant, scalar) uniform Push
{
    daxa_BufferId buffer_id;
};

void main()
{
    int value = daxa_get_buffer(MyBuffer, buffer_id).data;
}
```

## Typed Bindless Buffer Handles

Now untyped buffer access faces the same problems as untyped image access. It is less readable and more error prone.

Luckily GLSL provides an extension (GL_EXT_buffer_reference), which allows the user to use buffer pointers on the gpu but also greatly enhance the syntax! More on this extension here: 
* https://www.google.com/search?client=firefox-b-d&q=buffer+device+address+glsl
* https://community.arm.com/arm-community-blogs/b/graphics-gaming-and-vr-blog/posts/vulkan-buffer-device-address

With this extension, I was able to implement typed, pointer-like Buffer handles for Daxa.
The user still declares buffers like shown in the previous section. If a buffer is declared with that macro, Daxa will define a pointer type for that buffer under the name "daxa_RWBuffer##BUFFER_NAME", "daxa_Buffer##BUFFER_NAME" and alternative syntax: "daxa_Buffer(BUFFER_NAME)" and "daxa_RWBuffer(BUFFER_NAME)".

These handles can be casted to and from 64 bit addresses, one can even do pointer arithmetic on the integers:
```glsl
#include <daxa/daxa.glsl>
DAXA_DECL_BUFFER(
    MyBuffer,
    {
        int data;
    }
)

layout(push_constant, scalar) uniform Push
{
    daxa_BufferMyBuffer b;
    // With alternative syntax:
    // daxa_Buffer(MyBuffer) b;
};

void main()
{
    int data0 = b.data;
    uint64_t address = (uint64_t)b;
    address += 4; // 4 = sizeof(int)
    b = daxa_BufferMyBuffer(address)
    // With alternative syntax:
    // b = daxa_Buffer(MyBuffer)(address);
    int data1 = b.data;
}
```

The Daxa buffers also have partial pointer semantics.
One can use the subscript operator to treat the buffer as a pointer to an array of its declared elements. Pointer arithmetic directly on the buffer type instead of the casted address also works.

```glsl
...

DAXA_DECL_BUFFER_STRUCT(
    VertexPosition,
    {
        daxa_f32vec3 position;
    }
)

void main()
{
    daxa_Buffer(VertexPosition) vertex_positions = ...;

    daxa_f32vec3 vertex_pos0 = vertex_positions[0].position;
    daxa_f32vec3 vertex_pos1 = vertex_positions[1].position;
    daxa_f32vec3 vertex_pos2 = vertex_positions[2].position;

    vertex_positions += 3;
    daxa_f32vec3 vertex_pos3 = vertex_positions.position;
    vertex_positions += 1;
    daxa_f32vec3 vertex_pos4 = vertex_positions.position;
    vertex_positions += 1;
    daxa_f32vec3 vertex_pos5 = vertex_positions.position;
}
```

The host side equivalent of the strongly typed buffer is `daxa::types::BufferDeviceAddress`.

Daxa also has a convenience function to retrieve the address of a buffer via the BufferId inside the shader:
```glsl
daxa_u64 daxa_id_to_address(BufferId)
```

Example usage:
```glsl
#include <daxa/daxa.glsl>

DAXA_DECL_BUFFER(
    MyBuffer,
    {
        int data;
    }
)

layout(push_constant, scalar) uniform Push
{
    daxa_BufferId buffer_id;
};

void main()
{
    uint64_t address = daxa_id_to_address(buffer_id);
    daxa_Buffer(MyBuffer) buffer_from_id = daxa_Buffer(MyBuffer)(address);
}
```

# Code Sharing Between GLSL, HLSL and C++

Daxa provides headers for code sharing and the shader integration. In files that are shared one must include 
`<daxa/daxa.inl>`. The header with that can then be included in GLSL/HLSL and C++.

The shader headers are called `daxa.glsl` and `daxa.hlsl`.

All things defined in the shared and shader headers are prefixed with "daxa_". This prefix acts as a namespace for these files.

Daxa also gives the user the option to redefine certain names without the prefix by defining `DAXA_ENABLE_NAMESPACE 0`, or `DAXA_ENABLE_NAMESPACE_PRIMITIVES 0`.

Daxa declares primitive types that can be used in shared files. These will be defined as the language specific thing via macros. An example:

| shared       | GLSL | C++/daxa.hpp         |
| :----------- | :--- | :------------------- |
| daxa_u32     | uint | daxa::types::u32     |
| daxa_f32vec2 | vec2 | daxa::types::f32vec2 |


Daxa also provides counterparts for all the strongly typed handles and resource ids:
| shared/GLSL              | C++                              |
| ------------------------ | :------------------------------- |
| daxa_Buffer(TYPE)        | daxa::types::BufferDeviceAddress |
| daxa_RWImage(DIM,SCALAR) | daxa::types::Image(View)?Id      |
| daxa_Image(DIM,SCALAR)   | daxa::types::Image(View)?Id      |
| daxa_BufferId            | daxa::types::BufferId            |
| daxa_ImageId             | daxa::types::Image(View)?Id      |
| daxa_SamplerId           | daxa::types::SamplerId           |

One can declare structs like normal in shared files:

```
struct MyStruct
{
    daxa_u32 field;
};
```

These shared structs can be used for push constants for example.

When the buffer body does not contain any variable length arrays, another very useful macro is `DAXA_DECL_BUFFER_STRUCT`. This macro works just like `DAXA_DECL_BUFFER` but it also declares a struct in the shader and C++. This makes initializing, data up and downloading much easier and avoids code duplication.

# daxa.glsl

## Layouts And Bindings

The user must never declare a resource or a resource table like it would otherwise be usual with GLSL. Daxa declares all necessary GLSL constructs in daxa.glsl and convenient functions and macros to easily access any shader resource via id (or buffer device address/ buffer reference).
The user can however still declare their own table aliases for the descriptor set.
Daxa defines the following macros that can be used to declare bindings more easily.
It is highly recommended to use these macros if one decides to do their own bindings, as that allows the implementation of Daxa (for example the set of binding index) to change in the future without breaking ones code.

* `#define DAXA_STORAGE_IMAGE_BINDING 1`
* `#define DAXA_SAMPLED_IMAGE_BINDING 2`
* `#define DAXA_SAMPLER_BINDING 3`

* `#define DAXA_BUFFER_REFERENCE_LAYOUT layout(scalar, buffer_reference, buffer_reference_align = 4)`
* `#define DAXA_STORAGE_IMAGE_LAYOUT layout(binding = DAXA_STORAGE_IMAGE_BINDING, set = 0)`
* `#define DAXA_SAMPLED_IMAGE_LAYOUT layout(binding = DAXA_SAMPLED_IMAGE_BINDING, set = 0)`
* `#define DAXA_SAMPLER_LAYOUT layout(binding = DAXA_SAMPLER_BINDING, set = 0)`
