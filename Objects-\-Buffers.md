# Buffer - GPU buffer object abstraction

`Buffer` is the class that abstract the OpenGL buffer object. It allocate a storage where OpenGL can read from or write to. Buffer objects are often part of a vertex array, used for drawing vertices, but extended OpenGL can uses special targets for various uses.

## Basic buffer

The `Buffer` class is the base abstract class for managing OpenGL buffers.

### Storage

 The `Buffer` class defines two distinct storage: the CPU client buffer and the GPU buffer. The former can be thought as a temporary storage used for uploading the data onto the GPU buffer, while the latter is the storage actually used by OpenGL when commanded. This sort of double-buffer allow class users to operate on the client buffer asynchronously with respect to OpenGL, since it uses the GPU buffer for drawing.

For static buffers, the CPU buffer is disposed once the GPU buffer has been uploaded: this improves the memory footprint since only the GPU buffer is actually required for operating on the data.

### Mapping buffers

Once `Buffer` has allocated the buffers, they can be mapped in memory for accessing to it directly using a pointer. Potentially the OpenGL driver can improve performances when streaming vertex arrays using this technique. The `Buffer` interface allows mapping the CPU buffer or the GPU buffer as well.

### Extensions support

* _GL_ARB_vertex_buffer_object_: the 'Buffer' class uses the extension to make buffer "resident" on GPU device for faster performance. In the case the extension is not supported, the GPU buffer is merely system memory, and the drawing commands will change accordingly.

## Array buffers

The `ArrayBuffer` is a `Buffer` implementation specialized for streaming vertex data to be drawn using a shader. Usually an `ArrayBuffer` is linked to a shader program attribute, and given the vertex layout the elements passed to shader program threads contains buffer data.

The `ArrayBuffer` class allocates the storage for an array of elementary shader input: vectors excelling 1 to 4 components, excelling base components of type half/single/double-precision floating-point and unsigned/signed integers.

## Elementary array buffer

## Interleaved array buffer

## Element buffers

## Feedback buffers

## Uniform buffers