Welcome to the aqua wiki!

# LLVM
At least LLVM 16.0 - for vector supported https://llvm.org/docs//RISCVUsage.html.

```
cmake -DCMAKE_BUILD_TYPE=Debug -DLLVM_ENABLE_PROJECTS="clang;lld;lldb" -DLLVM_TARGETS_TO_BUILD="X86;RISCV" 
```

compile llvm - ram 50G+ needs. target risc-v add.

sysroot

# qemu, spike
test qemu or spike with binary.

# real software
