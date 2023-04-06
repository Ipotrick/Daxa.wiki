# Bindless?
**In this wiki page i will explain how the bindless API in Daxa is implemented with vulkan. It also explains the benefits and drawbacks of a purely bindless API. This page is not important to read for anyone looking forward to using Daxa, but meant for someone who is interested in the vulkan details.**

Daxa uses bindless for all shader resources. Bindless here means that the user of the API does not need to explicitly "bind" a resource (ie. a buffer or an image) before it is usable in a shader. Instead, any shader-accessible resource is always available via the ID of the resource. So one could even store the IDs in a buffer, then read the buffer and use the IDs to access the resources in another shader.

The name bindless stems from the Nvidia OpenGL extension called [bindless textures](https://www.nvidia.com/en-us/drivers/bindless-graphics/), which is the main inspiration for this scheme.

In Daxa, bindless is the only option to access shader resources. This is not necessary, descriptor indexing can be used well without the scheme Daxa is using. In Daxa, however, I try to have only one way to do a thing. Previously Daxa had manual resource binding (OpenGL style) and simplified descriptor sets (Vulkan Style) in addition to bindless access. But after some time I realized that I (and other users) always used the bindless way, so I removed the non-bindless options.

To transport shader resources to any shader, the user must use either a push constant or a buffer containing resource IDs.

The main benefits of this are:
* User does not need to be concerned about accidentally aliasing bindings in large multi-entry point files.
* CPU overhead of writing/updating and binding descriptor sets is drastically reduced.
* Ability to treat a resource (in Daxa a resource ID or ref) like any other struct creates a simpler, more consistent API.
* Storing IDs (and refs) of resources in buffers provides a more convenient general-purpose GPU, as the GPU can directly generate inputs for the following shader.

The main downsides are:
* Some gpu's do not fully support bindless in some capacity, reducing support for older devices.
* Most debugging tools struggle with descriptor indexing and give a lot of false positives on unused resources.

# Implementation of bindless in Vulkan

## Daxa's only descriptor set

The core idea behind bindless is that the user does not interact with any binding of resources but simply uses a handle inside the shader to access it. In Daxa, every resource gets bound to a very large descriptor set on creation. This means that all resources are always bound to this set while alive. This descriptor set is immediately bound once for every binding of a pipeline, making the descriptors always available.

> Note: The reason that the descriptor set needs to be rebound for every pipeline is because each pipeline may have a different "pipeline layout", which (in Daxa) only happens due to differing push constant sizes, which we'll talk about later. We could make it a single binding per command list if we were to have just a max-size push constant layout, however testing is required to see if this has a performance impact.

One way to access all resources in Daxa in a shader is via its ID. The ID contains an index and a version number.

The index is used to index a descriptor array, and Vulkan natively supports descriptor arrays inside of descriptor sets. 
To enable dynamic indexing of these descriptor arrays, Vulkan exposes an optional feature called [descriptor indexing](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VK_EXT_descriptor_indexing.html). This feature is core with Vulkan 1.3 and can be enabled on device creation.

A descriptor array can only hold descriptors of the same type. Looking up `VkDescriptorType` in the Vulkan spec, one can see there are only a handful of descriptor types (ignoring vendor-specific extensions): 
* VK_DESCRIPTOR_TYPE_SAMPLER
* VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER
* VK_DESCRIPTOR_TYPE_SAMPLED_IMAGE
* VK_DESCRIPTOR_TYPE_STORAGE_IMAGE
* VK_DESCRIPTOR_TYPE_UNIFORM_TEXEL_BUFFER
* VK_DESCRIPTOR_TYPE_STORAGE_TEXEL_BUFFER
* VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER
* VK_DESCRIPTOR_TYPE_STORAGE_BUFFER
* VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER_DYNAMIC
* VK_DESCRIPTOR_TYPE_STORAGE_BUFFER_DYNAMIC
* VK_DESCRIPTOR_TYPE_INPUT_ATTACHMENT
* VK_DESCRIPTOR_TYPE_ACCELERATION_STRUCTURE_KHR

Many of these descriptor types are not used in Daxa. For example, the typical use-case for dynamic uniform and storage buffer bindings is to bind a part of a larger buffer for each draw call. I have not found a use-case where dynamic bindings make sense in Daxa when the user never can bind things manually, so these descriptor types are not used in Daxa.

Daxa also does not support Renderpasses, combined image samplers, texel images, or raytracing. And, as Daxa still supports Nvidia pascal (for now), it can't use uniform buffers - as those are limited to 64 per descriptor set on these devices.

This limits the potential descriptor types down to the following:
* VK_DESCRIPTOR_TYPE_SAMPLER
* VK_DESCRIPTOR_TYPE_SAMPLED_IMAGE
* VK_DESCRIPTOR_TYPE_STORAGE_IMAGE
* VK_DESCRIPTOR_TYPE_STORAGE_BUFFER

These descriptors easily map to samplers, images, and buffers. Each sampler's index directly indexes into a descriptor array of `VK_DESCRIPTOR_TYPE_SAMPLER`, and each ImageID index maps to a descriptor in the arrays for `VK_DESCRIPTOR_TYPE_SAMPLED_IMAGE` and `VK_DESCRIPTOR_TYPE_STORAGE_IMAGE` and each BufferID's index maps to one descriptor in the `VK_DESCRIPTOR_TYPE_STORAGE_BUFFER` descriptor array.

So Daxa's descriptor set contains the following bindings for the main resources:
* #define DAXA_STORAGE_BUFFER_BINDING 0
* #define DAXA_STORAGE_IMAGE_BINDING 1
* #define DAXA_SAMPLED_IMAGE_BINDING 2
* #define DAXA_SAMPLER_BINDING 3

Daxa also stores all the buffer device addresses in one buffer, to allow it to address conversion inside shaders:
* #define DAXA_BUFFER_DEVICE_ADDRESS_BUFFER_BINDING 4

Daxa simply creates a descriptor set and pool that can hold up to 1 million descriptors. This is hardcoded for simplicity.
This poses a problem, as in Vulkan it is invalid to have partially bound descriptors (empty descriptors in a bound set). Vulkan provides a nice "trust me bro" flag, that allows us to ignore this limitation and have sets that have empty unbound descriptors.

Another problem is that Vulkan does not allow the modification of unused descriptors in a set when the set is currently used on the GPU. Here Vulkan also provides a simple flag to allow the modification of unused descriptors. To ensure that Daxa does not accidentally overwrite a descriptor that is really in use on the GPU, Daxa defers resource destruction based on a timeline semaphores value. The user still needs to make sure he does not access dangling resource IDs in a shader, as there is currently no validation for that in Daxa. But even if the user accidentally uses a dangling resource, Daxa most likely saves from a device lost by overwriting the descriptor of a destroyed resource with a null descriptor.

Summary of flags used in descriptor set creation:

For each of the resource table bindings the following `VkDescriptorBindingFlags` are set:
`VK_DESCRIPTOR_BINDING_UPDATE_UNUSED_WHILE_PENDING_BIT | VK_DESCRIPTOR_BINDING_PARTIALLY_BOUND_BIT | VK_DESCRIPTOR_BINDING_UPDATE_AFTER_BIND_BIT`

The descriptor pool is created with the flag `VK_DESCRIPTOR_POOL_CREATE_UPDATE_AFTER_BIND_BIT`.

## Descriptor set Layout
As the set is always the same, the only possible difference the layout can have is the push constant range size. Daxa simply defines 33 descriptor set layouts for 33 different push constant sizes. It's 33 because push constants can be zero size all the way up to 32 `uint`s in size, incremented by the device word size (4 bytes).

Descriptor set layouts sadly are not always compatible. Let's say we have two layouts A and B which are incompatible. When a set is bound on layout A and then a pipeline with layout B is bound, we now need to rebind the set because the layouts are incompatible. Sadly push-constant size is one of the things that make layouts incompatible. This means that Daxa needs to rebind the descriptor set when a new pipeline is bound that is incompatible with the previous layout (eg. different push constant size). This still does not pose a big problem. Pipeline change is much more expensive than binding a set, so this cost is practically irrelevant.

## GLSL integration
Vulkan GLSL provides new layout qualifiers to declare in what set and binding a uniform belongs.

```
layout(set = s, binding = b) ...
```

As these are always known in Daxa, Daxa defines a resource table in daxa.glsl for all resources except for buffers.
Now in GLSL, a lesser-known fact is that one can alias uniforms. One can define two uniforms with the same set and binding but different GLSL types.

So for example:

```
layout(set = 0, binding = 0) uniform texture2D tex;
layout(set = 0, binding = 0) uniform textureCube cubeTex;
```
This is valid GLSL. One can think of these definitions as an alias for the same descriptor binding. Accessing an alias at a particular is only valid, if and only if the descriptor type at that index of the binding corresponds to the GLSL type of the alias. For example if in the binding array there is a image view descriptor of type 2D sampled, then the user must only use the texture2D uniform to access that index!

This means that we can use one single descriptor array for all textures. For example, we can make an alias for all GLSL texture types with a sampled image descriptor array. Daxa pre-defines the most commonly used GLSL image and texture type aliases, so the user need not concern themselves with that.

Samplers are even simpler in Vulkan GLSL, as there is only one sampler type which is also just called `sampler` and need no aliasing.

Buffers in Daxa are mainly accessible via "Buffer pointers". Vulkan provides a feature called "buffer device address", which allows the host to get a device side memory address of a buffer. GLSL has a corresponding extension to use them in shaders directly to access the buffers. This is really convenient for many reasons: 
 - It's bindless
 - Allows for pointer arithmetic in shaders
 - Allows you to pass buffer pointers to shader functions for better abstraction within your shader
 - Having different pointers to the same buffer with offsets to more easily manage memory without creating `VkBuffer` objects. (really convenient for implementing gpu side memory allocators)

Daxa gets the device address of every buffer on creation, and lets the user retrieve it at any time. There is also a buffer containing all buffer device addresses for all buffers bound, which can be used to get the address of a buffer from the ID inside shaders too.

The shader side integration for accessing the buffers is done with the macro DAXA_ENABLE_BUFFER_PTR(StructName). This macro defines GLSL buffer references and accessor functions for the struct. After defining this macro for a struct type, the user can use the buffer ptr like it is described in the shader integration wiki page.

```glsl
#define DAXA_ENABLE_BUFFER_PTR(STRUCT_TYPE)                                                                      \
    DAXA_BUFFER_REFERENCE_LAYOUT buffer daxa_RWBufferPtr##STRUCT_TYPE { STRUCT_TYPE value; };                    \
    DAXA_BUFFER_REFERENCE_LAYOUT readonly buffer daxa_BufferPtr##STRUCT_TYPE { STRUCT_TYPE value; };             \
    daxa_RWBufferPtr##NAME daxa_id_to_rwbuffer_ptr##NAME(daxa_BufferId buffer_id)                                \
    {                                                                                                            \
        return daxa_RWBufferPtr##NAME(daxa_buffer_device_address_buffer.addresses[daxa_id_to_index(buffer_id)]); \
    }                                                                                                            \
    daxa_BufferPtr##NAME daxa_id_to_buffer_ptr##NAME(daxa_BufferId buffer_id)                                    \
    {                                                                                                            \
        return daxa_BufferPtr##NAME(daxa_buffer_device_address_buffer.addresses[daxa_id_to_index(buffer_id)]);   \
    }
```

the other buffer accessing functions are shared and do not need to be redefined for each struct type.

```glsl
layout(scalar, binding = DAXA_BUFFER_DEVICE_ADDRESS_BUFFER_BINDING, set = 0) readonly buffer daxa_BufferDeviceAddressBufferBlock { daxa_u64 addresses[]; }
daxa_buffer_device_address_buffer;
daxa_u64 daxa_id_to_address(daxa_BufferId buffer_id) { return daxa_buffer_device_address_buffer.addresses[daxa_id_to_index(buffer_id)]; }
#define deref(BUFFER_PTR) BUFFER_PTR.value
#define daxa_RWBufferPtr(STRUCT_TYPE) daxa_RWBufferPtr##STRUCT_TYPE
#define daxa_BufferPtr(STRUCT_TYPE) daxa_BufferPtr##STRUCT_TYPE
```