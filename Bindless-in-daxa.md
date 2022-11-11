# Bindless?
Daxa uses bindless for all shader resources. Bindless here means that the user of the api does not need to explicitly "bind" a ressource like a buffer or image before it is usable in a shader. Instead any shader accessable resource is always available via the ressources id. So one could even store the ids into a buffer, then read the buffer and use the ids to access the ressources in another shader.

The name bindless stems from the Nvidia OpenGL extension called bindless textures, wich are the main inspiration for this sheme.

In daxa bindless is the only option to access ressources. This is not nessecary, descriptor indexing can be used well without the sheme daxa is using. But in daxa i try to have only one way to do a thing. Previously daxa had manual resource binding (OpenGL style) and simplified descriptor sets (Vulkan Style) in addition to bindless access. But after some time i realized that i (and other users) always used the bindless way, so i removed the non bindless options.

To transport shader resources to any shader, the user must use a push constant, or use a buffer containing resource ids.

The main benefits of this are:
* User does not need to be concerned of accidentally aliasing bindings in large multi entry point files.
* Cpu overhead of writing/updating and binding descriptor sets is drastically reduced.
* Ability to treat a resource (in daxa a resource id or ref) like any other struct creates a sinpler, more consistent api.
* Storing id's (and refs) of resources in buffers allows more more convenient gpgpu, as the gpu can directly generate inputs for a following shader.

Main downsides are:
* Many smaller parts of bindless arent properly supported on older gpus, so using full bindless excludes these.
* Most debuging tools struggle with descriptor indexing and give a lot of false positives on unused resources.

# Implementation of bindless in vulkan

## Daxas only descriptor set

The core idea behind bindless is that the user does not interact with any binding of resources but simply uses a handle inside the shader to access it. In daxa every resource gets bound to a very large descriptor set on creation. This means that all resources are always bound to this set while alive. This descriptor set is immediately bound once as soon as a command list is started, making the descriptors always available.

One way to access all resources in daxa in a shader is via its id. The id contains an index and a version number.

The index is used to index a descriptor array, Vulkan natively supports descriptor arrays inside of descriptor sets. 
To enable dynamic indexing of these descriptor arrays vulkan exposes and optional feature called descriptor indexing. This feature is core with vulkan 1.3 and can be enabled on device creation.

A descriptor array can only hold descriptors of the same type, looking up `VkDescriptorType` in the vulkan spec, one can see there is only a handfull of descriptor types (ignoring vendor specific extensions): 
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

Now many of these descriptor types are not used in daxa. For example the typical usecase for dynamic uniform and storage buffer bindings is to bind a part of a larger buffer each drawcall. I have not found a use case where dynamic bindings make sense in daxa when the user never has the ability to bind things manually, so these descriptor types are not used in daxa.

Daxa also does not support Renderpasses, combined image samplers, texel images or raytracing. And as daxa (currently) still supports Nvidia pascal on windows and earlier, it cant use uniform buffers as those are limited to 64 per descriptor set on these devices.

This limits the potential descriptor types down to the following:
* VK_DESCRIPTOR_TYPE_SAMPLER
* VK_DESCRIPTOR_TYPE_SAMPLED_IMAGE
* VK_DESCRIPTOR_TYPE_STORAGE_IMAGE
* VK_DESCRIPTOR_TYPE_STORAGE_BUFFER

These descriptors now easily map to samplers, images and buffers. Each samplerid's index directly indexes into a descriptor array of `VK_DESCRIPTOR_TYPE_SAMPLER`, each imageid index maps to a descriptor in the arrays for `VK_DESCRIPTOR_TYPE_SAMPLED_IMAGE` and `VK_DESCRIPTOR_TYPE_STORAGE_IMAGE` and each bufferid's index maps to one descriptor in the `VK_DESCRIPTOR_TYPE_STORAGE_BUFFER` descriptor array.

So daxas descriptor set contains the following bindings for the main resources:
* #define DAXA_STORAGE_BUFFER_BINDING 0
* #define DAXA_STORAGE_IMAGE_BINDING 1
* #define DAXA_SAMPLED_IMAGE_BINDING 2
* #define DAXA_SAMPLER_BINDING 3

