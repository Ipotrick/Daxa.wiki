This page will explain how to create a basic app in daxa that can load a model and display it with a camera controller.

The daxa repo provides several samples that show daxa use and also serve as tests. This wiki page is meant as a tutorial to those who are already familiar with apis like vulkan or dx12 and want to see how to write an app with daxa. This tutorial will go into specific detail on daxa's special features and design decisions.

# 1. Setup

In the fist part of this tutorial you will see how to setup daxa. 

This part will introduce the most basic parts of the api up to the point of having a loop and clearing the window to a certain color.  
## Creating a daxa::Context

To do any Daxa API calls, one needs to create a `daxa::Context`.

```cpp
#include <daxa/daxa.hpp>

int main()
{
    daxa::Context context = daxa::create_context({});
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

If all swapchain images are used in queued submissions to the GPU, the present call will block. `daxa::Swapchain::acquire_next_image()` will always immediately return The Swapchain will also controll frames in flight. It controls the aquire, present and frames in flight semapghores. Each of those can be querried with a function from the swapchain.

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

command_list.complete();

auto const & acquire_semaphore = swapchain.get_acquire_semaphore();
auto const & present_semaphore = swapchain.get_present_semaphore();
auto const & gpu_timeline = swapchain.get_gpu_timeline_semaphore();
auto const cpu_timeline = swapchain.get_cpu_timeline_value();

device.submit_commands({
    .command_lists = {command_list},
    .wait_binary_semaphores = {acquire_semaphore},
    .signal_binary_semaphores = {present_semaphore},
    .signal_timeline_semaphores = {{gpu_timeline, cpu_timeline}},
});
device.present_frame({
    .wait_binary_semaphores = {present_semaphore},
    .swapchain = swapchain,
});
```

This is an example of a renderloop. 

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

For submission and presentation we get a few semaphores from the swapchain. The swapchain manages frames in flight and presentation resources. If you are familiar with vulkan this will look very familiar.

Finally, we call `daxa::Device::present_frame()` which (given the present semaphore) tells the GPU to only present that image once the previous command list has finished execution. This results in a pink window!

To see a full implementation go ahead to the daxa samples and look into the 4_hello_daxa folder. For every chapter in this tutorial there is a fully working encapsulated program with all the nessecary code. This code is also fully commented out, so it can be used as an alternative to this tutorial entirely if prefered.

# 2. Triangle
In the next step we will render a triangle and add a camera controller.

We will also introduce a few utils: the PipelineManager and the TaskList.

## Pipelines

Daxa currently provides wto types of pipelines, compute pipelines and raster pipelines. To render triangles with the graphics pipeline we need the raster pipeline.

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
The User must provide at least a vertex shader and a fragment shader info.
The shader infos are simply spirv bytecode and the name of the entry point. 
How the shader bytecode is generated is up to the user.

Daxa provides a util to handle pipelines, the PipelineManager. 
This manager handles file loading, compilation and even extra featues like live hot reloading for the user. 
We will use this PipelineManager util.

```cpp
auto pipeline_manager = daxa::PipelineManager({
  TODO
});

TODO(grundlett): explain DAXA_SHADER_INCLUDE_DIR in a sentence.

std::shared_ptr<daxa::RasterPipeline> pipeline = pipeline_manager.add_raster_pipeline({
  TODO
}).value();
```

The pipeline manager returns a daxa::Result, as the compilation of shaders can fail. This result contains a an error message in this case. 

```cpp
auto result = pipeline_manager.add_raster_pipeline({
  ...
});

if (result.is_err())
{
  std::cout << result << std::endl;
  exit(-1);
}

auto pipeline = result.value();
```

## Shaders

Now all we need to be able to create a raster pipeline that can draw triangles we need the fragment and vertex shader. Daxa currently supports glsl and hlsl BUT the hlsl support is very limited. We encourage the use of glsl for now.

