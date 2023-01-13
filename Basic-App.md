This page will explain how to create a basic app in daxa that can load a model and display it with a camera controller.

This page is intended to highlight the special features daxa has that differentiates it from raw vulkan.

# Setup

# Triangle

# Camera

# Loading model

# render model

## gpu side data

Daxa's ressource model is relatively unique and allows resource handles to be stored in raw memory. This allows for very convenient memory management and scene representation on the gpu. This is furthor aided by daxas ability to store and reinterpret cast raw buffer pointers.

The following structs are representing the mesh on the gpu side:

```glsl
// file: shared.inl

#include <daxa/daxa.inl>

struct GPUMesh
{
  daxa_f32mat4x4 transform;
  daxa_Texture2Df32 albedo;
  daxa_BufferPtr(f32vec3) vertex_positions;
  daxa_BufferPtr(f32vec2) vertex_uvs;
  daxa_u32 vertex_count;
};
```

As one can see this simple struct, wich is available in cpu and gpu code, contains all the nessecary information to render the mesh inside the shader itself. There is no need for a descriptorset, descriptor set layout or pool, neither does the pipeline need to know of any of the ressources passed to the shader in creation! 

This design simplifies the backend of daxa as well as your apps significantly.

As will be seen later this design allows for very easy and natural gpu driven programming.

# gpu driven culling

Now we will render the mesh many times in different positions.

We will use a compute shader to determine if an object is visible.

We will use one per frame index buffer, generated at runtime containing everything visible in that frame.
We will add two new arrays (better for cache coherency in our case), wich will have one entry per object:

```glsl
...

struct GPUMeshIndices
{
  daxa_BufferPtr(u32) indices;
  daxa_u32 index_count;
};

struct GPUMeshAABB
{
  ...
};
```

These structs will be used by the culling shader to determine if an object is visible and to write out the indices to the shared index buffer.

## changes to mesh loading
TODO(show code changes to create the new stuff)
TODO(show how the entities are generated in a grid (256 entities spawned)

## culling pipeline

The culling will be very simple frustrum culling. The shader will go over all the entities and check if they are visible in the frustum.


## changes to rendering

One big indirect draw based on the index buffer information.

Each index will be made up of two parts, object id and object mesh index. The first half is the object id, the second the mesh index.
the object id is used to retrieve object specific data, the mesh id to get the vertices.