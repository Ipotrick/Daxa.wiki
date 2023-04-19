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

A task is simply a set of resource uses and a callback that is performing the task at execution time.

Every used resource withing the task callback that is not purely constant MUST be mentioned in the task arguments!

This is very important, as task lists use these arguments to determine execution and synchronization dependencies between tasks and their resources. Task list uses them to correctly order and optimize the tasks and their synchronization requirements.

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

Tasks might not execute in recording order! But they will always execute in an order that satisfies the resource use order. This means that task with a read following a task with a write to a resource will allways execute after each other. Only unrelated tasks might execute out of oder relative to each other.

## TaskLists

A task list is a set of tasks recorded in linear order.

Tasks within a list mayb e reordered if the resource uses have no dependencies on each other.

Task lists generate optimized ordering and synch for its tasks at completion time. This is practically prebaking the sync and execution order optimizations into a list. This is important, as task lists can be reused. This means the cost of optimizing the order and sync of the tasks can be removed from each frame and precomputed at startup. This is very important as it can allow for drastically less cpu overhead when compared to other apis or rendering libraries.

You do NOT need to explicitly state dependencies between task lists. You can simply use a resource in multiple task lists and execute them in any order. Task lists will cheap perform runtime sync to connect resource sync and state between task lists.

This is very convenient to have conditional parts of you frame in different task lists without recording multiple task lists for every permutation.

But this also means that smaller task lists will not be able to generate as optimal ordering or sync as each list can only optimize tasks within its scope! So the general advice is to make very big task lists and only seperate them into multiple lists if it is really nessecary.
