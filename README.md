# Educational x86 operating system

This repository contains a 32-bit x86 teaching operating system written in C and assembly for a Multiboot bootloader. Its source includes paging, interrupt handling, a scheduler, terminal and device drivers, a filesystem, and process-related system calls. The repository also includes historical build objects, a kernel image, a filesystem image, and a boot disk image.

## Build and run status

The original build expects a Linux environment with GNU make and an x86-capable GCC and binutils toolchain. The existing Makefile builds `bootimg` after `make dep` and `make`. It was written for an older course environment and has not been verified with a current toolchain. The included `bootimg` and disk image are historical artifacts and may not match the source.

The historical `debug.sh` modifies the disk image, requires elevated privileges, and deletes fixed directories at `/tmp/mp3` and `/mnt/tmpmp3`. Review it and use a disposable environment before running it. Building the kernel no longer invokes that script automatically.

Running the complete system requires a compatible x86 emulator or machine and a bootloader configured to load the kernel and filesystem module. The original course-specific setup described in `INSTALL` is not included, and the boot process has not been verified from this checkout.
