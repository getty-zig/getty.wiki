How a Zig value is represented within a data format is determined by whichever Getty serializer you use. So be sure to check how a serialization library is handling things before you starting using it. For example, here's a quick look at how the [Getty JSON](https://github.com/getty-zig/json/) library does things:

```zig
// void -> null
{}

// enum -> "foobar"
.foobar

// tagged union -> {"foo":1}
union(enum) { foo: i32 }{ .foo = 1 }

// tuple -> [1,2,3]
.{ 1, 2, 3 }

// struct -> {"x":1,"y":2}
.{ .x = 1, .y = 2 }
```
 
Similarly, it is up to a Getty deserializer to determine how values within a data format should be parsed and converted into Zig. For instance, the Getty JSON library has no issues converting the JSON object `{"foo":1}` into a tagged union. However, other deserializers may expect something different from their input data when deserializing into a union value.
