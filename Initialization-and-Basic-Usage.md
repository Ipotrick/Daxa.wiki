# Making your first Daxa app (WORK IN PROGRESS DOCUMENT)

This is a brief walkthrough of Daxa's basic features and API usage. It is meant as a brief introduction and does not show all of Daxa's features.

This tutorial expects the user to know general GPU API features, for example: what a texture is or how the geometry pipeline works.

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
        score += static_cast<daxa::i32>(device_props.limits.max_memory_allocation_count / 100000);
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
    .present_mode = daxa::PresentMode::DOUBLE_BUFFER_WAIT_FOR_VBLANK, // traditional vsync
    // we need this non default usage flag, as we are going to clear (a transfer operation) the image later
    .image_usage = daxa::ImageUsageFlagBits::TRANSFER_DST,
    .debug_name = "my swapchain",
});
daxa::Swapchain swapchain = device.create_swapchain({
    .native_window = native_window_handle, // this handle is given by the windowing API
    .native_window_platform = native_window_platform, // This would also be retrieved from the windowing API, or by hard-coding it depending on the OS.
    .surface_format_selector = [](daxa::Format format)
    {
        switch (format)
        {
        case daxa::Format::R8G8B8A8_UINT: return 100;
        default: return daxa::default_format_score(format);
        }
    },
    .present_mode = daxa::PresentMode::FIFO,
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
if (swapchain_image.is_empty())
{
    continue;
}

daxa::ImageMipArraySlice swapchain_image_full_slice = device.info_image_view(swapchain_image.default_view()).slice;

daxa::CommandList command_list = device.create_command_list({.debug_name = "my command list"});

command_list.pipeline_barrier_image_transition({
    .waiting_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
    .before_layout = daxa::ImageLayout::UNDEFINED,
    .after_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .image_slice = swapchain_image_full_slice,
    .image_id = swapchain_image,
});

command_list.clear_image({
    .dst_image_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .clear_value = std::array<daxa::f32, 4>{1.0f, 0.0f, 1.0f, 1.0f},
    .dst_image = swapchain_image,
    .dst_slice = swapchain_image_full_slice,
});

command_list.pipeline_barrier_image_transition({
    .awaited_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
    .before_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
    .after_layout = daxa::ImageLayout::PRESENT_SRC,
    .image_slice = swapchain_image_full_slice,
    .image_id = swapchain_image,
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
    return reinterpret_cast<daxa::NativeWindowHandle>(glfwGetX11Window(glfw_window_ptr));
#endif
}

daxa::NativeWindowPlatform get_native_platform(GLFWwindow *)
{
#if defined(_WIN32)
    return daxa::NativeWindowPlatform::WIN32_API;
#elif defined(__linux__)
    return daxa::NativeWindowPlatform::XLIB_API;
#endif
}

struct WindowInfo
{
    daxa::u32 width, height;
    bool swapchain_out_of_date = false;
};

int main()
{
    auto window_info = WindowInfo{.width = 800, .height = 600};
    glfwInit();
    glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);
    auto glfw_window_ptr = glfwCreateWindow(
        static_cast<daxa::i32>(window_info.width),
        static_cast<daxa::i32>(window_info.height),
        "Daxa sample window name", nullptr, nullptr);
    glfwSetWindowUserPointer(glfw_window_ptr, &window_info);
    glfwSetWindowSizeCallback(
        glfw_window_ptr,
        [](GLFWwindow * glfw_window_ptr, int width, int height)
        {
            auto & window_info = *reinterpret_cast<WindowInfo *>(glfwGetWindowUserPointer(glfw_window_ptr));
            window_info.swapchain_out_of_date = true;
            window_info.width = static_cast<daxa::u32>(width);
            window_info.height = static_cast<daxa::u32>(height);
        });
    auto native_window_handle = get_native_handle(glfw_window_ptr);

    daxa::Context context = daxa::create_context({.enable_validation = false});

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
            score += static_cast<daxa::i32>(device_props.limits.max_memory_allocation_count / 100000);
            return score;
        },
        .debug_name = "my device",
    });

    daxa::Swapchain swapchain = device.create_swapchain({
        .native_window = native_window_handle,
        .native_window_platform = get_native_platform(glfw_window_ptr),
        .surface_format_selector = [](daxa::Format format)
        {
            switch (format)
            {
            case daxa::Format::R8G8B8A8_UINT: return 100;
            default: return daxa::default_format_score(format);
            }
        },
        .present_mode = daxa::PresentMode::FIFO,
        .image_usage = daxa::ImageUsageFlagBits::TRANSFER_DST,
        .debug_name = "my swapchain",
    });

    while (true)
    {
        glfwPollEvents();
        if (glfwWindowShouldClose(glfw_window_ptr))
        {
            break;
        }

        if (window_info.swapchain_out_of_date)
        {
            swapchain.resize();
            window_info.swapchain_out_of_date = false;
        }

        daxa::ImageId swapchain_image = swapchain.acquire_next_image();
        if (swapchain_image.is_empty())
        {
            continue;
        }

        daxa::ImageMipArraySlice swapchain_image_full_slice = device.info_image_view(swapchain_image.default_view()).slice;

        daxa::CommandList command_list = device.create_command_list({.debug_name = "my command list"});

        command_list.pipeline_barrier_image_transition({
            .waiting_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
            .before_layout = daxa::ImageLayout::UNDEFINED,
            .after_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
            .image_slice = swapchain_image_full_slice,
            .image_id = swapchain_image,
        });

        command_list.clear_image({
            .dst_image_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
            .clear_value = std::array<daxa::f32, 4>{1.0f, 0.0f, 1.0f, 1.0f},
            .dst_image = swapchain_image,
            .dst_slice = swapchain_image_full_slice,
        });

        command_list.pipeline_barrier_image_transition({
            .awaited_pipeline_access = daxa::AccessConsts::TRANSFER_WRITE,
            .before_layout = daxa::ImageLayout::TRANSFER_DST_OPTIMAL,
            .after_layout = daxa::ImageLayout::PRESENT_SRC,
            .image_slice = swapchain_image_full_slice,
            .image_id = swapchain_image,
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
    }

    device.wait_idle();
    device.collect_garbage();
}
```
