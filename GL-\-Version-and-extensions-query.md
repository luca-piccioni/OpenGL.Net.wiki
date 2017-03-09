# Versions and Extensions

## Scope

Normally, OpenGL applications requires specific minimum OpenGL versions and uses quite a few extensions to achieve better design and performances. However, to get this information, the application is required to create a (temporary) OpenGL context in order to execute the necessary query methods for retrieving the information.

OpenGL.Net retrieves all information automatically, letting the user to execute all methods without worrying about function pointers and context initialization.

## Information available

If the application shall scale to a certain range of devices, the application shall consider various information to run correctly. Usually, this information comprises:
- OpenGL API version: [Gl.CurrentVersion](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Gl.cs#L114)
- OpenGL Shading Language version: [Gl.CurrentShadingVersion](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Gl.cs#L130)
- OpenGL hardware and software limits: [Gl.CurrentVersion](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Gl.cs#L153), which fields are defined in [Gl.Limits.cs](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Gl.Limits.cs) (this source is manually maintained)
- OpenGL driver available extensions: [Gl.CurrentExtensions](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Gl.cs#L143), which fields are defined in [Gl.Extensions.cs](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Gl.Extensions.cs) (this source is automatically aligned to the underlying specification) and in [Gl.Extensions.Core.cs](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Gl.Extensions.Core.cs) (this source is manually maintained; mainly used for treat OpenGL forward compatibility profile features as extensions)
- Hosting platform API version and available extensions.
    - _Windows_ platform extensions: [Wgl.CurrentExtensions](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Wgl.cs#L52), which fields are defined in [Wgl.Extensions.cs](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Wgl.Extensions.cs)
    - _OpenGL for X_ extensions: [Glx.CurrentExtensions](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Glx.cs#L50), which fields are defined in [Glx.Extensions.cs](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Glx.Extensions.cs)
    - _Native (EGL)_ platform: [Egl.CurrentExtensions](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Egl.cs#L81), which fields are defined in [Egl.Extensions.cs](https://github.com/luca-piccioni/OpenGL.Net/blob/master/OpenGL.Net/Egl.Extensions.cs)