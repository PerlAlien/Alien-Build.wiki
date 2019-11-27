The biggest footgun in Perl and Alien is dealing reliably with static and dynamic libraries.  For a system install it doesn't make much of a difference.  The TL;DR is that regarding a share install for XS you want a static library (UNIX: .a, Windows: .lib) and for FFI you need a dynamic library (Most UNIX: .so, macOS: .dylib, Windows: .dll).

