# GraphicsResource - GPU resource

## IGraphicsResource - GPU resource interface

The `Resource` class is useful for sharing and disposing generic resources. However, OpenGL objects have some restriction for being created, updated and disposed; indeed every resource associated to a `GraphicsContext` requires to implement the `IGraphicsResource` interface, basically implemented by the `GraphicsResource`.

### Identification and OpenGL context coupling

Each OpenGL object class is identified with the `IGraphicsResource.ObjectClass` property. All objects having the same class, have the same `ObjectClass`. Each OpenGL object instance is identified by `IGraphicsResource.ObjectName`; but the object name is unique only within a OpenGL context namespace, that is the one which has created the `IGraphicsResource`.

Indeed, using `ObjectName` and `ObjectNamespace` it is possible to determine whether an OpenGL object exists for an OpenGL context using `IGraphicsResource.Exists(GraphicsContext)`.

### Resource allocation and disposal

The allocation and the disposition of the actual OpenGL object requires a current OpenGL context. Indeed the methods `IGraphicsResource.Create(GraphicsContext)` and `IGraphicsResource.Delete(GraphicsContext)` are used to allocate and deallocate GPU resources.

Deriving from `Resource`, the disposition of the resources is performed respecting the `Resource` interface (reference counting and automatic disposition).

## GraphicsResource - GPU resource abstract implementation

The `GraphicsResource` class implements the `IGraphicsResource` interface, and it offers a good base implementation for concrete GPU resources abstractions. 

### Aggregating GPU resources

As `Resource` class is able to aggregate other `IResource` instances, the `GraphicsResource` class is able to aggregate other `IGraphicsResource` instances. Indeed the protected methods `GraphicsResource.LinkResource`, `GraphicsResource.UnlinkResource` and `GraphicsResource.SwapGpuResources` can be used for managing aggregated resources.

## UserGraphicsResource - Aggregated GPU resource