```glsl
// draw.glsl:

// Includes the daxa api to the shader
#include <daxa/daxa.inl>

struct MyVertex
{
  daxa_f32vec4 position, color;
};

// Allows the shader to use pointers to MyVertex
DAXA_ENABLE_BUFFER_PTR(MyVertex)

struct MyPushConstant
{
    // Daxa uses Buffer pointers to access buffers.
    // This pointer points to a region of a buffer containing Vertex structs.
    daxa_BufferPtr(MyVertex) my_vertex_ptr;
};

layout(push_constants, scalar) uniform PushBlock
{
    MyPushConstant push;
};

#if defined(DRAW_VERT)

layout(location = 0) out daxa_f32vec4 v_col;
void main()
{
    Vertex vertex = deref(push.my_vertex_ptr[gl_VertexIndex]);
    gl_Position = daxa_f32vec4(vertex.position.xy, 0, 1);
    v_col = vertex.color;
}

#elif defined(DRAW_FRAG)

layout(location = 0) in daxa_f32vec4 v_col;
layout(location = 0) out daxa_f32vec4 color;
void main()
{
    color = daxa_f32vec4(v_col.rgb, 1);
}

#endif

```

Daxa has a few quirks here. Firstly we use a push constant to transport a pointer to the vertex buffer instead of binding a vertex buffer as usual.

Daxa only has one way to transport information directly to shaders and that is via push constants. All things that usually live in bindings like buffer, images, samplers vertex buffers and alike can only be passed via a push constant.

This is only possible due to daxas bindless backend which allows the user to give any shader access to any shader resouce simply via an id or pointer from memory directly. This unifies and simplifies the shader api a lot.

There is also another aspect to this which is performance on modern gpus. On modern gpus there is practically no performance overhead from using all resources in a bindless way, so daxa simply forces the user to use bindless. Bindless actually INCREASES performance on the cpu substantially as the number of api calls and descriptor updates will be drastically reduced. Custom vertex buffer formats that are not api supported are also possible by simply reading a buffer in vertex shaders. This can also be a source of good performance gains.

Specifically vertex buffers are an old fossil carried over from old apis that give the user no benefit but unnessecary boilerplate. Daxa simply removes that part of the vulkan api as it is outdated.

To learn more about bindless in daxa you can check out the shader integration wiki page.

Daxa also allows for code sharing between cpu and gpu code. This is very convenient to declare structs that are used on gpu and cpu once. 

We will use a shared file to declare the vertex and push constant.

```glsl
// shared.inl:
#pragma once
#include <daxa/daxa.inl>
struct MyVertex {
    daxa_f32vec3 position;
    daxa_f32vec3 color;
};
// Allows the shader to use pointers to MyVertex
DAXA_ENABLE_BUFFER_PTR(MyVertex)
struct MyPushConstant {
    daxa_BufferPtr(MyVertex) my_vertex_ptr;
};
```

This file can now be included in c++ AND glsl code. Daxa uses preprocessor makros to translate these files to the respective language.

To learn more about this i again refer to the shader integration wiki page.

## Renderpass

To use a raster pipeline we need a renderpass. Raster pipelines can be bound and draw commands issued within a renderpass.

Setting up a renderpass in daxa is very simple, there is a command to begin a renderpass and one command to end it.

We already had code for clearing the screen. We do not need this code anymore, as we can clear the screen in a renderpass.

The raster pipeline can be used within a renderpass. Make sure to include the shared file, to gain access to the push constant struct.

```cpp
cmd_list.begin_renderpass({
    .color_attachments = {
      daxa::RenderAttachmentInfo{
        .image_view = swapchain_image.default_view(), 
        .load_op = daxa::AttachmentLoadOp::CLEAR, 
        .clear_value = std::array<f32, 4>{0.1f, 0.0f, 0.5f, 1.0f},
      },
    },
    .render_area = {.x = 0, .y = 0, .width = size_x, .height = size_y},
});
cmd_list.set_pipeline(*raster_pipeline);
cmd_list.push_constant(MyPushConstant {
  .vertex_buffer_ptr = device.get_device_address(vertex_buffer),
});
cmd_list.draw({.vertex_count = 3});
cnd_list.end_renderpass();
```

Here ther is another divergence from normal vulkan. Daxa does not have framebuffers, renderpasses or anything similar. The user simply mentiones every ressource used for a pass once before drawing. This drastically simplifies the api over standart vulkan without sacraficing any performance on desktop.

## Buffer upload

We also need to upload the vertex buffer to the gpu. We could just hardcode the vertex positions and colors in the shader but for demonstraction we will upload the vertex buffer.

The command list has functionality to make this easy. 

## TaskList

## Triangle

## Camera

TODO(just paste camera controller code and one sentence explanation)

TODO(add a global constant buffer and add the camera to it)

TODO(show code to upload globals per frame)

# 3. Rendering a model
