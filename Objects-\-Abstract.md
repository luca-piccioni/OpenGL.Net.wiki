# OpenGL.Objects Abstract

The projects aims to abstract the OpenGL API using an Object-Oriented paradigm. The first OpenGL versions abstract the the API using a state machine. Nowadays the OpenGL API defines lots of object classes, each one with a state vector and a set of operations. The OpenGL state machine is still defined, but reduced respect the oldest OpenGL version due the deprecation of the fixed pipeline functionalities.

## OpenGL.Net.Objects API

The _OpenGL.Net.Objects_ API aims to match the OpenGL API as much as possible, retaining the objects naming. The following points describe the general guidelines:
* Integrated with C# language and .Net framework; un-managed resources are tracked for correct disposition.
* Minimize OpenGL command execution (avoid redundant OpenGL calls); server state should be cached; objects state vectors (i.e. textures, samplers, programs) should be cached; generally any OpenGL command should be executed only if necessary.
* Scale to run on most of the OpenGL implementations; alternative implementations based on optional extension should be implemented; missing extensions could be mimed to overcome the lack of support;

## OpenGL.Net.Objects Features

The _OpenGL.Net.Objects_ API offers the abstractions:
* It abstracts the GraphicsContext
* It abstracts Buffers and Vertex Arrays
* It abstracts Shaders, Includes and Programs,
* It abstracts Textures and Samplers
* It abstracts Framebuffers and Renderbuffers
* It abstracts Queries
* It abstracts the OpenGL server state
* It embeds a portable and extensible shader programs library for ease the shader creation.