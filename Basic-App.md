This page will explain how to create a basic app in daxa that can load a model and display it with a camera controller.

The daxa repo provides several samples that show daxa use and also serve as tests. This wiki page is meant as a tutorial to those who are already familiar with apis like vulkan or dx12 and want to see how to write an app with daxa. This tutorial will go into specific detail on daxa's special features and design decisions.

# Setup
## Creating a daxa::Context

To do any Daxa API calls, one needs to create a `daxa::Context`.

```cpp
#include <daxa/daxa.hpp>

int main()
{
    daxa::Context context = daxa::create_context({.enable_validation = true});
}
```

A curious thing you will notice is that most function calls take a struct as a parameter.
This is done to emulate named parameters and also to enable out-of-order default argument values using c++20"s designated initializers.

Daxa is a relatively explicit API, but has a lot of defaults via struct default member values. This makes it much nicer to use in many cases.

Nearly all Daxa objects can be assigned a debug name in creation. This name is used in the error messages we emit, and is also displayed in tools like RenderDoc.

## Choosing a daxa::Device

To use a GPU, you must create a daxa::Device. This object represents the GPU and is used to issue commands to it.

As it is possible to have multiple GPUs in a system, one can create multiple `daxa::Device`s.
To choose a device from the available devices, one can optionally provide Daxa with a callback rating a device's suitability.

```cpp
daxa::Device device = context.create_device({
    .selector = [](daxa::DeviceProperties const & device_props) -> daxa::i32
    {
        daxa::i32 score = 0;
        switch (device_props.device_type)
        {
        case daxa::DeviceType::DISCRETE_GPU: score += 10000; break;
        case daxa::DeviceType::VIRTUAL_GPU: score += 1000; break;
        case daxa::DeviceType::INTEGRATED_GPU: score += 100; break;
        default: break;
        }
        score += static_cast<daxa::i32>(device_props.limits.max_memory_allocation_count / 1000);
        score += static_cast<daxa::i32>(device_props.limits.max_descriptor_set_storage_buffers / 1000);
        score += static_cast<daxa::i32>(device_props.limits.max_image_array_layers / 1000);
        return score;
    },
    .debug_name = "my device",
});
```

A notable thing here is that Daxa defines integer types to its own naming convention. What these types represent is very straightforward, the first letter is the datatype and the number is the bit width, so i32 is an integer with 32 bits, and f64 would be a floating point value with 64 bit width. These are identical to the primitive types in languages such as Rust. You can make them globally accessible without the namespace by `using namespace daxa::types;`

## Creating a daxa::Swapchain

To be able to render to a window, Daxa requires the user to create a swapchain for a system window.

Daxa itself is only a GPU API, so it can not create windows on its own. Creating a window must be handled by a windowing API like GLFW or SDL.

To create a Swapchain, Daxa needs a native window handle and a size. Optionally, the user can provide a debug name, surface format type selector, the additional image uses (image uses will be explained later), and present mode (this controls sync):

```cpp
daxa::Swapchain swapchain = device.create_swapchain({
    .native_window = native_window_handle, // this handle is given by the windowing API
    .width = window_width,
    .height = window_height,
    .surface_format_selector = [](daxa::Format format)
    {
        switch (format)
        {
        case daxa::Format::R8G8B8A8_UINT: return 100;
        default: return daxa::default_format_score(format);
        }
    },
    .present_mode = daxa::PresentMode::DOUBLE_BUFFER_WAIT_FOR_VBLANK, // traditional vsync
    // we need this non default usage flag, as we are going to clear (a transfer operation) the image later
    .image_usage = daxa::ImageUsageFlagBits::TRANSFER_DST,
    .debug_name = "my swapchain",
});
```

Now with the swapchain, the user can request a swapchain image to render to:

```cpp
daxa::ImageId swapchain_image = swapchain.acquire_next_image();
```

If all swapchain images are used in queued submissions to the GPU, the present call will block. `daxa::Swapchain::acquire_next_image()` will always immediately return (TODO(pahrens): ensure this is actually true).

## Retrieving a daxa::CommandList from the Device

To execute commands on the GPU, one needs to record them into a daxa::CommandList and submit them to the GPU.

```cpp
daxa::CommandList command_list = device.create_command_list({.debug_name = "my command list"});
```

## Coloring the Window Pink

The first thing we will do on the GPU using Daxa is simply set all pixels of the window to a pink color.

Now here is the code, which will be explained in detail below.

