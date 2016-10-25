## Data structures

OpenGL.Net has defined a number of data structures useful for passing data to OpenGL. These data structures are the most commonly used types:

**Vertex data structures**

* Value type to support correct marshaling
* Naming convention: _Vertex{postfix}_
* Vertex lengths are 2, 3 and 4.
* Excel all base types: `byte`, `sbyte`, `ushort`, `short`, `uint`, `int`, `float`, `double`, `OpenGL.HalfFloat`
* Support implicit and explicit casting between different lengths of `Vertex` and `Array` types (`float` and `double` variants only)
* Support arithmetic operations (addition, subtraction, multiplication and division, component-wise and scalar variants)
* Support dot-product (`*` operator) and cross-product (`^` operator)
* Support equality operators and `IEquatable<T>` interface

**Color data structures**

* Value type to support correct marshaling  
* Naming convention: _Color{postfix}_
* Available "color-spaces": _RGB_, _RGBA_, _R (Red)_, _BGR_, _BGRA_ and _sRGB_.
* Excel all bit widths:
  * _RGB/BGR_: 8 bit, 15 bit, 16 bit, 24 bit (`byte`), 48 bit (`ushort`) and 96 bit (`uint`), `float`, `double` and `OpenGL.HalfFloat`
  * _RGBA/BGRA_: 32 bit (byte), 64 bit (ushort), `float` and `OpenGL.HalfFloat`
  * _R (Red)_: 8 bit (`byte`), 16 bit (`ushort`), 32 bit (`uint`), `float`, `double` and `OpenGL.HalfFloat`
