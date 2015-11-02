# Running in the Debugger

The GrokIt system can be run through gdb using the shell command `grokit [-o] debug [path]`, where the `-o` option turns off optimization and `path` represents the path of the piggy file for the query.

# Enabling the Clang Address Sanitizer

## Grokit Executable

To enable the clang address sanitizer for the overall Grokit executable, you must enable the following options in the Makefile and recompile:

```make
# Clang address sanitizer
CCFLAGS += -fsanitize=address
LINKFLAGS += -fsanitize=address
```

Note: address sanitization must be enabled separately for generated code. Turning on address sanitization for the main executable does not automatically enable it for the generated code, as it is compiled completely separately.

## Generated Code

**Note**: In order for address sanitization to function for generated code, the main Grokit executable must be compiled with address sanitization support.

To enable the clang address sanitizer, specify the additional option `-c "clang-addrsan"` when running a query. For example:

`grokit [-o] -c "clang-addrsan" (run|debug) path`

The address sanitizer can also be enabled by default by navigating to `<backend install dir>/src/Tool_DataPath/executable/config` and running:

`./set_default.sh clang-addrsan`

The system default is the `clang` profile.