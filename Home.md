Welcome to the aqua wiki!

# uboot, kernel
uboot with qemu_spl
kernel with default.

# rootfs
arch https://archriscv.felixc.at/

# qemu
```
../configure --target-list=riscv32-softmmu,riscv64-softmmu --enable-vhost-net --enable-vhost-user
ninja
```
# LLVM
At least LLVM 16.0 - for vector supported https://llvm.org/docs//RISCVUsage.html.

```
cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug -DLLVM_ENABLE_PROJECTS="clang;lld;lldb" -DLLVM_TARGETS_TO_BUILD="RISCV" ..
```

compile llvm - ram 50G+ needs. target risc-v add.

sysroot
https://github.com/riscv-collab/riscv-gnu-toolchain

release - riscv32-glibc-xxx.tar.gz

https://code.videolan.org/videolan/dav1d