```cpp
daxa::ImageId swapchain_image = swapchain.acquire_next_image();
daxa::ImageMipArraySlice swapchain_image_full_slice = device.info_image_view(swapchain_image.default_view()).slice;

daxa::CommandList command_list = device.create_command_list({.debug_name = "my command list"});

command_list.pipeline_barrier_image_transition({
    .waiting_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
    .before_layout = daxa::ImageLayout::UNDEFINED,
    .after_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .image_id = swapchain_image,
    .image_slice = swapchain_image_full_slice,
});

command_list.clear_image({
    .dst_image_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .clear_value = std::array<daxa::f32, 4>{1.0f, 0.0f, 1.0f, 1.0f},
    .dst_image = swapchain_image = swapchain_image,
    .dst_slice = swapchain_image_full_slice,
});

command_list.pipeline_barrier_image_transition({
    .awaited_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
    .before_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .after_layout = daxa::ImageLayout::PRESENT_SRC,
    .image_id = swapchain_image,
    .image_slice = swapchain_image_full_slice,
});

daxa::BinarySemaphore present_semaphore = device.create_binary_semaphore({.debug_name = "presentation semaphore"});

command_list.complete();

device.submit_commands({
    .command_lists = {command_list},
    .signal_binary_semaphores = {present_semaphore},
});
device.present_frame({
    .wait_binary_semaphores = {present_semaphore},
    .swapchain = swapchain,
});
```

And now to explain the above code step by step.

```cpp
daxa::ImageId swapchain_image = swapchain.acquire_next_image();
```

The first thing that is done is retrieving the current swapchain image. This is the image we are going to clear.

```cpp
daxa::ImageMipArraySlice swapchain_image_full_slice = device.info_image_view(swapchain_image.default_view()).slice;
```

Directly after, we define an image slice. As images can be made up of multiple layers, memory planes, and mip levels, Daxa takes slices in many calls to specify a slice of an image that should be operated upon.

In Daxa, an image view of any image's full range can be retrieved with the `daxa::ImageId::default_view()` member function. From an image view, we can query the slice it represents. In the case of the default view, its slice is the whole image, which is what we want.

We then use the command list to submit commands where we transition the swapchain image's layout to one that we can use when drawing, draw to it and finally transition the swapchain image to a presentable layout. After completing the command list, we submit those commands by passing the command list to a device member function `daxa::Device::submit_commands()` which sends the commands to the GPU to be processed.

Before this submission, you'll have noticed we created a `daxa::BinarySemaphore`. This semaphore is a smart object whose lifetime is handled when it goes out of scope, so it doesn't need to be explicitly destroyed here.

Finally, we call `daxa::Device::present_frame()` which (given the present semaphore) tells the GPU to only present that image once the previous command list has finished execution. This results in a pink window!

## Full code example

Here is a full version of this little project (using GLFW). It should be noted that we highly suggest using vcpkg and CMake to acquire Daxa as a dependency since that will result in it being built and linked correctly!

