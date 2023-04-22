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
* Record tasks into list
* Complete task list
* Execute task list

Here the task list has two phases, the record and exectue phases. In the record phase it is mutable and can record commands. After completing it can no longer record new commands. Completing a list compiles and optimizes tasks and their sync. When completed a list can be executed. A list can be executed multiple times and reused.
