Welcome to the b1m0-dbg wiki!

### Commands:
* Parsing Elf File: 
     - `info header` - display the ELF file header.
     - `info sections` - display the program headers.
     - `info segments` - display the sections' header.
     - `info symbols` -  display symbols<strong>(unimplemented)</strong>.

* Tracing syscalls: 
     - `trace sys` - Trace syscalls
     - `step syscall` - Continue execution until syscall.
     - `trace $syscall_number` - Tracing specific syscall <strong>(unimplemented)</strong>.

* Stepping: 
     - `single step` or `ss`
     - `_start` - jumping to _start
     - `finish` - step out <strong>(unimplemented)</strong>.

* Check executable security mitigation:
     - `cheksec`

* Get/Set Registers:
     - `regs` - dump all registers
     - `set $(regsiter name) = value` - set register.

* Breakpoints: 
     - `break *(address)` - set breakpoint at specific address
     - `lsb` - list all breakpoints

* Continue execution: 
     - `continue` or `c`

* Process information: 
     - `info proc cmdline` - Show the original command line of the process.
     - `info proc maps`  - Show the memory address space ranges accessible in a process.

* quit: 
     - `quit` or `q`