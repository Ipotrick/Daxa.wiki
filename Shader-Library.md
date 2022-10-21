Daxa adds headers for glsl and hlsl wich try to streamline glsl and hlsl for daxa.
There is also a shared header (daxa.inl) wich allows code sharing between c++, hlsl and glsl.
This code sharing makes data up and download much easier as one only needs to write one version of every struct.

# daxa.glsl
In the glsl header all things have a prefix (daxa_) wich acts as a namespace in glsl and c++. 
This is nessecary to make code sharing possible, as glsl lacks namespaces. In shaders however there are multiple defines that can be set before including daxa.glsl that take some names into global scope (it redefines these names without the daxa_ prefix). 
There are the following defines:

DAXA_SHADER_NO_NAMESPACE_PRIMITIVES (takes all primitive types into global naming scope (b32, f32mat2x2 ...)

DAXA_SHADER_NO_NAMESPACE (takes all names into global naming scope)