
### How to Build

```
$ make config
$ make CROSS_COMPILE=aarch64-linux-gnu-
```

### How to run on QEMU virt

```
$ qemu-system-aarch64 \
    -M virt,
    -M virt,virtualization=on \
    -m 2G \
    -bios u-boot.bin \
    -drive if=none,file=fat:rw:mnt,id=hd0 \
    -device virtio-blk-device,drive=hd0 \
    -serial mon:stdio \
    -nographic
```
