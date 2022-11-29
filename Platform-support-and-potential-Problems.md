# General Platform support:

* supports windows 10 and up
* supports most major linux versions (x11 and wayland)
* supports nvidia gpus from pascal up
* supports all amd gpus from rdna1 up

# List of bugs that can be encountered with daxa:
## NVIDIA DRIVER BUG: WINDOWS10 + BAR MEMORY + BDA + BDA CAPTURE DEBUG PLAYBACK + PASCAL AND LOWER ARCHITECTURES
when enabling -buffer device address, -buffer device address capture replay AND 
allocating ANY bar (base address register) memory (device local, host visible, host coherent) (for vma that is VMA_ALLOCATION_CREATE_HOST_ACCESS_SEQUENTIAL_WRITE_BIT),
will cause the driver to have random problems. 

Encountered issued are:
* All buffer modifications result in zeros in the buffer
* Vulkan objects loose their debug names
* Timeline semaphores, binary semaphores and fences randomly wont get signaled.

When on the mentioned platform, either avoid using any bar memory (buffers with mem flag HOST_ACCESS_SEQUENTIAL_WRITE_BIT), 
or debug your application on another device.

