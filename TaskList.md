# What is TaskList?

As vulkan and daxa require manual synchronization, using daxa and vulkan can become quite complex and error prone.

A common way to abstract and improve synchronization with low level apis is the use of a rendergraph. Daxa provides a rendergraph called TaskList.

With TaskList you can create task resource handles and names for resources you have in your program. You can then list a series of tasks.
Each task contains a list of used resources and a callback to the operations the task should perform.

A core idea of task list and other rendergraphs is, that you record a high level description of a series of operations and execute these operations later. In task list, you record tasks, then complete and later execute it. The callbacks in each task are called during execution.

This "two phase" design allows rendergraphs to optimize the operations not unlike how a compiler would optimize a program before execution. It also allows rendergraphs to automatically determine quite optimal synchronization, based on the declared resource uses in each task.
In addition, task lists are reusable. You can, for example record your main render loop as a task list and let task list optimize the tasks only once and then reuse the optimized execution plan every frame. 
All in all, this allows for automatically optimized, low cpu cost synchronization generation.

# TaskRuntimeInterface

When adding a task, you need to specify all resource uses and a callback for the actual work that needs to be performed.

This callback takes one parameter, the TaskRuntimeInterface. This interface provides multiple features to interact with the task list at execution time.

The functions `add_runtime_xx`, `remove_runtime_xx` and `clear_runtime_xx` are practically the same as the functions for normal task list. Please be very sure that you never invalidate the tracked state of any image by switching runtime ids! If you do not know what this means it is better to simply avoid these functions.

```cpp
struct TaskRuntimeInterface
{
    auto get_device() const -> Device &;
    auto get_command_list() const -> CommandList;
    auto get_used_task_buffers() const -> UsedTaskBuffers const &;
    auto get_used_task_images() const -> UsedTaskImages const &;
    auto get_buffers(TaskBufferId const & task_resource_id) const -> std::span<BufferId>;
    auto get_images(TaskImageId const & task_resource_id) const -> std::span<ImageId>;
    auto get_image_views(TaskImageId const & task_resource_id) const -> std::span<ImageViewId>;

    void add_runtime_buffer(TaskBufferId tid, BufferId id);
    void add_runtime_image(TaskImageId tid, ImageId id);
    void remove_runtime_buffer(TaskBufferId tid, BufferId id);
    void remove_runtime_image(TaskImageId tid, ImageId id);
    void clear_runtime_buffers(TaskBufferId tid);
    void clear_runtime_images(TaskImageId tid);
    ...
};
```

The `get_command_list()` function will provide the user with command lists. This function can either be called once, or multiple times. You must NEVER complete these lists yourself but simply record into them and let task list handle the rest. TaskList will automatically reuse the last used command list, so only getting one command list per task will increase task list use greatly.

You can also get all uses for buffers and images in the callback. This can be usefull as a form of indirect reflection if the list of the used resources is not directly availalbe for whatever reason.

With the `get_buffers`, `get_images` and `get_image_views` functions you can get the runtime variants of the task list resources inside the callback. Here it is very important to remember that these can change between executions or even between tasks! It is NOT correct to copy capture ImageIds and BufferIds directly, you should always translate the TaskId to the real id with these functions!

The function `get_image_views` is intresting as you never provide any image views to Tasklist. TaskList will simply create and cache image views on the fly for the user! These image views have the slice provided in the use and also the view type. The view type is optional. If it is omitted, the images default view type is used.

# Shader Integration

## Motivation

TaskList allows the user to specify all used task resources in the used images and used buffer fields when adding a task to the list.
The runtime resource can be obtained from the task runtime interface and then handled to the shader via a push constant.
This design can lead to a lot of boilerplate code. An example:

```cpp
...

void record_task(TaskList & list, TaskBufferId tbuffer, TaskImageId timage)
{
  list.add_task({
    .used_buffers = {
      TaskBufferUse{ tbuffer, COMPUTE_SHADER_READ_ONLY },
    },
    .used_images = {
      TaskImageUse{ timage, COMPUTE_SHADER_READ_ONLY, {} },
    },
    .task = [=](TaskRuntimeInterface tri)
    {
      ImageViewId image_view = tri.get_image_views(timage)[0];
      BufferDeviceAddress = buffer_address = device.get_device_address(tri.get_buffers(tbuffer)[0]);
      auto cmd = tri.get_command_list();
      cmd.set_pipeline(compute_pipeline); // pipeline creation omitted
      cmd.push_constant(PushConstant{
        .image = image_view,
        .buffer = buffer_address,
      });
      cmd.dispatch(1,1,1);
    },
  });
}

...

daxa::TaskList list = ...;
TaskImageId timage = list.create_task_image({
  .name = "image_name",
});
list.add_runtime_image(timage, image); // image creation omitted
TaskBufferId tbuffer = list.create_task_buffer({
  .name = "buffer_name",
});
list.add_runtime_buffer(tbuffer, buffer); // buffer creation omitted
record_task(list, tbuffer, timage);

...
```

And here is the examples shared and shader files:

```glsl
// .inl file:
...
struct PushConstant
{
  daxa_Image2Df32 image;
  daxa_BufferPtr(daxa_u32) buffer;
};
```

