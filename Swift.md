Some programs compiled with certain swift compilers will crash when loaded with tamatoa.  
The most reliable way to compile swift programs for use with tamatoa is `swift build`.  
Use `swift build -c release` to build in release mode.

Some details:  
`import Foundation` will cause swift to try and locate itself in memory.  
The garbage collector will crash the process around 80% of the time under `swiftc`.  
Xcode will work for some programs, but not others.  