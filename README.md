# TigerOS

A custom 64-bit operating system built from scratch with a focus on simplicity and learning.

## Features

- 64-bit long mode support
- Basic VGA text mode output
- Simple shell with command processing
- Basic memory management with paging
- Support for x86_64 architecture
- Multiboot2 compliant bootloader support

## Memory Layout

TigerOS uses the following memory layout:

- **Physical Memory**:
  - `0x00000000` - `0x000FFFFF`: Reserved (1MB)
  - `0x00100000` - `0x001FFFFF`: Kernel Load Address (1MB)
  - `0x00200000` - `0x07FFFFFF`: Available RAM (126MB)

- **Virtual Memory**:
  - `0xFFFFFFFF80000000`: Kernel virtual base address
  - Higher-half kernel with 2MB paging

- **Kernel Sections**:
  - `.multiboot`: Multiboot2 header (must be at start)
  - `.text`: Executable code
  - `.rodata`: Read-only data
  - `.data`: Initialized read-write data
  - `.bss`: Uninitialized data (zero-initialized at runtime)

## Prerequisites

- A Linux/Unix-based system (or WSL on Windows)
- x86_64-elf cross compiler toolchain
- QEMU for emulation
- NASM (Netwide Assembler)
- GRUB (for creating bootable images)

### Installing Dependencies

#### On Ubuntu/Debian:
```bash
sudo apt-get update
sudo apt-get install build-essential nasm qemu grub-common grub-pc-bin xorriso

# Install cross compiler
sudo apt-get install gcc-x86-64-elf
```

#### On Arch Linux:
```bash
sudo pacman -S base-devel nasm qemu grub xorriso

# Install cross compiler
sudo pacman -S gcc-elf
```

## Building

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/tigeros.git
   cd tigeros/kernel
   ```

2. Build the kernel:
   ```bash
   make
   ```

   This will create `tigeros.elf` in the kernel directory.

## Running

### Using QEMU (recommended for development):

```bash
make run
```

### Creating a Bootable ISO:

```bash
make iso
```

This will create `tigeros.iso` which you can:
- Run in QEMU: `make run-iso`
- Burn to a USB drive
- Boot in a virtual machine

## Project Structure

```
tigeros/
├── kernel/
│   ├── src/           # Source files
│   │   ├── boot.asm   # Bootloader and early initialization
│   │   └── kernel.c   # Main kernel code
│   ├── include/       # Header files
│   ├── kernel.ld      # Linker script
│   └── Makefile       # Build system
└── README.md          # This file
```

## Development

### Building Individual Components

- Compile all: `make`
- Clean build: `make clean`
- Build ISO: `make iso`
- Run in QEMU: `make run` or `make run-iso`

### Debugging

To debug with GDB:

1. In one terminal:
   ```bash
   make run-gdb
   ```

2. In another terminal:
   ```bash
   gdb -ex "target remote localhost:1234" -ex "symbol-file kernel/tigeros.elf"
   ```

## License

This project is in the public domain. See the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for any bugs or feature requests.