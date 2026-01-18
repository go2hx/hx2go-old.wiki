# Externs in hx2go
While working with hx2go you may very often want to use existing Go code, hx2go supports externs which allow you to alter code generation in a way to interface with existing code.

## @:go.StructAccess
`StructAccess` is the primary way of defining the options for extern classes.

### name
The name parameter is used differently depending on the context:
- When using a static function it will be used as the field on which the function is defined.
```hx
@:go.StructAccess({ name: "fmt", imports: ["fmt"] })
extern class Fmt {
    public static function println(e: haxe.Rest<Dynamic>): Void;
}

Fmt.println("Hello World!"); // results in `fmt.Println("Hello World!");
```
- On instance fields, it will assumed that a receiver is defined on the go-side.
```hx
@:go.StructAccess({ name: "*Track" })
extern class Track {
    function play(): Void;
}

var foo: Track;
foo.play(); // results in foo.Play()
```

**NOTE:** you are allowed to use a pointer as the name (in this case ``*Track``)

### imports
Usually you are writing externs for a package, in this case you may use the ``imports`` parameter to provide a list of libraries which should be imported, note that duplicates will automatically be removed. Below is an example which will result in `import "fmt"` inside of go.
```hx
@:go.StructAccess({ imports: ["unicode"] })
extern class Unicode {}
```

### transformName
This option is enabled by default, it will capitalize the first letter of each field. An extern function with the name ``println`` would become ``Println`` inside of go, if disabled, it would stay as ``println``.

### topLevel
Should only be used with static functions, useful if you want to extern functions which are defined in the global scope.
```hx
@:go.StructAccess({ topLevel: true, transformName: false })
extern class Go {
   public static function int(x: Any): GoInt;
}
```

## Syntax.code(String, ...)
In special cases you may want to use special syntax which isn't usually available. This functions take in a string (format) and arguments that should be used inside of the format. Below is an example of ``go.Pointer``:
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