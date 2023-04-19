# What is TaskList?

As vulkan and daxa require manual synchronization, using daxa and vulkan can become quite complex and error prone.

A common way to abstract and improve synchronization with low level apis is the use of a rendergraph. Daxa provides a rendergraph called TaskList.

With TaskList you can create task resource handles and names for resources you have in your program. You can then list a series of tasks.
Each task contains a list of used resources and a callback to the operations the task should perform.

A core idea of task list and other rendergraphs is, that you record a high level description of a series of operations and execute these operations later. In task list, you record tasks, then complete and later execute it. The callbacks in each task are called during execution.

This "two phase" design allows rendergraphs to optimize the operations not unlike how a compiler would optimize a program before execution. It also allows rendergraphs to automatically determine quite optimal synchronization, based on the declared resource uses in each task.
In addition, task lists are reusable. You can, for example record your main render loop as a task list and let task list optimize the tasks only once and then reuse the optimized execution plan every frame. 
All in all, this allows for automatically optimized, low cpu cost synchronization generation.

# Quick Overview
Steps of working with a task list:
* Create task resources
* Create task list
* declare used task resources
* record tasks and list commands
* complete task list
* execute task list

## Task Resources

The first step is to create "task resources". These resources are resource representatives that are used in record time of task lists.

This is important as the real resources used in each frame may change between executions of a task list. So recording the real resource ids would make task lists unable to be reused. 
For example the swapchain image changes every frame. If we used the swapchain image id directly in recording, we would need a task list per swapchain image! Another example would be resizing resources like the depth and g buffer. This is a combinatoric explosion if you consider that there are many many more resources that change their id between frames.

So at record time we have these "fake" representative ids for resources used in each list.

Later in the task execution, your code can querry the runtime ids of your resources using the TaskInterface<> (shown below).

After creating a task list, you must declare all used task resources like TaskImage's and TaskBuffer's. This is important for task lists to perform validation and ensure efficient recording.

Task resources can be freely shared between lists.

## Tasks

A task consists of set of arguments (resource uses and constants), a callback that is executed later and a name.

Each task represents a unit of work that only has disjoint unique accesses to the used resources within it. With the resource use information, the task list will be able to reorder and optimize the tasks and insert optimal synchronisation automatically.

It is nessecary that each use of a resource is unique and not overlapping, as task list will not be able to insert sync inside of commands recorded within a callback!

The callbacks for each tasks are called when the task list is executed. When recording a task list tasks only get specified for the task list to optimize it on completion.

A task declaration might look like this:

```cpp
list.add_task({
  .args = {
    daxa::TaskBufferUse{{some_task_buffer, daxa::TaskBufferAccess::COMPUTE_SHADER_READ}},
  },
  .task = [=](TaskInterface<> const & ti){
    BufferId actual_buffer = ti.buffer(some_task_buffer);
    do_cool_thing(actual_buffer);
  },
  .name = "task name",
});
```

Task list will respect resource dependencies when reordering tasks. This means when you insert a task writing then a task reading from one image, task list will never reorder the second task infront of the second task. But task list will reorder tasks that are independent from each other resource wise. So two tasks using completely difference resources might get reordered relative to each other. This means you should not rely on the callbacks getting executed in a particular order!

## TaskInterface

Each task callback takes a task interface as single parameter. This interface is used to access any relevant information from the tasklist.

```c
auto get_device() const -> Device &;
auto get_command_list() const -> CommandList;
auto get_allocator() const -> TransferMemoryPool &;

auto buffer(TaskBufferId const & task_resource_id, usize index = 0) const -> BufferId;
auto device_address(TaskBufferId const & task_resource_id, usize index = 0) const -> daxa::BufferDeviceAddress;
auto image(TaskImageId const & task_resource_id, usize index = 0) const -> ImageId;
auto view(TaskImageId const & task_resource_id, usize index = 0) const -> ImageViewId;

auto buffer_use_at(usize use_index) const -> TaskBufferUse const &;
auto image_use_at(usize use_index) const -> TaskImageUse const &;
```

The interface gives access to the device, a function to retrieve a list of command lists and an allocator.
The allocator is an automatically managed staging allocator. Its pool size can be set in task list creation.

Importantly the task interface also provides functions to retrieve the actual buffer and image ids that the task resources represent.

But not only that, it also directly provides convenience functions that return image views for images. These are deducted by the TaskImageUse.

For some cases a single image can have multiple uses for disjoint subranges. An example of this is mip mapping where you would read from one mip level and write to another. This is legal in tasklist, but poses the problem that the resource id is not enough to identify the use anymore. For this reason the interface also lets you provide the use index directly to access task use. The use provides runtime functions to gain access to any resource like image buffer or view ids.

## Alternative struct based task description

Alternativly task arguments can be directly described with a struct like so:

```cpp
struct MipUses : public daxa::TaskUses<MipUses>
{
    daxa::TaskImageUse lower_mip = {{{}, IA::TRANSFER_READ}};
    daxa::TaskImageUse higher_mip = {{{}, IA::TRANSFER_WRITE}};
};
```

