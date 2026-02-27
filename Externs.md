# Externs in hx2go
While working with hx2go you may very often want to use existing Go code, hx2go supports externs which allow you to alter code generation in a way to interface with existing code.

## @:go.TypeAccess
`TypeAccess` is the primary way of defining the options for extern classes.

### name
The name parameter is used differently depending on the context:
- When using a static function it will be used as the field on which the function is defined.
```hx
@:go.TypeAccess({ name: "fmt", imports: ["fmt"] })
extern class Fmt {
    public static function println(e: haxe.Rest<Dynamic>): Void;
}

Fmt.println("Hello World!"); // results in `fmt.Println("Hello World!");
```
- On instance fields, it will assumed that a receiver is defined on the go-side.
```hx
@:go.TypeAccess({ name: "*Track" })
extern class Track {
    function play(): Void;
}

var foo: Track;
foo.play(); // results in foo.Play()
```

**NOTE:** you are allowed to use a pointer as the name (in this case ``*Track``)

### imports
Usually you are writing externs for a package, in this case you may use the ``imports`` parameter to provide a list of libraries which should be imported, note that duplicates will automatically be removed. Below is an example which will result in `import "unicode"` inside of go.
```hx
@:go.StructAccess({ imports: ["unicode"] })
extern class Unicode {}
```

### transformName
This option is enabled by default, it will capitalize the first letter of each field. An extern function with the name ``println`` would become ``Println`` inside of go (First letter capitalization denotes that the field is public), if disabled, it would stay as ``println`` (private access in Go).

### topLevel
Should only be used with static functions, useful if you want to extern functions which are defined in the global scope.
```hx
@:go.TypeAccess({ topLevel: true, transformName: false })
extern class Go {
   public static function int(x: Any): GoInt;
}
```

## Syntax.code(String, ...)
In special cases where you want to inject code into the end target, and allow using special syntax which isn't usually available in Haxe code. This functions take in a string (format) and arguments that should be used inside of the format. Below is an example of ``go.Pointer``:
```hx
abstract Pointer<T> {

    public var value(get, set): T;

    public static extern inline function addressOf<T>(x: T): Pointer<T> {
        return Syntax.code("(&{0})", x);
    }

    @:to
    private extern inline function get_value(): T {
        return Syntax.code("(*{0})", this);
    }

    private extern inline function set_value(x: T): T {
        Syntax.code("*{0} = {1}", this, x);
        return x;
    }

}
```

Please note the following:
- The hx2go compiler is unable to track if the result of code insertion is an expression or statement, you should always consider where/how the results of `Syntax.code(...)` is being used as no preprocessing is done on the result.
- You should be careful about using types or functions without providing them inside of the argument list, while it may seem fine at first your code could potentially break if inlined or DCE'd.
     - GOOD: `Syntax.code("{0} * 2.0", getSum());`
     - BAD: `Syntax.code("getSum() * 2.0");`

## go.Pointer\<T\>
This type can be used to represent a pointer, they work as you expect and can be used outside of externs. 
```hx
var num: Int = 3;
var ptr: Pointer<Int> = Pointer.addressOf(num);
Fmt.println(ptr, ptr.value);
```
**NOTE:** You should avoid passing a literal to `addressOf`, it may not work as expected.

## go.Tuple\<T\>
This type can be used to model multi-return-types (MRTs), hx2go will do the required transformations whenever the return type of an extern function is set to it. Normally, MRTs have very strict usage patterns which have been made way less strict inside of Haxe: you may assign, pass around or otherwise do anything you'd normally do with a return type. The primary limitation is that tuples cannot be instantiated outside of externs.

```hx
@:go.TypeAccess({ name: "os", imports: ["os"] })
extern class OS {
    @go.Tuple("handle", "err") static function open(path: String): Tuple<{ handle: File, err: Error }>;
}
```
```hx
var file = OS.open("test.txt");
if (file.error != null) {
   Fmt.println("Something went wrong!", file.error);
}

Fmt.println("File open!", file.handle);
```

The names can be fully user defined, the order is defined in ``@:go.Tuple``, the actual order of the fields are ignored.

## go.Result<R, E = Error>
Just like the tuple type, the `Result<T>` type is only meant for externs. This type exists to model MRTs formatted like `(*os.File, error)`
With this type, you have 3 ways to handle errors in a manner that is null-safe:
1. By using switch statements
```hx
switch OS.open(path) {
   case Ok(r): Fmt.println("File opened :-)", r);
   case Err(e): Fmt.println("Failed :'(", e);
}
```

2. By using `sure()` or `f()!`
```hx
var file = OS.open(path).sure(); // throws if it fails
// OR
var file = OS.open(path)!; // throws if it fails
```

3. By conversion to `Tuple<T>` (not null-safe)
```hx
final tuple = OS.open(path).tuple();
if (tuple.error != null) {
    Fmt.println("Error:", tuple.error);
    return;
}

Fmt.println("Tuple result:", tuple.result);
```

The above assumes the following extern:
```hx
@:go.TypeAccess({ name: "os", imports: ["os"] })
extern class OS {
    static function open(path: String): Result<File, Error>;
}
```

Note that `Result<File, Error>` can be shortened to `Result<File>`.

## @:structInit
Whenever you combine `@:go.TypeAccess` with `@:structInit` it will be detected as a struct, this means that the following:
```hx
@:structInit
@:go.TypeAccess({ name: "machine.PinConfig", imports: ["machine"] })
extern class PinConfig {
    var mode: PinMode;
}
```

allows for:

```hx
var config: PinConfig = {
   mode: PinMode.pinOutput
};
```

which results in:

```go
var config machine.PinConfig = machine.PinConfig({ Mode: machine.PinOutput })
```

Just like normal, you can use the options inside of `@:go.TypeAccess` to customise the behaviour. Note that the `topLevel` option is not supported!

## @:go.NativeCast
By default, extern classes will already cast like normal go types. In rare cases you may want to cast in a normal way for non-extern classes.

## @:go.ProcessedType
Marks the type for internal processing by the compiler, shouldn't be relevant to externs.

## -D install-dep-go
Installing your dependencies manually is quite annoying. When using this define, hx2go will automatically find all used packages and install them for you. If your library is unused, hx2go won't fetch them.