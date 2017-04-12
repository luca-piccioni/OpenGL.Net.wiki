# Resource

A `Resource` is meant for managing any resource that can be shared by many users. Its main purpose is tracking the instances, for:
* disposing the instance automatically
* detecting non-disposed resources (un-managed leaks)
* Aggregating resources (composition)

## Reference counter and IDisposable

The `Resource` implementation implements the `IDisposable` pattern. Because a `Resource` can be shared with many entities, a reference counter is used to determine the proper time to execute the disposal. When an entity reference a `Resource`, it executes the `Ref` method on the instance; before resetting the `Resource` reference the entity is responsible to execute the method `Unref` on the instance. The property `RefCount` returns the number of entities referencing the `Resource` instance.

The `Resource` is actually disposed when the `Unref` method (or the `Dispose` method) is called, and the reference counter is zero.

## Aggregated resources

`Resource` instances usually aggregate other resources. The (protected) methods `LinkResource`, `UnlinkResource` and `SwapResources` are used to manage other resource instances;  they will be un-referenced automatically when the `Resource` is actually disposed.

## Detecting non-disposed resources

The `Resource` implementation keep track of living instances; indeed there is a chance of detecting non-disposed `Resource` instances at application exit by executing the static method `Resource.CheckResourceLeaks`. The method will log information about leaked `Resource` instances.

However, this debugging utility is available only in the _Debug_ version of the project.