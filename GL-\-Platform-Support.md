The OpenGL.Net dynamically loads Khronos API dynamically. Depending on the platform, the path of the host-specific libraries are hard-encoded, and documented here for reference. Library paths were encoded to avoid to the user the burden of the manual setup of a host-specific application configuration file (app.config), for each supported system.

Libraries searched by various supported API are:
* OpenGL Destktop **[GL]**
* OpenGL ES 1 **[GLES2]**
* OpenGL ES 2 **[GLES2]**
* Platform APIs for Windows **[WGL]**, for Unix **[GLX]** and native **[EGL]**
* Broadcom VideoCore IV **[VC4]**
* OpenWF Compositor **[WFC]**

Below there are listed the library paths used for requesting symbol loading. Those strings can be modified on specific environment using an application configuration file, but they should be fine for any standard system.

### Windows

* **[GL]**: "*opengl32.dll*"
* **[GLES1]**: "*libGLESv1_CM.dll*"
* **[GLES2]**: "*libGLESv2.dll*"
* **[WGL]**: "*opengl32.dll*" 
* **[EGL]**: "*libEGL.dll*"

### GNU/Linux

* **[GL]**: "*libGL.so.1*"
* **[GLES1]**: "*libGLESv2.so*"
* **[GLES2]**: "*libGLESv2.so*"
* **[GLX]**: "*libGL.so.1*"
* **[EGL]**: "*libEGL.so*"
* **[VC4]**: "*libbcm_host.so*"
* **[WFC]**: "*libWFC.so*"

## MacOS

* **[GL]**: "*/usr/X11/lib/libGL.1.dylib*"
* **[GLX]**: "*libGL.so.1*"

## Android

* **[GLES1]**: "*libGLESv2.dll*"
* **[GLES2]**: "*libGLESv2.dll*"
* **[EGL]**: "*libEGL.dll*"
