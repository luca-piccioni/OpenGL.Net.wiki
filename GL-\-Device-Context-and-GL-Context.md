OpenGL.Net offers raw API that you can use for implementing your own abstraction layer. However, it offers also a set of utilities for creating the appropriate device contexts depending on the platform and the host-specific environment.

OpenGL.Net does not implement (publicly) a common window abstraction, letting the user to decide which library should create and manage the system user interface. Normally a UI tool-kits offer many ways to get a native window handle, representing the attachment to a renderable area. Additionally to the window handle, most of systems requires also a display handle, often derivable from the window handle (but on Windows the display handle is not meaningful, defaulting to zero).

Using the display and window handles, platform APIs allow creation of the device context, which is necessary for creating OpenGL contexts. The OpenGL context management is responsibility of the platform API as well, like swapping back buffer, managing OpenGL context currency, and so on: `DeviceContext` class ease the user for managing OpenGL contexts.

## Device Context Overview

The `DeviceContext` abstraction can be thought as an factory of OpenGL contexts, managing current OpenGL context and managing buffers swapping (double-buffering and V-Sync). When an OpenGL context is made current, it should be made current on the `DeviceContext` instance that has created it; platform-specific behavior may allow mixing device contexts and OpenGL contexts.

A `DeviceContext` can be created using one of the following `DeviceContext` methods:
- `static DeviceContext Create(IntPtr display, IntPtr windowHandle)`
- `static DeviceContext Create()`
- `static DeviceContext Create(INativePBuffer nativeBuffer)`

## Basic factory

Device contexts are normally created by native handles offered by the underlying platform API. The method `public static DeviceContext Create(IntPtr display, IntPtr windowHandle)` should be used when using a native window as rendering destination.

	using (DeviceContext device = DeviceContext.Create(display, handle)) {
		device.ChoosePixelFormat(new DevicePixelFormat(24));

		IntPtr ctx = device.CreateContext(IntPtr.Zero);
		if (device.MakeCurrent(ctx) == false)
			throw new InvalidOperationException();
                // ...
	}

## Windowless Factory

It is possible to create `DeviceContext` instances that apparently they are not linked to any native window by using `static DeviceContext Create()`. However, you should be aware that the instances created with this method may be bound to a common native window. The common (and hidden) native window is created at OpenGL.Net initialization time, and kept for offering the device context factory method.

Indeed it's possible to use concurrently multiple device contexts created using this method, but they should be used for off-screen rendering purposes.

	using (DeviceContext device = DeviceContext.Create()) {
		// XXX: device.ChoosePixelFormat(new DevicePixelFormat(24)); will throw an exception
		// XXX: device.SetPixelFormat(...); will throw an exception the same

		IntPtr ctx = device.CreateContext(IntPtr.Zero);
		if (device.MakeCurrent(ctx) == false)
			throw new InvalidOperationException();
                // ...
	}
}

## P-Buffer Factory

Most of the platforms offers a pixel buffer storage which able users to perform off-screen rendering on platform-specific resources, called P-Buffers. The method `static DeviceContext Create(INativePBuffer nativeBuffer)` can be used for creating `DeviceContext` instances able to render on the specified `INativePBuffer` instance.

The appropriate `INativePBuffer` instance can be created by `INativePBuffer CreatePBuffer(DevicePixelFormat pixelFormat, uint width, uint height)`. Since the P-Buffer pixel format is already determined at construction time, you must not set the `DeviceContext` pixel format.

# GL Context Overview

Once you have the most appropriate DeviceContext implementation, you should initialize it for managing GL context instances. Each GL context instance is identified by an `IntPtr` (that is simply a pointer).

Here is the `DeviceContext` abstract interface:
- `IntPtr CreateContext(IntPtr sharedContext)`
- `IntPtr CreateContextAttrib(IntPtr sharedContext, int[] attribsList)`
- `bool MakeCurrent(IntPtr ctx)`
- `bool DeleteContext(IntPtr ctx)`
- `void SwapBuffers()`
- `bool SwapInterval(int interval)`
- `DevicePixelFormatCollection PixelsFormats { get; }`
- `void ChoosePixelFormat(DevicePixelFormat pixelFormat)`
- `void SetPixelFormat(DevicePixelFormat pixelFormat)`

Before creating any GL context, a pixel format must be defined for the device context. You must set the pixel format only if the DeviceContext was created by `Create(IntPtr display, IntPtr windowHandle)`; in the other cases you shouldn't attemp to set any pixel format.

You can use SetPixelFormat or ChoosePixelFormat, depending whether you want to manually select the pixel format.