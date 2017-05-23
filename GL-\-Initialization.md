# The initialization

OpenGL.Net initialize itself when `Gl` is accessed for the first time. The initialization process consists of creating a native window, create an OpenGL context for introspecting versions and extensions. This information can be accessed via `Gl.CurrentVersion` and `Gl.CurrentExtensions` properties, and they are relative to the compatible context created at initialization time.

## Static initialization

To initialize OpenGL.Net explictly, you can execute the static method `Gl.Initialize()`, forcing the static constructor execution. This is particularly useful when you manually manage the OpenGL context creation, instead of using the `DeviceContext` abstraction. Indeed, the static initialization of `Gl` will screw the OpenGL context current on the thread, and can be avoided by calling `Gl.Initialize()`.

## Skip initialization

It is possible to skip the initialization described above. It is sufficient to set the environment variable `OPENGL_NET_INIT` to `NO` (case sensitive) before accessing `Gl` class. In this case `Gl.CurrentVersion` and `Gl.CurrentExtensions` properties will be null.