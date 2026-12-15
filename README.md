# zlib

This is [zlib](https://www.zlib.net/),
packaged for [Zig](https://ziglang.org/).

## How to use it

1. Update `build.zig.zon`:

```
zig fetch --save git+https://github.com/allyourcodebase/zlib#2.0.x
```

2. Update `build.zig`:

```zig
if (b.systemIntegrationOption("z", .{})) {
    exe.root_module.linkSystemLibrary("z", .{});
} else {
    const zlib_dep = b.dependency("zlib", .{
        .target = target,
        .optimize = optimize,
    });
    your_compilation.linkLibrary(zlib_dep.artifact("z"));
}
```
