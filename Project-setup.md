# Setting up hx2go
## Requirements
- haxe5-preview1+ ([download](https://haxe.org/download/version/5.0.0-preview.1/))
- Go 1.21.3+ ([download](https://go.dev/doc/install))

## Installing dependencies
Please open up your terminal and run the following commands:
```sh
haxelib git hxparse https://github.com/Simn/hxparse
haxelib git haxeparser https://github.com/HaxeCheckstyle/haxeparser
```

## Cloning hx2go
Navigate to your desired directory (for example: ``~/Documents``) and clone the repository:
```sh
git clone https://github.com/go2hx/hx2go.git
```
If you've forked our repository you should the URL with your own git repo.

## Setting up a development library
After you've cloned the repository you should navigate to the directory (``cd ./hx2go``) and run the following:
```sh
haxelib dev hx2go .
```
This will link the ``hx2go`` haxelib to your local installation of **hx2go**

## Compiling something
You can simply run ``haxe testbed.hxml`` to compile and run whatever is inside of ``./testbed/Test.hx``

## Profiling (optional)
If something is slow you can profile it using Tracy ([download](https://github.com/wolfpld/tracy/releases/tag/v0.13.1)):
- First ensure that Tracy is installed, the required version may change depending on what version of Haxe is installed.
- Build the project with Tracy enabled using ``haxe profiling.hxml``
    - **NOTE:** Builds with Tracy enabled may be broken on Linux, this will likely be fixed in a Haxe Nightly at some point.
- Run the compiler normally first using ``haxe testbed.hxml`` to generate the .dump
- Launch Tracy and press the button labeled "Connect", it should now tell you that it is connecting.
- Now run the hx2go compiler by launching the built executable in ``./bin`
- If everything worked you should see all the function calls represented as zones. You should refer the [Tracy Manual](https://github.com/wolfpld/tracy/releases/latest/download/tracy.pdf) on knowledge about how to navigate it.
## Regenerating the standard library (optional)
If you've made changes to ``GenStdTypes.hx`` you can simply run ``haxe ./scripts/GenStdTypes.hxml`` to regenerate the standard library.
In the future this process may change when go2hx is capable of generating the required externs.
