# OpenGL.Objects Abstract

The projects aims to abstract the OpenGL API using an Object-Oriented paradigm. The first OpenGL versions abstract the the API using a state machine. Nowadays the OpenGL API defines lots of object classes, each one with a state vector and a set of operations. The OpenGL state machine is still defined, but reduced respect the oldest OpenGL version due the deprecation of the fixed pipeline functionalities.

## OpenGL.Net.Objects API

The OpenGL.Net.Objects API aims to be match the OpenGL API as much as possible, retaining the objects naming. The following points describe the general guidelines:
* Exposes abstractions offering most of what OpenGL implementations;
* Integrates with C# language and .Net framework;
* Minimize OpenGL command execution (avoid redundant OpenGL calls);
* Scale to run on most of the OpenGL implementations offering different set of OpenGL extensions