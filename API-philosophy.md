# API philosophy

The OpenGL API wrapped in _OpenGL.Net_ are automatically generated from the GL specification. All commands, constants and enumerations are under the `OpenGL` namespace, scoped in the classes `Gl`, `Wgl`, `Glx` and `Egl`.

### Command and enumeration naming guidelines

All GL (and related) commands and constants have a prefix for indicating the API which they belongs to. This prefix is removed during the code generation.

* GL commands have removed the _gl_ prefix, GL constants have removed the _GL__ prefix;
* WGL commands have removed the _wgl_ prefix, WGL constants have removed the WGL_ prefix;
* GL commands have removed the _glX_ prefix, GLX constants have removed the _GLX__ prefix;
* EGL commands have removed the _egl_ prefix, EGL constants have removed the _EGL__ prefix;

In the case the command or the constant starts with a numeric character, the symbol is prefixed with an underscore (_) character.

### Command parameters

Normally all command parameters follow the GL specification; in this way the parameter order, type and name are coherent with the specification.

In the case one or more command parameters have an enumeration type, the signature with enumeration types is preferred.

### Command aliasing

Since the GL specification has the concept of command aliasing (equivalent commands), every command being an alias of another command will not be generated.

### Implicit parameters removal

### Special cases - Gen methods

### Special cases - Get methods