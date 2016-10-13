# The OpenGL.GlControl

OpenGL.Net comes with a *System.Windows.Forms.UserControl* control that allow to draw using OpenGL.Net without much hassle. You need to just design the control instance in you application, and handle the relevant events to manage the drawing operations.

```C#
private void RenderControl_ContextCreated(object sender, GlControlEventArgs e)
{
	// Here you can allocate resources or initialize state
    Gl.MatrixMode(MatrixMode.Projection);
    Gl.LoadIdentity();
    Gl.Ortho(0.0, 1.0f, 0.0, 1.0, 0.0, 1.0);

    Gl.MatrixMode(MatrixMode.Modelview);
    Gl.LoadIdentity();
}

private void RenderControl_Render(object sender, GlControlEventArgs e)
{
    Control senderControl = (Control)sender;

	Gl.Viewport(0, 0, senderControl.ClientSize.Width, senderControl.ClientSize.Height);
	Gl.Clear(ClearBufferMask.ColorBufferBit);

	Gl.Begin(PrimitiveType.Triangles);
	Gl.Color3(1.0f, 0.0f, 0.0f); Gl.Vertex2(0.0f, 0.0f);
	Gl.Color3(0.0f, 1.0f, 0.0f); Gl.Vertex2(0.5f, 1.0f);
	Gl.Color3(0.0f, 0.0f, 1.0f); Gl.Vertex2(1.0f, 0.0f);
	Gl.End();
}

private void RenderControl_ContextDestroying(object sender, GlControlEventArgs e)
{
    // Here you can dispose resources allocated in RenderControl_ContextCreated
}
```

## Context attributes

Since the *GlControl* creates an OpenGL context at handle creation time, there are designer properties that allow to control the context creation.

The GlControl implementation allow to control the OpenGL context attributes only in the case the driver implements OpenGL 3.1 or the *WGL_ARB_create_context* extension; this will allow you to:
- set a specific OpenGL version (i.e. 3.3);
- setup *debug* and *forward compatibility* context flags;
- request a specific OpenGL profile (only if *WGL_ARB_create_context_profile* extension is supported)
  - *Core* profile
  - *Compatibility* profile
- request a robust context

## Framebuffer attributes

The pixel format is essential in the application initialization. The *GlControl* allow the definition of the minimum requirements of the buffers.