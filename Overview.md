Getty is a framework for building **robust**, **optimal**, and **reusable** (de)serializers in Zig.

Typically, (de)serializer implementations in Zig end up being functions that take a value, switch on its type, and (de)serialize based on the resulting type information. In fact, this is exactly what `std.json` does! The problem though, is that this approach is very brittle, inflexible, and ends up being a lot of unnecessary work. The goal of Getty is to help you avoid all of that and reduce the amount of code you need to write a (de)serializer that is customizable, performant, and able to support many different data types out of the box (including ones in the standard library).

And it doesn't matter whether you're working with JSON, YAML, TOML, or whatever other data format there is. Getty is data format-agnostic, so as long as you can figure out how to map from your data format to Getty's data model, you should be good to go!

```zig
const std = @import("std");
const getty = @import("getty");

const OppositeSerializer = struct {
    pub usingnamespace getty.Serializer(
        @This(),
        Ok,
        Error,
        null,
        null,
        null,
        null,
        null,
        .{ .serializeBool = serializeBool },
    );

    const Ok = void;
    const Error = error{};

    fn serializeBool(_: @This(), value: bool) Error!Ok {
        std.debug.print("{}\n", .{!value});
    }
};

pub fn main() anyerror!void {
    const s = (OppositeSerializer{}).serializer();

    try getty.serialize(true, s);
    try getty.serialize(false, s);

    try getty.serialize(&&true, s);
    try getty.serialize(&&false, s);
}
```

```sh
$ zig build run
false
true
false
true
```