```cpp
#include <daxa/daxa.hpp>

#include <GLFW/glfw3.h>
#if defined(_WIN32)
#define GLFW_EXPOSE_NATIVE_WIN32
#elif defined(__linux__)
#define GLFW_EXPOSE_NATIVE_X11
#endif
#include <GLFW/glfw3native.h>

daxa::NativeWindowHandle get_native_handle(GLFWwindow * glfw_window_ptr)
{
#if defined(_WIN32)
    return glfwGetWin32Window(glfw_window_ptr);
#elif defined(__linux__)
    return glfwGetX11Window(glfw_window_ptr);
#endif
}

int main()
{
    daxa::u32 window_width = 800, window_height = 600;
    glfwInit();
    glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);
    auto glfw_window_ptr = glfwCreateWindow(
        static_cast<daxa::i32>(window_width),
        static_cast<daxa::i32>(window_height),
        "Daxa sample window name", nullptr, nullptr);
    auto native_window_handle = glfwGetWin32Window(glfw_window_ptr);

    // ----

    daxa::Context context = daxa::create_context({.enable_validation = true});

    daxa::Device device = context.create_device({
        .selector = [](daxa::DeviceProperties const & device_props) -> daxa::i32
        {
            daxa::i32 score = 0;
            switch (device_props.device_type)
            {
            case daxa::DeviceType::DISCRETE_GPU: score += 10000; break;
            case daxa::DeviceType::VIRTUAL_GPU: score += 1000; break;
            case daxa::DeviceType::INTEGRATED_GPU: score += 100; break;
            default: break;
            }
            score += static_cast<daxa::i32>(device_props.limits.max_memory_allocation_count / 1000);
            score += static_cast<daxa::i32>(device_props.limits.max_descriptor_set_storage_buffers / 1000);
            score += static_cast<daxa::i32>(device_props.limits.max_image_array_layers / 1000);
            return score;
        },
        .debug_name = "my device",
    });

    daxa::Swapchain swapchain = device.create_swapchain({
        .native_window = native_window_handle,
        .width = window_width,
        .height = window_height,
        .surface_format_selector = [](daxa::Format format)
        {
            switch (format)
            {
            case daxa::Format::R8G8B8A8_UINT: return 100;
            default: return daxa::default_format_score(format);
            }
        },
        .present_mode = daxa::PresentMode::DOUBLE_BUFFER_WAIT_FOR_VBLANK,
        .image_usage = daxa::ImageUsageFlagBits::TRANSFER_DST,
        .debug_name = "my swapchain",
    });

    while (true)
    {
        glfwPollEvents();
        if (glfwWindowShouldClose(glfw_window_ptr))
            break;

        daxa::ImageId swapchain_image = swapchain.acquire_next_image();
        daxa::ImageMipArraySlice swapchain_image_full_slice = device.info_image_view(swapchain_image.default_view()).slice;

        daxa::CommandList command_list = device.create_command_list({.debug_name = "my command list"});

        command_list.pipeline_barrier_image_transition({
            .waiting_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
            .before_layout = daxa::ImageLayout::UNDEFINED,
            .after_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
            .image_id = swapchain_image,
            .image_slice = swapchain_image_full_slice,
        });

        command_list.clear_image({
            .dst_image_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
            .clear_value = std::array<daxa::f32, 4>{1.0f, 0.0f, 1.0f, 1.0f},
            .dst_image = swapchain_image = swapchain_image,
            .dst_slice = swapchain_image_full_slice,
        });

        command_list.pipeline_barrier_image_transition({
            .awaited_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
            .before_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
            .after_layout = daxa::ImageLayout::PRESENT_SRC,
            .image_id = swapchain_image,
            .image_slice = swapchain_image_full_slice,
        });

        daxa::BinarySemaphore present_semaphore = device.create_binary_semaphore({.debug_name = "presentation semaphore"});

        command_list.complete();

        device.submit_commands({
            .command_lists = {command_list},
            .signal_binary_semaphores = {present_semaphore},
        });
        device.present_frame({
            .wait_binary_semaphores = {present_semaphore},
            .swapchain = swapchain,
        });
    }
}
```

# Triangle

To use the raster pipeline of the gpu daxa provides the raster-pipeline. Creating a raster pipeline looks like this:
```cpp
daxa::RasterPipeline pipeline = device.create_raster_pipeline(daxa::RasterPipelineInfo{
  .vertex_shader_info = {...},
  .fragment_shader_info = {...},
  .color_attachments = {...},
  .depth_test = {...},
  .raster = {...},
  .push_constant_size = {...},
  .debug_name = {...},
}):
```
A raster pipeline is a wrapped graphics pipeline in vulkan. Notably the raster pipeline needs a vertex shader and a fragment shader info.
The shader infos are simply spirv bytecode and the name of the entry point. How the shader bytecode is generated is up to the user.

Daxa provides a util to handle pipelines, the PipelineManager. This manager handles file loading, compilation and even extra featues like live hot reloading for the user. We will use this PipelineManager util.

```cpp
auto pipeline_manager = daxa::PipelineManager({
  .device = device,
    .shader_compile_options = {
      .root_paths = {
        "./shaders",
        DAXA_SHADER_INCLUDE_DIR,
      },
      .language = daxa::ShaderLanguage::GLSL,
      .enable_debug_info = true,
    },
    .debug_name = "pipeline_manager",
});

std::shared_ptr<daxa::RasterPipeline> pipeline = pipeline_manager.add_raster_pipeline({
  .vertex_shader_info = {.source = daxa::ShaderFile{"draw.glsl"}, .compile_options = {.defines = {daxa::ShaderDefine{"DRAW_VERT"}}}},
  .fragment_shader_info = {.source = daxa::ShaderFile{"draw.glsl"}, .compile_options = {.defines = {daxa::ShaderDefine{"DRAW_FRAG"}}}},
  .color_attachments = {{.format = swapchain.get_format()}},
  .raster = {},
  .push_constant_size = sizeof(DrawPush),
  .debug_name = "raster_pipeline",
}).value();
```

The pipeline manager returns a daxa::Result, as the compilation of shaders can fail. This result contains a an error message in this case. 

```cpp
auto result = pipeline_manager.add_raster_pipeline({
  ...
});

if (result.is_error())
{
  std::cout << result << std::endl;
  exit(-1);
}

auto pipeline = result.value();
```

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