Daxa adds headers for GLSL and HLSL which try to streamline GLSL and HLSL for Daxa.
There is also a shared header (daxa.inl) which allows code sharing between C++, HLSL, and GLSL by defining common typenames between all languages.
This code sharing makes data up and download much easier as one only needs to write one version of every struct.

SIDENOTE: All things named with an underscode prefix are shader library internal and should never be used outside by the user.

# Code Sharing Between GLSL, HLSL and C++

When sharing code between C++ and GLSL the GLSL names with the daxa_ prefix will all be pulled into C++'s and hlsl's global namespace.
This makes things a lot easier for the macro implementation and some type naming. 

Anywhere where code is shared, one must include `<daxa/daxa.inl>`. This header defines all macros correctly depending on the language it is included in.

If the daxa_ prefix is not desired, non prefixed versions of all things can be pulled in by defining the following before including daxa.glsl or daxa.inl:
* DAXA_SHADER_NO_NAMESPACE_PRIMITIVES (takes all primitive types into global naming scope (b32, f32mat2x2 ...)
* DAXA_SHADER_NO_NAMESPACE (takes all names into global naming scope)

## Buffer And Struct Declaration

For daxas accessor functions and other syntax niceties to work, one needs to declare buffers and structs with special macros.

One of the macros is called DAXA_DECL_BUFFER_STRUCT(BufferStructTypeName, BODY). An example:

```glsl
DAXA_DECL_BUFFER_STRUCT(
    Data,
    {
        daxa_u32vec2 cursor_pos;
        daxa_f32 delta_time;
    }
);
```

There is another very big upside to these macros, they allow the files in which they are declared to be included in shaders AND C++.
This allows for easy code sharing between C++ and the shading language.
The macro declares buffer blocks, buffer references and a struct in GLSL and just a struct in C++.

Daxa declares all buffer blocks with scalar layout. This means that there is never any padding nessecary between fields. for example a vec3 followed by a vec2 does not need to be padded. The structs in C++ and the shaders are exactly the same layout.

This however does not always work well as for example unbound arrays in a buffer is easily translatable to a struct. For cases where a pure buffer declaration is desired, Daxa provides the alternative macro DAXA_DECL_BUFFER:


```glsl
DAXA_DECL_BUFFER(
    VertexDaxa,
    {
        daxa_f32vec4 positions[];
    }
);
```

This macro can be used to declare buffers without declaring a struct (in shader or C++). 

In the following BufferStruct means a type that has been defined with either macro above.

## Push constants

As everything in Daxa is bindless, the only way to directly send data to shaders is via a push constant, Daxa heavily relies on that as the main way to transport data to shaders. To use pushconstants in Daxa one simply defines the following macro: DAXA_PUSH_CONSTANT(BufferStructType). 
When this macro is defined, a field called `daxa_push_constant` will be accessable in that file which is just a struct of the type BufferStructType.


# daxa.glsl

## Layouts And Bindings

The user must never declare a resource or a resource table like it would otherwise be usual with GLSL. Daxa declares all necessary GLSL constructs in daxa.glsl and conventient functions and macros to easily access any shader resource via id (or buffer device address/ buffer reference).
The user can however still declare their own table aliases for the descriptor set.
Daxa defines the following macros that can be used to more easily declare bindings.
It is highly recommended to use these macros if one decides to do their own bindings, as that allows the implementation of Daxa (for example the set of binding index) to change in the future without breaking ones code.

* `#define DAXA_STORAGE_BUFFER_BINDING 0`
* `#define DAXA_STORAGE_IMAGE_BINDING 1`
* `#define DAXA_SAMPLED_IMAGE_BINDING 2`
* `#define DAXA_SAMPLER_BINDING 3`

* `#define DAXA_BUFFER_LAYOUT layout(scalar, binding = DAXA_STORAGE_BUFFER_BINDING, set = 0)`
* `#define DAXA_BUFFER_REFERENCE_LAYOUT layout(scalar, buffer_reference, buffer_reference_align = 4)`
* `#define DAXA_STORAGE_IMAGE_LAYOUT layout(binding = DAXA_STORAGE_IMAGE_BINDING, set = 0)`
* `#define DAXA_SAMPLED_IMAGE_LAYOUT layout(binding = DAXA_SAMPLED_IMAGE_BINDING, set = 0)`
* `#define DAXA_SAMPLER_LAYOUT layout(binding = DAXA_SAMPLER_BINDING, set = 0)`

As the resource id's are NOT direct indices into the tables, Daxa provides a macro to convert an id to a table index: `daxa_u32 daxa_id_to_index(index)`.

## Buffers
As all resources are bindless in Daxa, one has to pass in an identifier to the shader to access the buffer. As described earlier the user does not need to declare any resource bindings.

Now when a struct is defined with either DECL markos there are multiple ways to provide a buffer to a shader and to access it.

The first and simplest way is to provide the BufferId to the shader. It is the exact same id as the one returned by the create functions in C++.
The other way to procide a buffer is via its buffer device address. For buffer device address Daxa provides some syntax extra which is called daxa_BufferRef(BufferStructType) (or the read only variant daxa_ROBufferRef(BufferStructType)). One can put in any buffer struct decalred with the macro in daxa_BufferRef. 

```glsl
struct PushConstantData
{
    // Directly passing the id, its the same on cpu, can direcltly be assigned.
    daxa_BufferId data_buffer_id; 
    // Buffer address, can be used to cast to a reference, pointer arithmetic also possible. 
    // Get it on cpu side with Device::ge_buffer_device_address(BufferId).
    daxa_u64 data_buffer_address;
    // A typed buffer on the GLSL side can be used to directly read the buffer, 
    // has pointer copy semantics in shader.
    // On the cpu side this is a Daxa::types::BufferDeviceAddress, 
    // which can be retrieved with Device::ge_buffer_device_address(BufferId).
    daxa_BufferRef(Data) data_buffer_ref;
};
```

Now to access the buffer in GLSL via the buffer ref is very simple. Syntactically it acts like a struct but has all the advantages of a pointer (for example passing it into another buffer or passing it as a function agrument without killing shader compilers). Accessing the buffer data via the id is a bit more cumbersome. There is a direct access function "daxa_access_Buffer(BufferStructType, id)". This is very cumbersome so Daxa provides cast operators between id, address(uint64_t) and daxa_BufferRef).

