Welcome to the aqua wiki!

https://godbolt.org

-march=rv32imc_zve32x -> llvm compilable!

G | Shorthand for the IMAFDZicsr_Zifencei base and extensions

ibex32 "small" profile (system verilog) + pulp ara(but it's 64bit!).

both licensed OK.

gcc not just suuport -> change gcc branch to rvv.

https://blog.jiejiss.com/Setup-an-Arch-Linux-RISC-V-Development-Environment/


# toolchain
https://toolchains.bootlin.com/

# uboot, kernel
uboot with 
```
make qemu-riscv64_spl_defconfig
CROSS_COMPILE=riscv64-buildroot-linux-gnu- make
```
kernel with default.
```
ARCH=riscv CROSS_COMPILE=riscv64-buildroot-linux-gnu- make defconfig
ARCH=riscv CROSS_COMPILE=riscv64-buildroot-linux-gnu- make
```

# rootfs
arch https://archriscv.felixc.at/

# qemu
qemu-user-static
```
../configure --target-list=riscv32-softmmu,riscv64-softmmu --enable-vhost-net --enable-vhost-user
ninja

//user mode
../configure --target-list=riscv32-softmmu,riscv32-linux-user --enable-debug --enable-linux-user --enable-kvm
```
# gcc
```
configure --enable-languages=c,c++ --disable-multilib
../configure --prefix=/opt/riscv --with-arch=rv32imc_zve128x --with-abi=ilp32
```
# LLVM
At least LLVM 16.0 - for vector supported https://llvm.org/docs//RISCVUsage.html.

```
cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug -DLLVM_ENABLE_PROJECTS="clang;lld;lldb" -DLLVM_TARGETS_TO_BUILD="RISCV" ..
```

https://llvm.org/docs/HowToCrossCompileLLVM.html
```

```
compile llvm - ram 50G+ needs. target risc-v add.

sysroot
https://github.com/riscv-collab/riscv-gnu-toolchain

release - riscv32-glibc-xxx.tar.gz

https://code.videolan.org/videolan/dav1d

# profile

https://en.wikipedia.org/wiki/Binfmt_misc
qemu user static
https://www.qemu.org/docs/master/devel/tcg-plugins.html