```glsl
// .glsl file:

...
DAXA_USE_PUSHCONSTANT(PushConstant)
void main()
{
  daxa_Image2Df32 local_image = push.image;
  daxa_BufferPtr(daxa_u32) local_buffer_ptr = push.buffer;
}
```

Now i want to point out a few things that might be problematic. First of all the image and buffer need to be mentioned 6 times to access it in this way: 
* in the function parameter when the function is called
* in the function parameter when declaring the function
* in the list of used resources when adding the task
* when getting the runtime version in the task callback
* when giving the runtime version to the push constant
* inside the push constant as a field

This is quite cumbersome. A way to reduce this, is to simply make a big struct containing all task resource ids and passing it to these functions. Then the function does not need them as parameters anymore. But this is restricts the use cases for the functions as their task resource ids would then not be parameterized anymore.

## Solution

To reduce the redundancy, task list has shader integration. It allows the user to declare task resource uses by name INSIDE shared files like so:

```glsl
#include <daxa/utils/task_list.inl>
...

DAXA_INL_TASK_USES_BEGIN(ShaderIntegrationTaskListUses, DAXA_CBUFFER_SLOT0)
DAXA_INL_TASK_USE_IMAGE(image_name, daxa_Image2Df32, COMPUTE_SHADER_READ_WRITE, {})
DAXA_INL_TASK_USE_BUFFER(buffer_name, daxa_BufferPtr(daxa_u32), COMPUTE_SHADER_READ_ONLY)
DAXA_INL_TASK_USES_END()
```

The name given in `DAXA_INL_TASK_USE_IMAGE` and `DAXA_INL_TASK_USE_BUFFER` are simply the task resource names!
Task list will analyse this use, then create set and bind a constant buffer at the given binding slot (in this case DAXA_CBUFFER_SLOT0) containing your runtime resources each execution.

This is completely automatic, you do not need to use push constants to pass resource handles anymore!

The example code would look like this with the shader integration.

```cpp
...

// Note that the needed LOC for this function was reduced quite a bit.
void record_task(TaskList & list)
{
  list.add_task({
    // The global struct ShaderIntegrationTaskListUses is auto generated when including the inl file containing the uses.
    .shader_uses = daxa::ShaderIntegrationTaskListUses,
    .task = [=](TaskRuntimeInterface tri)
    {
      auto cmd = tri.get_command_list();
      cmd.set_pipeline(compute_pipeline); // pipeline creation omitted
      cmd.dispatch(1,1,1);
    },
  });
}

...

daxa::TaskList list = ...;
TaskImageId timage = list.create_task_image({
  .name = "image_name", // This name will be used by task list to find this resource and bind it to the tasks shader.
});
list.add_runtime_image(timage, image); // image creation omitted
TaskBufferId tbuffer = list.create_task_buffer({
  .name = "buffer_name", // This name will be used by task list to find this resource and bind it to the tasks shader.
});
list.add_runtime_buffer(tbuffer, buffer); // buffer creation omitted
record_task(list);

...
```

And here is the examples shared and shader files:

```glsl
// .inl file:
...

DAXA_INL_TASK_USES_BEGIN(ShaderIntegrationTaskListUses, DAXA_CBUFFER_SLOT0)
DAXA_INL_TASK_USE_IMAGE(image_name, daxa_Image2Df32, COMPUTE_SHADER_READ_WRITE, {})
DAXA_INL_TASK_USE_BUFFER(buffer_name, daxa_BufferPtr(daxa_u32), COMPUTE_SHADER_READ_ONLY)
DAXA_INL_TASK_USES_END()
```

```glsl
// .glsl file:

...
void main()
{
  daxa_Image2Df32 local_image = image_name;
  daxa_BufferPtr(daxa_u32) local_buffer_ptr = buffer_name;
}
```

## Aliases

Now we are hardcoding image slices and names! This reduces the possibilities of reuse of tasks a lot! But tasklist has a way to specify an alias for an image or buffer. This alias in the case of an image can even contain mip and array level offsets to the given slice.

This way you can still hardcode the slice and name in the shaders, but dynamically offset and alias the name in c++ to be able to reuse the tasks shader for multiple resources with differing base mips and array slices.

Example:

```cpp
void record_task(TaskList & list, TaskImageId any_image)
{
  list.add_task({
    .shader_uses = daxa::ShaderIntegrationTaskListUses,
    // Each alias contains a name string, the alias. 
    // This alias is the name inside the inl file use. 
    // In our case this is simple "image_name".
    // The aliased image is the image that is now represented by this new alias name.
    // The mip level offset is added to the slice base mip level inside the declared use. 
    // Same applies to the base array layer.
    .image_aliases = {
        daxa::TaskImageAliasInfo{
            .alias = "image_name", 
            .aliased_image = any_image,
            .base_mip_level_offset = 0,
            .base_array_layer_offset = 0,
        },
    },
    .task = [=](TaskRuntimeInterface tri)
    {
      auto cmd = tri.get_command_list();
      cmd.set_pipeline(compute_pipeline); // pipeline creation omitted
      cmd.dispatch(1,1,1);
    },
  });
}
```

## Details

The shader uses are put into a constant buffer, that has all fields globally accessable. This also means that each of these uses takes up one constant buffer slot.

TaskList will automatically allocate fill and bind the constant buffer for you in the background!
