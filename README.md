# no_std Rust example for QEMU ARM "virt" machine with Cortex-A53 processor

## Prerequisites

Run `sudo apt install qemu-system-arm gdb-multiarch`

## Build and run

```
cargo qemu        # release build; connect with `telnet localhost 5678`
cargo qemu-debug  # debug build; QEMU halts and waits for GDB on localhost:1234
```

Both are aliases in `.cargo/config.toml`, which also holds the QEMU command (in the `runner` and again in the `qemu-debug` alias).

## Notes

- The `-softfloat` target keeps the compiler from using the FP/SIMD registers. The FPU is disabled at EL1, and `irq_entry` doesn't save those registers
- The ELF is passed straight to `-kernel`, so QEMU loads it at its linked address (0x40080000) and jumps to `_start`
