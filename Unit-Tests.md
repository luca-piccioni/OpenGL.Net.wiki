Despite most of the public API is derived from the Khronos specifications, there are many components that are components that ease the OpenGL integration in applications. Even if their contracts/behaviors are mostly defined, I'm trying to consolidate their API by unit testing.

This issue keep tracking the development of the unit testing of those components that are outside the Khronos specification scope.

### KhronosVersion

- [x] `KhronosVersion(int major, int minor, string api)`
- [x] `KhronosVersion(int major, int minor, int revision, string api)`
- [x] `KhronosVersion(int major, int minor, int revision, string api, string profile)`
- [ ] `KhronosVersion(KhronosVersion other)`
- [x] `KhronosVersion(KhronosVersion other, string profile)`
- [x] `bool operator ==(KhronosVersion left, KhronosVersion right)`
- [x] `bool operator !=(KhronosVersion left, KhronosVersion right)`
- [ ] `bool operator >(KhronosVersion left, KhronosVersion right)`
- [ ] `bool operator <(KhronosVersion left, KhronosVersion right)`
- [ ] `bool operator >=(KhronosVersion left, KhronosVersion right)`
- [ ] `bool operator <=(KhronosVersion left, KhronosVersion right)`
- [x] `KhronosVersion Parse(string input)`
- [x] `KhronosVersion Parse(string input, string api)`
- [ ] `bool IsCompatible(KhronosVersion other)`
- [ ] `string ToString()`
- [ ] `bool Equals(KhronosVersion other)`
- [x] `bool Equals(object obj)`
- [x] `int GetHashCode()`
- [x] `int CompareTo(KhronosVersion other)`

### DeviceContext