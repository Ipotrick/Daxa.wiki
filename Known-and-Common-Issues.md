
With shaders:

* Make sure you define DAXA_ENABLE_BUFFER_PTR on all structs you use in buffer pointers.
* make sure to always dereference the ptrs to access the fields of the pointed too value.

When using buffer pointers, if you pass the wrong type to a function, it will perform an implicit cast
```glsl
void a(daxa_BufferPointer(u32) my_buffer)
{
    // ...
}

void b(daxa_RWBufferPointer(u32) my_buffer)
{
    a(my_buffer);
}
```
This can cause a crash in the NVIDIA driver for unknown reasons. Most of the time, explicitly casting will do the trick
```glsl
void b(daxa_RWBufferPointer(u32) my_buffer)
{
    a(daxa_BufferPointer(u32)(my_buffer));
}
```