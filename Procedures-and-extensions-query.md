# Procedures and extensions query

The `Gl`, `Wgl`, `Glx` and `Egl` classes have static members that are automatically initialized to the proper values for the hosting system. The underlying fields are:
- `Gl.CurrentVersion`
- `Gl.CurrentShadingVersion`
- `Gl.CurrentLimits`
- `Gl.CurrentExtensions`
- `Wgl.CurrentExtensions`
- `Glx.CurrentExtensions`
- `Egl.CurrentExtensions`