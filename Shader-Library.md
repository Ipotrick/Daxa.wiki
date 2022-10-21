Daxa adds headers for glsl and hlsl wich try to streamline glsl and hlsl for daxa.
There is also a shared header (daxa.inl) wich allows code sharing between c++, hlsl and glsl.
This code sharing makes data up and download much easier as one only needs to write one version of every struct.

# daxa.glsl
In the glsl header all things have a prefix (daxa_) wich acts as a namespace as glsl has no support for namespaces.

When sharing code between c++ and glsl one needs to put shared types in the makro DAXA_NAMESPACE(x), wich will put daxa:: or daxa_ in front of the typename.

If the namespaces are not desired, the prefix can be disabled by putting the following defines before including daxa.glsl:

DAXA_SHADER_NO_NAMESPACE_PRIMITIVES (takes all primitive types into global naming scope (b32, f32mat2x2 ...)

DAXA_SHADER_NO_NAMESPACE (takes all names into global naming scope)