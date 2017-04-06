# Experimental extensions

It may be possible that the OpenGL driver actually implements extensions not declared by the standard query mechanism (i.e. [glGetStringi](https://www.khronos.org/registry/OpenGL-Refpages/gl4/html/glGetString.xhtml)). OpenGL.Net can detect those extensions, enabling their usage.

## Enable experimental extensions

To enable experimental extensions, call one of the `Gl.EnableExperimentalExtensions` methods. Note that its possible to specify an instance of `Gl.Extensions`, which will be updated accordingly with the experimental extensions detected.

## Why do I need Gl.Extensions?

Despite of what it seems, it is not necessary to call `Gl.EnableExperimentalExtensions` in order to use experimental extensions. Infact OpenGL.Net tries to load all (yes, all) known function pointers from the platform library; indeed, if any experimental method is currently implemented, its function pointer is retrieved anyway.

So, why do you need `Gl.EnableExperimentalExtensions`? Because OpenGL.Net does not fake the returned value of `glGetStringi` and other related functions. Indeed, the only ways advertise the experimental extension is by using a `Gl.Extensions` instance, synchronized by using the dedicated method.