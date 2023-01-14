This page will explain how to create a basic app in daxa that can load a model and display it with a camera controller.

The daxa repo provides several samples that show daxa use and also serve as tests. This wiki page is meant as a tutorial to those who are already familiar with apis like vulkan or dx12 and want to see how to write an app with daxa. This tutorial will go into specific detail on daxa's special features and design decisions.

# Setup

TODO(init code with explanation)

# Triangle

TODO(triangle raster pipeline)

TODO(triangle shaders)

TODO(renderpass)

# Camera

TODO(just paste camera controller code and one sentence explanation)

TODO(add a global constant buffer and add the camera to it)

TODO(show code to upload globals per frame)

# Loading model

TODO(setup cgltf)

TODO(setup model files)

TODO(ultra simple scene struct)

TODO(object file to scene (ALL HARDCODED))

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

TODO(finish code for this section)

# render model

TODO(create pipeline)

TODO(set up renderpass)

## buffer access in daxa

With daxa the user can either pass a buffer pointer or a buffer id to the shader via push constant or a buffer. the id can be converted to a pointer, the pointers can be used to read and write the buffer directly. 

There is never a need to bind buffers or similar, they are immediately available in shaders via their address.

An example of how to access a buffer in daxa:

```glsl
#include <daxa/daxa.glsl>

struct PushConst
{
  daxa_BufferPtr(u32) buffer_ptr;
  daxa_BufferId buffer_id;
};
layout(push_constant, scalar) uniform Push{
  PushConst push;
};

...
void main()
{
  u32 value = deref(push.buffer_ptr);
  daxa_BufferPtr(u32) ptr2 = (daxa_BufferPtr(u32))push.buffer_id;
  u32 value2  = deref(ptr2);
}

```

More detail on this can be found here (https://github.com/Ipotrick/Daxa/wiki/Shader-Integration).

## vertex buffer access in daxa

Daxa does not have a command buffer function to bind vertex buffers. This is due to a few reasons:
* daxa allows for buffer access throu buffer pointers, wich can be given to the shader with a field in the push constant.
* binding the vertex buffer on the cpu actually costs performance, while writing a field in an uploaded struct is basically free in this case.
* benchmarks show there is no gpu side performance difference on desktop
* vulkan's vertex buffer api surface is pretty big, while giving the user no advantage over normal buffer access.
* using a normal buffer is much simpler for the user and daxa's implementation.
* not giving users access outdated api makes them write simpler code. 

TODO(write shared push constant file)

TODO(write shaders)

TODO(pretty image)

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

### virtual index buffer

We need to somehow know which vertex belongs to which mesh. This can be done bu a secondary buffer wich stores one uint object index per triangle. But here i wanted to showcase a very intresting technique to only use the index buffer to also store the object id. This allows us to use less memory bandwidth when writing out hte culling result wich can get us quite nice performance gains.

Instead of storing real vertex indices in the index buffer, we will store "virtual vertex ids". A virtual vertex id is unique per vertex. This means two objects with the same mesh will have the same vertices and vertex indices but different vertex id's when instanced!

A virtual vertex id is made up of 16 bits object id and 16 bit vertex index. This limits us to 65.536 objects and 65.536 vertices per object wich is not nessecarily optimal for a more sufisticated renderer but it is enough for this tutorial. In a real renderer one could for example have a 24/8 split, where the first 24 bit index into a list of visible meshlets and the second one into the meshlets vertices.

This index buffer will do everything we need, wich is exploiting hte vertex cache of the gpu. This is guaranteed as each vertex has a unique id wich is used by the hardware to identify possible reuse, just like with a normal index buffer.

## culling pipeline

The culling will be very simple frustrum culling. The shader will go over all the entities and check if they are visible in the frustum.


## changes to rendering

One big indirect draw based on the index buffer information.



To be clear here, this layout is specifically made to be easy to implement for this tutorial. For a more "real" implementation fake indices can still be used to great effect. For example