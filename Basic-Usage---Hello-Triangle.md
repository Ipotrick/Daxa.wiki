This is a brief walkthrough of daxas basic features and api usage. It is meant as a brief introducation and does not show all of daxa"s features.

This tutorial expects the user to know general gpu api features, for example what a texture is or how the geometry pipeline works.

# Context:

To do any daxa api calls, one needs to create a daxa::Context.

```cpp
daxa::Context context = daxa::create_context({ .debug_name = "my context" });
```

A curious thing you will see in most function calls take a struct as a parameter. 
This is done to emulate named parameters and also to enable out of order default argument values using c++20"s designated initializers.

Daxa is a relatively expicit api, but having a lot of defaults via struct default member values makes it much nicer to use in many cases.

Nearly all daxa objects can be assigned a debug name in creation. Like the name suggests this name is used in error messages and also displayed in tools like RenderDoc.

# Device:

To use a gpu in your system, one needs to create a daxa::Device. This object represents the gpu and is used to issue commands to it.
As one can have multiple gpus in a system, there can me multiple daxa::Device's. 
To choose a device from the devices available, one can optionally provide daxa with a callback rating a devices suitability.

```cpp
daxa::Device device = context.create_device({
  .selector = [](daxa::DeviceProperties const & device_props) -> daxa::i32 {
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
Notable thing here is that daxa defines integer types to its own naming convention. What these types represent is very straightforward, the first letter is the datatype and the number is the bitwitdth, so i32 is an integer with 32 bits, f64 would be a floating point value with 64 bitwitdh.

# Swapchain

To be able to render to a window, daxa requirs the user to create a swapchain for a system window.

Daxa itself is only a gpu api, it can not create windows on its own. Creatinga window is handled by a windowing api like glfw or sdl.

To create a Swapchain, daxa needs a native window handle and a size. Optionally the user can provide a debug name, surface format type selector, additional image uses (image uses will be explained later) and present mode (this controlls vsync):

```cpp
daxa::Swapchain swapchain = device.create_swapchain({
        .native_window = native_window_handle, // this handle is given by the windowing api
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
        .debug_name = APPNAME_PREFIX("swapchain"),
    });
```

Now with the swapchain, the user canrequest a swapchain image to render to:

```cpp
  daxa::ImageId swapchain_image = swapchain.acquire_next_image();
```

If all swapchain images are used in queued submissions to the gpu, the present call will block. daxa::Swapchain::acquire_next_image will allways immediately return (TODO(pahrens): ensure this is actually true).

# CommandList:

To execute commands on the gpu, one neess to record them into a daxa::CommandList and submit them to the gpu.

```cpp
  daxa::CommandList command_list = device.create_command_list({ .debug_name = "my command list" });
```

# Making the window purple:

The first thing we will do on the gpu using daxa is to simple set all pixels of the window to a pink color. 

Now here is the code, wich will be explained in detail below.

```cpp
daxa::ImageId swapchain_image = swapchain.acquire_next_image();

daxa::CommandList command_list = device.create_command_list({ .debug_name = "my command list" });

daxa::ImageMipArraySlice swapchain_image_full_slice = {
    .base_mip_level = 0,
    .level_count = 1,
    .base_array_layer = 0,
    .layer_count = 1,
};

command_list.pipeline_barrier_image_transition({
    .waiting_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
    .before_layout = daxa::ImageLayout::UNDEFINED,
    .after_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .image_id = swapchain_image,
    .image_slice = swapchain_image_full_slice,
});

command_list.clear_image({
    .clear_value = std::array<f32, 4>{ 1.0f, 0.0f, 1.0f, 1.0f },
    .dst_image = swapchain_image = swapchain_image,
    .dst_image_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .dst_slice = swapchain_image_full_slice,
});

command_list.pipeline_barrier_image_transition({
    .awaited_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
    .before_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .after_layout = daxa::ImageLayout::PRESENT_SRC,
    .image_id = swapchain_image,
    .image_slice = swapchain_image_full_slice,
});

daxa::BinarySemaphore present_semaphore = device.create_binary_semaphore({ .debug_name = "presentation semaphore" });

command_list.complete();

device.submit_commands({
    .command_lists = { command_list },
    .signal_binary_semaphores = { present_semaphore }
});

device.present_frame({
    .wait_binary_semaphores = { present_semaphore },
    .swapchain = swapchain,
});
```

The first things done are creating a command list and getting the latest swapchain image.

Then the first command is a synchronization command. 
Daxa exposes explicit synchronization like one would expect from vulkan or dx12. Now dont get afraid about synchronization, daxa also provides a trask graph, that generates and optimizes synchronization automatically for the user.
Still its important to know how to use the explicit sync, as the task graph will not fit every usecase.

The swapchain image layout is changed from undefined (the initial layout) to TRANSFER_DST_OPTIMAL. 
Imagelayouts are hints to the driver, so it can optimize access to the images when used later. If one is willing to take a performance hit for simplicity, it is also possible to transfer the image layout once to GENERAL. ImageLayout GENERAL is valid for all cases except for the swapchain image when presenting.

The access provided is TRANSFER_WRITE, indicating, that this barrier must make all following transfer write operations wait on it.

Then the actual clear of the image is recorded. 

```cpp
command_list.clear_image({
    .clear_value = std::array<f32, 4>{ 1.0f, 0.0f, 1.0f, 1.0f },
    .dst_image = swapchain_image = swapchain_image,
    .dst_image_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .dst_slice = swapchain_image_full_slice,
});
```

After that there is another pipeline barrier.

```cpp
command_list.pipeline_barrier_image_transition({
    .awaited_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
    .before_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .after_layout = daxa::ImageLayout::PRESENT_SRC,
    .image_id = swapchain_image,
    .image_slice = swapchain_image_full_slice,
});
```

This time the barrier waits on a transfer write (the clear command) and transfers the imagelayout from TRANSFER_DST_OPTIMAL to PRESENT_SRC. 
Every image presented must be in PRESENT_SRC layout.

Now the command list is completed. After completion the command list can no longer record more commands. The completion operation is not a no op and can be relatively expensive. So when multithreading command list recording one should not wait to call this complete function but do it in parallel too.

Now the commands will be submitted. Intresting here is the binary semaphore. One can think of a binary semaphore as a boolean on the gpu. Signaling a binary semaphore sets it to one.

Other submissions and present operations can wait on this binary semaphore to turn one. when a binary semaphore is set to one AND waited upon, it will be automatically be reset to 0, so they can be reused, as long as there is one signal and one wait.

Now we make the present operation wait on the completion of the submission of commands we recorded.


