## Math library

### Matrices

OpenGL.Net defines matrix utility classes that helps you to control the model-view-matrix. Matrix implementations are based on `float` and on `double` base types.

Matrix classes are aggregated using interfaces:

* `IMatrix`
  * `IMatrix3x3`
  * `IMatrix4x4`
    * `IModelMatrix`
    * `IProjectionMatrix`

The above interfaces are implemented by the following class hierarchies:
* `Matrix : IMatrix`
  * `Matrix3x3 : Matrix, IMatrix3x3`
  * `Matrix4x4 : Matrix, IMatrix4x4`
    * `ModelMatrix : Matrix4x4, IModelMatrix`
    * `ProjectionMatrix : Matrix4x4, IProjectionMatrix`
      * `OrthoProjectionMatrix : ProjectionMatrix`
      * `PerspectiveProjectionMatrix : ProjectionMatrix`
* `MatrixDouble : IMatrix`
  * `MatrixDouble3x3 : MatrixDouble, IMatrix3x3`
  * `MatrixDouble4x4 : MatrixDouble, IMatrix4x4`
    * `ModelMatrixDouble : Matrix4x4, IModelMatrix`
    * `ProjectionMatrixDouble : Matrix4x4, IProjectionMatrix`
      * `OrthoProjectionMatrixDouble : ProjectionMatrixDouble`
      * `PerspectiveProjectionMatrixDouble : ProjectionMatrixDouble`

The `IMatrix` classes has the following methods and properties:

* Get matrix components in column-major order to pass matrix data to OpenGL API
* Matrix arithmetic operators (component-wise addition, multiplication and division)
* Matrix to matrix multiplication (`*` operator)
* Equality operators and `IEquatable<T>` implementation
* Various mathematics operations (transposition, column/row extraction, determinant and inverse matrices)

The `IMatrix3x3` and `IMatrix4x4` has the following methods and properties:

* Arithmetic operators against `Vertex` data structures (vertex transformation)

The `IModelMatrix` classes has the following methods and properties:

* View functions (i.e. `LookAtTarget`)
* Model functions (translate, rotate, scale)

## Data structures

OpenGL.Net has defined a number of data structures useful for passing data to OpenGL. These data structures are the most commonly used types. The available classes are vertices, matrices and colors.

**Vertex structures**

* Value type to support correct marshaling
* Naming convention: _Vertex{postfix}_
* Vertex lengths are 2, 3 and 4.
* Excel all base types: `byte`, `sbyte`, `ushort`, `short`, `uint`, `int`, `float`, `double`, `OpenGL.HalfFloat`
* Support implicit and explicit casting between different lengths of `Vertex` and `Array` types (`float` and `double` variants only)
  * Yes, 4-dimensional vertex is homogeneous vertex coordinate;
  * Yes, 4-dimensional vertex cast to 3-dimensional vertex is properly normalizing dividing by `w` component.
* Support arithmetic operations (addition, subtraction, multiplication and division, component-wise and scalar variants)
* Support dot-product (`*` operator) and cross-product (`^` operator)
* Support equality operators and `IEquatable<T>` interface

**Matrix structures**

* Value type to support correct marshaling
* Naming convention: _Matrix{columns}x{rows}{postfix}_
* Support single-precision and double-precision base types
* Do not implement matrix math, but you can get a `IMatrix `instance using `ToMatrix()` method

**Color structures**

* Value type to support correct marshaling  
* Naming convention: _Color{postfix}_
* Available "color-spaces": _RGB_, _RGBA_, _R (Red)_, _BGR_, _BGRA_ and _sRGB_.
* Excel all bit widths:
  * _RGB/BGR_: 8 bit, 15 bit, 16 bit, 24 bit (`byte`), 48 bit (`ushort`) and 96 bit (`uint`), `float`, `double` and `OpenGL.HalfFloat`
  * _RGBA/BGRA_: 32 bit (byte), 64 bit (ushort), `float` and `OpenGL.HalfFloat`
  * _R (Red)_: 8 bit (`byte`), 16 bit (`ushort`), 32 bit (`uint`), `float`, `double` and `OpenGL.HalfFloat`
