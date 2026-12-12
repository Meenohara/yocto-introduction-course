## Toolchain used
- aarch64-linux-gcc.br_real (toolchains.bootlin.com 2026.08-1) GCC 15.3.0
- Build environment: x86_64 GNU/Linux(Host)

## Build command
- Ensure the toolchain's bin directory is included in PATH.
- Build commands are configured in Makefile
- Run `make clean` to remove previous build artifacts, followed by `make` to build the project.

## Runtime loader choice
- The executable `hello` is dynamically linked 
- Runtime shared library search path(RUNPATH) is configured using $ORIGIN to locate libmessage.so
- Linker option used for building `hello` are `-Wl,-rpath,'$$ORIGIN'`
- $ORIGIN is a dynamic linker token that resolves to the directory containing the executable. This allows the runtime loader to find libmessage.so when it is placed in the same directory as hello.
This avoids hardcoding an absolute path from the build host and does not require setting LD_LIBRARY_PATH.

Verified using:  
`readelf -d hello`

The dynamic section contains:  
`(RUNPATH) Library runpath: [$ORIGIN]`

## Reproduce build
export PATH=/media/meena/2TB/iomicocourse/yocto-introduction-course/aarch64--glibc--stable-2026.08-1/bin:$PATH

make clean
make

file hello libmessage.so

readelf -d hello
readelf -d libmessage.so

readelf -Ws hello | grep print_message
readelf -Ws libmessage.so | grep print_message