Daxa also stores all the buffer device addresses in one buffer, to allow id to address conversion inside shaders:
* #define DAXA_BUFFER_DEVICE_ADDRESS_BUFFER_BINDING 4

Daxa simply creates a descriptorset and pool that can hold up to 1 million descriptors. This is hardcoded for simplicity.
This poses a problem, as in vulkan it is invalid to have partially bound descriptors (empty descriptors in a bound set). Vulkan provides a nice "trust me bro" flag, that allows us to ignore this limitation and have sets that have empty non bound descriptors.

Another problem is that vulkan does not allow the modification of unused descriptors in a set, when the set is currently used on the gpu. Here vulkan also provides a simple flag to allow modification of unused descriptors. To ensure that daxa does not accidentally overwrite a descriptor that is really in use on the gpu, daxa deferres resource descruction based on a timeline semaphores value. The user still needs to make sure he does not access dangling resource ids in a shader, as there is currently no validation for that in daxa. But even if the user accidentally uses a dangling resource, daxa most likely saves from a device lost by overwriting the descriptor of a descroyed resource with a nulldescriptor.

Summary of flags used in descriptor set creation:

For each of the resource table bindings the following `VkDescriptorBindingFlags` are set:
`VK_DESCRIPTOR_BINDING_UPDATE_UNUSED_WHILE_PENDING_BIT | VK_DESCRIPTOR_BINDING_PARTIALLY_BOUND_BIT | VK_DESCRIPTOR_BINDING_UPDATE_AFTER_BIND_BIT`

The descriptor pool is created with the flag `VK_DESCRIPTOR_POOL_CREATE_UPDATE_AFTER_BIND_BIT`.

## Descriptor set Layout
As the set is always the same, the oly possible difference the layout can have is the push constant range size. Daxa simply defines 64 descriptor set layouts for 64 different push constant sizes.

Descriptor set layouts sadly are not always compatible. Lets say we have two layouts A and B wich are incompatible. When a set is bound on layout A and then a pipeline with layout B is bound, we now need to rebind the set because the layouts are incompatible. Sadly pushconstant size is one of the things that make layouts incompatible. This means that daxa needs to rebind the descriptor set when a new pipeline is bound that is incompatible with the previous layout (eg. different push constant size). This still does not pose a big problem. Pipeline change is much more expensive then binding a set, so this cost is practically irrelevant.

## glsl integration
Vulkan glsl procides new layout qualifiers to declare in what set and binding a uniform belongs into.

```
layout(set = s, binding = b) ...
```

As these are always known in daxa, daxa defines a resource tabe in daxa.glsl for all resources except for buffers.
Now in glsl a lesser known fact is that one can alias uniforms. One can define two uniforms with the same set and binding but different glsl types.

So for example:

```
layout(set = 0, binding = 0) uniform texture2D tex;
layout(set = 0, binding = 0) uniform textureCube cubeTex;
```
Is valid and will work, AS LONG AS they are not used at the same time, as only one of them can contain a valid descriptor that fits the shader type.

This means that we can use one single descriptor array for all textures for example, as we can make an alias for all glsl texture types for the sampled image descriptor array. Daxa uses some ugly makro magic to define all these aliases automatically, the user can simple access any of them with a convenient function, without directly interacting with these aliased talbes.

Samplers are even simpler in vulkan glsl, as there is only one sampler type wich is also just called `sampler`.

Buffers are much more complicated tho. In vulkan glsl one can define a storage buffer like so:
```
layout(binding = 0, set = 0) buffer BufferBlockName
{
    fields...
} buffer_name;
```
In vulkan there is another buffer syntax via buffer device address. Instead of defining a normal buffer block one defines a reference block. Syntactically very similar but also redundant if the user wants to use a buffer in both ways. For simplicity daxa provides the following makro:
```
DAXA_DECL_BUFFER_STRUCT(BufferStructName, BufferStructBody);
```
This makro defines a plain struct (it also defines a struct for c++ if code sharing is enabled), a buffer block and a buffer reference block. Besides these there are also coherent, wrapped (defining a buffer wichs content is the defined struct as the only member) and readonly variants defined. This enables all daxa buffer functions detailed in the daxa shader library wiki page.