```glsl
DAXA_USE_PUSH_CONSTANT(PushConstantData)

layout(local_size_x = 8, local_size_y = 8, local_size_z = 1) in;
void main()
{
    // To access a buffer with the id one must use daxa_get_Buffer(TYPE, id) or daxa_get_ROBuffer(TYPE, id).
    float delta_time0 = daxa_get_Buffer(Data, daxa_push_constant.data_buffer_id).delta_time;
    // There is also a read only access.
    float delta_time0 = daxa_get_ROBuffer(Data, daxa_push_constant.data_buffer_id).delta_time;
    // Access a buffer directly via ref.
    float delta_time2 = daxa_push_constant.data_buffer_ref.delta_time;
    // A device address must first be casted to a ref to be used to read or write to a buffer.

    // In Daxa GLSL one can cast any buffer representation to any other.
    daxa_u64 buffer_address0 = daxa_buffer_id_to_address(daxa_push_constant.data_buffer_id);
    daxa_u64 buffer_address1 = daxa_push_constant.data_buffer_address;
    daxa_u64 buffer_address2 = daxa_buffer_ref_to_address(daxa_push_constant.data_buffer_ref);

    // As buffer refs are pointers under the hood we can store them localy in registers. GLSL also provides nice syntax here.
    daxa_BufferRef(Data) local_buffer_ref0 = daxa_buffer_id_to_ref(Data, daxa_push_constant.data_buffer_id);
    daxa_BufferRef(Data) local_buffer_ref1 = daxa_buffer_address_to_ref(Data, daxa_push_constant.data_buffer_address);
    // Buffer refs also have a read only variant.
    daxa_ROBufferRef(Data) local_ro_buffer_ref0 = daxa_buffer_id_to_roref(Data, daxa_push_constant.data_buffer_id);
    daxa_ROBufferRef(Data) local_ro_buffer_ref1 = daxa_buffer_address_to_roref(Data, daxa_push_constant.data_buffer_address);

    daxa_BufferId local_buffer_id0 = daxa_push_constant.data_buffer_id;
    daxa_BufferId local_buffer_id1 = daxa_buffer_address_to_id(daxa_push_constant.data_buffer_address);
    daxa_BufferId local_buffer_id2 = daxa_buffer_ref_to_id(daxa_push_constant.data_buffer_ref);
}
```


As one can see the only types handle for buffers in Daxa is the BufferRef, so its highly recommended to either directly pass it as a ref to the shader or to cast it from an id.

## Images and samplers

Daxa only provides split images and samplers and no combined image samplers. 
To access an image or sampler one only has the option to use the Image and Sampler id. Those can be passed to the shader just like with buffer ids.

```glsl
struct PushConstantData,
{
    daxa_ImageId image_id;
    daxa_SamplerId sampler_id;
};
```

They are accesed similar to how buffers are accessed:

```glsl
DAXA_USE_PUSH_CONSTANT(PushConstantData)

layout(local_size_x = 8, local_size_y = 8, local_size_z = 1) in;
void main()
{
    vec4 value = textureLod(
        sampler2D(
            daxa_get_Texture(texture2D, daxa_push_constant.image_id),
            daxa_get_Sampler(daxa_push_constant.sampler_id)
        ),
        vec2(0.5,0.5),
        0
    );
}
```

## Notes

List of all direct id access functions:

* `daxa_get_Buffer(BUFFER_STRUCT_TYPE, buffer_id)` - Read-write buffer access.
* `daxa_get_ROBuffer(BUFFER_STRUCT_TYPE, buffer_id)` - Read-only buffer access.
* `daxa_get_Image(IMAGE_TYPE, image_view_id)` - Read-writestorage image access.
* `daxa_get_ROImage(IMAGE_TYPE, image_view_id)` - Read-only storage image access.
* `daxa_get_Texture(TEXTURE_TYPE, image_view_id)` - Read-only texture/ sampled image binding access.
* `daxa_get_Sampler(sampler_id)` - Read-only sampler access.