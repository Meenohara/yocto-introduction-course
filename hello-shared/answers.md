## Which compiler option produces position-independent code, and why is it used for shared-library objects?
-fPIC produces position-independent code.
Here position means specific address.  This independence allows the code to execute efficiently at a different address in each process that uses the code. Position-independent code is recommended for the creation of shared objects.

## Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?
The compiler runs on the host machine but generates machine code for the target architecture and ABI (AArch64 GNU/Linux). Therefore, the resulting executable cannot normally run directly on the x86_64 host.

## Which NEEDED entry in hello records its dependency on your library?
Shared library: [libmessage.so]

## Where is print_message undefined, and where is it defined?
$ readelf -Ws hello | grep print_message
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    82: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
$ readelf -Ws libmessage.so | grep print_message
     8: 00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message
    69: 00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message


## Which library supplies the C output routine used by message.c?
Shared library: [libc.so.6]

## How will the runtime dynamic loader find libmessage.so after the two files are copied to another machine?
$ORIGIN resolves to the directory containing hello. The dynamic loader uses the embedded RPATH entry to search that directory for libmessage.so.