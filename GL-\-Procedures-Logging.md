It is possible to log every OpenGL call, using custom delegates. This is enabled only for DEBUG builds.

### How to enable logging

    // Try to be human-readable (optional)
    Gl.QueryLogContext();
    Wgl.QueryLogContext();
    // Simple callback
    KhronosApi.RegisterApplicationLogDelegate(delegate(string format, object[] args) {
        Console.WriteLine(format, args);
    });
    // No need to set KhronosApi.LogEnabled = true

### Sample log

    GetDC(0x001005F0) = 0x070110E5
    // Query WGL extensions.
    wglGetExtensionsStringARB(0x070110E5) = WGL_EXT_depth_float WGL_ARB_buffer_region WGL_ARB_extensions_string WGL_ARB_make_current_read WGL_ARB_pixel_format WGL_ARB_pbuffer WGL_EXT_extensions_string WGL_EXT_swap_control WGL_EXT_swap_control_tear WGL_ARB_multisample WGL_ARB_pixel_format_float WGL_ARB_framebuffer_sRGB WGL_ARB_create_context WGL_EXT_pixel_format_packed_float 
    wglGetPixelFormatAttribivARB(0x070110E5, 1, 0, 1, {NUMBER_PIXEL_FORMATS_ARB}, {0x003C}) = True
    ...
    DescribePixelFormat(0x070110E5, 2, 0, PIXELFORMATDESCRIPTOR={PixelType=Rgba,Flags=None}) = True
    SetPixelFormat(0x070110E5, 2, PIXELFORMATDESCRIPTOR={PixelType=Rgba,Flags=None}) = True
    wglSwapIntervalEXT(1) = False
    wglCreateContextAttribsARB(0x070110E5, 0x00000000, {FALSE}) = 00020000
    wglGetCurrentContext() = 00000000
    wglGetCurrentDC() = 00000000
    wglMakeCurrent(0x070110E5, 0x00020000) = True
    ...
    glGetString(Version) = 3.1.0 - Build 8.15.10.2622
    glGetError() = NoError
    glGetString(ShadingLanguageVersion) = 1.40  - Intel Build 8.15.10.2622
    glGetError() = NoError
    glGenFramebuffers(1, {1})
    glGetError() = NoError
    glGetIntegerv(READ_FRAMEBUFFER_BINDING, 0)
    glGetError() = NoError
    ...
    glGenBuffers(1, {1})
    glGetError() = NoError
    glBindBuffer(ArrayBuffer, 1)
    glGetError() = NoError
    glBufferData(ARRAY_BUFFER, 384, 0x00000000, STATIC_DRAW)
    glBufferSubData(ArrayBuffer, 0x00000000, 384, 0x0ABD9EB0)
    glGetError() = NoError