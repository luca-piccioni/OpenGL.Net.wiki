# Resource

A `Resource ` is meant for managing any resource that can be shared by many users. The following abstract requirement are satisfied:
* A reference counter used for sharing and disposing the instance
* `IDisposable` interface implementation.
* Instance lifetime tracking