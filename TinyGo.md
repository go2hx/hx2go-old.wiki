# TinyGo + hx2go
Hx2go has built-in support for TinyGo, this allows you to target various microcontrollers and IoT-devices.
https://tinygo.org/docs/

## Usage
Simply add the following defines to your hxml file:
```hxml
-D tinygo
-D tinygo.target=arduino
-D tinygo.port=/dev/ttyUSB0
```
  
`tinygo.target` should be set to the target you wish to build for, while `tinygo.port` should be set to the correct port:
- port will likely be formatted as `/dev/ttyUSBN` on Linux.
- port will likely be formatted as `COMN` on windows.

If `-D build-go` is defined it will run `tinygo build`, but if `-D run-go` is defined it will use `flash`. 

## Supported Targets
- arduino
- wasm
- wasi (https://github.com/bytecodealliance/wasmtime)