This struct can then be instantiated and used in the task:
```cpp
MipUses input = {};
input .lower_mip.id = task_render_image;
input .lower_mip.slice.base_mip_level = i;

list.add_task(daxa::TaskInfo<MipArgs>{
    .args = input,
    ...
});
```

This struct can be querried back within the callback (with the -> operator), allowing for convenient syntax:

```cpp
.task = [](daxa::TaskInterface<MipArgs> const & ti)
{
    auto cmd_list = ti.get_command_list();

    auto const lower_mip_view = ti->lower_mip.view();
    auto const higher_mip_view = ti->higher_mip.view();
},
```

This means you dont need the other accessing functions from the interface anymore but can simply call the use by its name in the struct.

On top of all that you can add constants to the task arguments by inheriting the declared uses struct. This is very useful, as it allows you to pass function pointers or non capturing lambdas as task callbacks by accessing the constants view the arguments instead:

```cpp
struct MipArgs : public MipUses
{
    u32 mip = {};
    std::array<i32, 3> mip_size = {};
    std::array<i32, 3> next_mip_size = {};
} input;

input.lower_mip.id = task_render_image;
input.lower_mip.slice.base_mip_level = i;

input.higher_mip.id = task_render_image;
input.higher_mip.slice.base_mip_level = i + 1;

input.mip = i;
input.mip_size = mip_size;
input.next_mip_size = next_mip_size;

new_task_list.add_task(daxa::TaskInfo<MipArgs>{
    .args = input,
    // Note that this lambda does NOT capture!
    // It is using the task args to transport the uses and the constants to the callback.
    .task = [](daxa::TaskInterface<MipArgs> const & ti)
    {
        auto cmd_list = ti.get_command_list();

        [[maybe_unused]] auto const lower_mip_view = ti->lower_mip.view();
        [[maybe_unused]] auto const higher_mip_view = ti->higher_mip.view();
        cmd_list.blit_image_to_image({
            .src_image = ti->lower_mip.image(),
            .dst_image = ti->higher_mip.image(),
            .src_slice = {
                .image_aspect = ti->lower_mip.slice.image_aspect,
                .mip_level = ti->mip,
                .base_array_layer = 0,
                .layer_count = 1,
            },
            .src_offsets = {{{0, 0, 0}, {ti->mip_size[0], ti->mip_size[1], ti->mip_size[2]}}},
            .dst_slice = {
                .image_aspect = ti->higher_mip.slice.image_aspect,
                .mip_level = ti->mip + 1,
                .base_array_layer = 0,
                .layer_count = 1,
            },
            .dst_offsets = {{{0, 0, 0}, {ti->next_mip_size[0], ti->next_mip_size[1], ti->next_mip_size[2]}}},
            .filter = daxa::Filter::LINEAR,
        });
    },
```

## Alternative shader inl file based definition

Task use lists can also bedeclaredin inl files. This has the additional benefit, that daxa can generate a constant buffer binding in the shader, that allows daxa to directly upload image views and buffer addresses to that constant buffer for the user.

an example (full code in shader_integration_inl_use() in 2_daxa_api/6_task_list/shaders/main.cpp):
```glsl
// inl file:
DAXA_INL_TASK_USES_BEGIN(ShaderIntegrationTaskListUses, DAXA_CBUFFER_SLOT1)
DAXA_INL_TASK_USE_IMAGE(image, daxa_RWImage2DArrayf32, COMPUTE_SHADER_READ_WRITE, {})
DAXA_INL_TASK_USE_BUFFER(settings, daxa_BufferPtr(Settings), COMPUTE_SHADER_READ)
DAXA_INL_TASK_USES_END()
```
```cpp
// cpp:
auto args = ShaderIntegrationTaskListUses{};
args.image.id = task_image;
args.settings.id = task_buffer;
task_list.add_task(daxa::TaskInfo<ShaderIntegrationTaskListUses>{
    .args = args,
    .task = [&](daxa::TaskInterface<ShaderIntegrationTaskListUses> const & tri)
    {
        auto cmd = tri.get_command_list();
        cmd.set_pipeline(*compute_pipeline);
        cmd.dispatch(1, 1, 1);
    },
    .name = "write image in compute",
});
```
Note that task list uploads and binds a constant buffer automatically for used resources! No need to put them into a push constant or similar.
The definition in the inl file declares a struct in c++, you can still inherit from that to transport constants into the c++ callback.
```glsl
// shader:
#define DAXA_ENABLE_IMAGE_OVERLOADS_BASIC 1
#include <daxa/daxa.inl>

#extension GL_EXT_debug_printf : enable

#include "shader_integration.inl"

layout(local_size_x = 16, local_size_y = 16) in;
void main()
{
    const ivec3 index = ivec3(gl_GlobalInvocationID);
    const float set_value = deref(settings).set_value;
    imageStore(image, index, vec4(set_value,0,0,0));
}
```
The shader can immediately use the resources as they are globvally declared in a constant buffer.