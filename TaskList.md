# What is TaskList

As vulkan and daxa require manual synchronization in the form of pipeline barriers, using daxa and vulkan can become quite complex and error prone.

A common way to abstract and improve synchronization with low level apis is the use of a rendergraph. Daxa provides a such rendergraph called TaskList.

With TaskList you can create task resource handles and names for resources you have in your program. You can then list a series of tasks.

A task consists of a callback which can contain code that shall be executed at task list execution time. Importantly each task contains a list of used task resource handles.

The task list can use the resource use information of each task to build a dependency graph of resource access. It will then automatically determine correct synchronization and insert it when the list is executed.

TaskList also provides a few other functionalities. It for example even reorderes tasks (while respecting any write read dependecies to task resources) for optimal gpu execution overlap and minimal pipeline barrier count.