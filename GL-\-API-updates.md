Suppose you need a brand new extension exposed by the lastest OpenGL driver. How include it in OpenGL.Net? It is not that hard.

Follow the steps:

1. Checkout the OpenGL XML Registry at https://cvs.khronos.org/svn/repos/ogl/trunk/doc/registry/public/api/. Copy the following files to the `/GLSpecs/` directory:
  * gl.xml
  * wgl.xml
  * glx.xml
  * egl.xml

2. Optionally, update documentation source by checking-out OpenGL manuals:
  * [OpenGL 4 Manual](https://cvs.khronos.org/svn/repos/ogl/trunk/ecosystem/public/sdk/docs/man4)
  * [OpenGL 2 Manual](https://cvs.khronos.org/svn/repos/ogl/trunk/ecosystem/public/sdk/docs/man2)
  * [OpenGL ES](https://cvs.khronos.org/svn/repos/ogles/trunk/sdk/docs)
  * [EGL](https://cvs.khronos.org/svn/repos/registry/trunk/public/egl/sdk/docs/man)
  
  Sync the directories located at `/GLMan` with the correponding repositories checked-out above.

3. Open the solution file `/BindingsGen.sln`. Build the _BindingsGen _project, using the _Release_ configuration. Then run it: it takes some minute.

4. Try to compile the _OpenGL.Net_ project: if no compilation errors occurs, you have almost done. In the case of compilation errors, you should check how to fix them by configuring (or modifying) the _BindingsGen _executable.

5. Check actual modifications on OpenGL.Net project. If they are accettable, commit them. Enjoy.