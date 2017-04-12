# Buffer - GPU buffer object abstraction

`Buffer` is the class that abstract the OpenGL buffer object. It allocate a storage where OpenGL can read from or write to. Buffer objects are often part of a vertex array, used for drawing vertices, but extended OpenGL can uses special targets for various uses.

## Basic buffer

The `Buffer` class is the base abstract class for managing OpenGL buffers.

### Storage

The `Buffer` class defines two distinct storage: the CPU client buffer and the GPU buffer. The former can be thought as a temporary storage used for uploading the data onto the GPU buffer, while the latter is the storage actually used by OpenGL when commanded. This sort of double-buffer allow class users to operate on the client buffer asynchronously with respect to OpenGL, since it uses the GPU buffer for drawing.

For static buffers, the CPU buffer is disposed once the GPU buffer has been uploaded: this improves the memory footprint since only the GPU buffer is actually required for operating on the data.

The 'Buffer' class uses the extension _GL_ARB_vertex_buffer_object_ to make buffer "resident" on GPU device for faster performance.

### Immutable Storage

The `Buffer` class storage can be defined as immutable. In the case the property `Immutable` is true at creation time, the buffer storage can be defined only once, optionally initialized. Once created, the GPU buffer cannot be re-defined anymore. By default, the property `Immutable` is initialized to true; indeed if your `Buffer` should be dynamic, you must set the property `Immutable` to false explicitly.

The `Buffer` class uses the extension _GL_ARB_buffer_storage_ to instruct the driver about the buffer immutability, letting possible to improve performance due the fixed buffer size. In the case of lack of support for _GL_ARB_buffer_storage_, the 'Buffer' API will be coherent with the `Immutable` property.

### Mapping buffers

Once `Buffer` has allocated the buffers, they can be mapped in memory for accessing to it directly using a pointer. Potentially the OpenGL driver can improve performances when streaming vertex arrays using this technique. The `Buffer` interface allows mapping the CPU buffer or the GPU buffer as well.

## Array buffers

The `ArrayBuffer` is a `Buffer` implementation specialized for streaming vertex data to be drawn using a program. Usually an `ArrayBuffer` is linked to a program attribute, and given the vertex layout the elements passed to program threads contains buffer data.

## Elementary array buffer

## Interleaved array buffer

## Element buffers

The `ElementBuffer `is a `Buffer` implementation specialized for indexing vertex data to be drawn using a program. Usually an `ElementBuffer` is linked to a `VertexArrays` to issue a Draw command.

## Feedback buffers

## Uniform buffers