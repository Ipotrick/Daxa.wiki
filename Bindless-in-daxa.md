# Bindless?
Daxa uses bindless for all shader resources. Bindless here means that the user of the API does not need to explicitly "bind" a resource like a buffer or an image before it is usable in a shader. Instead, any shader-accessible resource is always available via the id of the resource. So one could even store the ids in a buffer, then read the buffer and use the ids to access the resources in another shader.

The name bindless stems from the Nvidia OpenGL extension called bindless textures, which is the main inspiration for this scheme.

In Daxa, bindless is the only option to access resources. This is not necessary, descriptor indexing can be used well without the scheme Daxa is using. But in Daxa, I try to have only one way to do a thing. Previously Daxa had manual resource binding (OpenGL style) and simplified descriptor sets (Vulkan Style) in addition to bindless access. But after some time I realized that I (and other users) always used the bindless way, so I removed the non-bindless options.

To transport shader resources to any shader, the user must use a push constant or use a buffer containing resource ids.

The main benefits of this are:
* User does not need to be concerned about accidentally aliasing bindings in large multi-entry point files.
* Cpu overhead of writing/updating and binding descriptor sets is drastically reduced.
* Ability to treat a resource (in Daxa a resource id or ref) like any other struct creates a simpler, more consistent API.
* Storing IDs (and refs) of resources in buffers provides a more convenient general-purpose GPU, as the GPU can directly generate inputs for the following shader.

The main downsides are:
* Many smaller parts of bindless aren't properly supported on older GPUs, so using full bindless excludes these.
* Most debugging tools struggle with descriptor indexing and give a lot of false positives on unused resources.

# Implementation of bindless in Vulkan

## Daxa's only descriptor set

The core idea behind bindless is that the user does not interact with any binding of resources but simply uses a handle inside the shader to access it. In Daxa, every resource gets bound to a very large descriptor set on creation. This means that all resources are always bound to this set while alive. This descriptor set is immediately bound once as soon as a command list is started, making the descriptors always available.

One way to access all resources in Daxa in a shader is via its id. The id contains an index and a version number.

The index is used to index a descriptor array, and Vulkan natively supports descriptor arrays inside of descriptor sets. 
To enable dynamic indexing of these descriptor arrays Vulkan exposes an optional feature called descriptor indexing. This feature is core with Vulkan 1.3 and can be enabled on device creation.

A descriptor array can only hold descriptors of the same type, looking up `VkDescriptorType` in the Vulkan spec, one can see there is only a handful of descriptor types (ignoring vendor-specific extensions): 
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

Now many of these descriptor types are not used in Daxa. For example, the typical use case for dynamic uniform and storage buffer bindings is to bind a part of a larger buffer for each draw call. I have not found a use case where dynamic bindings make sense in Daxa when the user never can bind things manually, so these descriptor types are not used in Daxa.

Daxa also does not support Renderpasses, combined image samplers, texel images, or raytracing. And as Daxa (currently) still supports Nvidia pascal on windows and earlier, it cant use uniform buffers as those are limited to 64 per descriptor set on these devices.

This limits the potential descriptor types down to the following:
* VK_DESCRIPTOR_TYPE_SAMPLER
* VK_DESCRIPTOR_TYPE_SAMPLED_IMAGE
* VK_DESCRIPTOR_TYPE_STORAGE_IMAGE
* VK_DESCRIPTOR_TYPE_STORAGE_BUFFER

These descriptors now easily map to samplers, images, and buffers. Each sampler's index directly indexes into a descriptor array of `VK_DESCRIPTOR_TYPE_SAMPLER`, and each ImageID index maps to a descriptor in the arrays for `VK_DESCRIPTOR_TYPE_SAMPLED_IMAGE` and `VK_DESCRIPTOR_TYPE_STORAGE_IMAGE` and each BufferID's index maps to one descriptor in the `VK_DESCRIPTOR_TYPE_STORAGE_BUFFER` descriptor array.

So texas descriptor set contains the following bindings for the main resources:
* #define DAXA_STORAGE_BUFFER_BINDING 0
* #define DAXA_STORAGE_IMAGE_BINDING 1
* #define DAXA_SAMPLED_IMAGE_BINDING 2
* #define DAXA_SAMPLER_BINDING 3

Daxa also stores all the buffer device addresses in one buffer, to allow it to address conversion inside shaders:
* #define DAXA_BUFFER_DEVICE_ADDRESS_BUFFER_BINDING 4

Daxa simply creates a descriptor set and pool that can hold up to 1 million descriptors. This is hardcoded for simplicity.
This poses a problem, as in Vulkan it is invalid to have partially bound descriptors (empty descriptors in a bound set). Vulkan provides a nice "trust me bro" flag, that allows us to ignore this limitation and have sets that have empty unbound descriptors.

Another problem is that Vulkan does not allow the modification of unused descriptors in a set when the set is currently used on the GPU. Here Vulkan also provides a simple flag to allow the modification of unused descriptors. To ensure that Daxa does not accidentally overwrite a descriptor that is really in use on the GPU, Daxa defers resource destruction based on a timeline semaphores value. The user still needs to make sure he does not access dangling resource ids in a shader, as there is currently no validation for that in Daxa. But even if the user accidentally uses a dangling resource, Daxa most likely saves from a device lost by overwriting the descriptor of a destroyed resource with a null descriptor.

Summary of flags used in descriptor set creation:

For each of the resource table bindings the following `VkDescriptorBindingFlags` are set:
`VK_DESCRIPTOR_BINDING_UPDATE_UNUSED_WHILE_PENDING_BIT | VK_DESCRIPTOR_BINDING_PARTIALLY_BOUND_BIT | VK_DESCRIPTOR_BINDING_UPDATE_AFTER_BIND_BIT`

The descriptor pool is created with the flag `VK_DESCRIPTOR_POOL_CREATE_UPDATE_AFTER_BIND_BIT`.

## Descriptor set Layout
As the set is always the same, the only possible difference the layout can have is the push constant range size. Daxa simply defines 64 descriptors set layouts for 64 different push constant sizes.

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
This is valid glsl. One can think of these definitions as an alias for the same descriptor binding. Accessing an alias at a particular is only valid, if and only if the descriptor type at that index of the binding correspondes to the glsl type of the alias. For example if in the binding array there is a image view descriptor of type 2D sampled, then the user must only use the texture2D uniform to access that index!

This means that we can use one single descriptor array for all textures. Dor example, as we can make an alias for all GLSL texture types for the sampled image descriptor array. Daxa predefines the most commonly used glsl image and texture type aliases, so the user must not concern themselfes with that.

Samplers are even simpler in Vulkan GLSL, as there is only one sampler type which is also just called `sampler` and need no aliasing. 

# THE FOLLOWING IS OUTDATED:

Buffers are much more complicated tho. In Vulkan GLSL one can define a storage buffer like so:
```
layout(binding = 0, set = 0) buffer BufferBlockName
{
    fields...
} buffer_name;
```
In Vulkan, there is another buffer syntax via buffer device address. Instead of defining a normal buffer block one defines a reference block. Syntactically very similar but also redundant if the user wants to use a buffer in both ways. For simplicity Daxa provides the following macro:
```
DAXA_DECL_BUFFER_STRUCT(BufferStructName, BufferStructBody);
```
This macro defines a plain struct (it also defines a struct for c++ if code sharing is enabled), a buffer block, and a buffer reference block. Besides these there are also coherent, wrapped (defining a buffer whose content is the defined struct as the only member) and read-only variants defined. This enables all Daxa buffer functions detailed in the Daxa shader library wiki page.