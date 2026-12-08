# MS's page

A page to record the milestones & problems I face while working on my projects.

It's also to encourage myself to `commit` more.

Most of the files i write about are in my Github repo, feel free to [check it out](https://github.com/levisJacket).

Was built at 26/11/12; progress before it might only have brief notes.

# [HakEngine](https://github.com/levisJacket/HakEngine)

An in-progress 3D game engine written in C++.

Not in-progress much for now, since I started focusing on the latter.

- **Cmake** to build
- **GLFW** for Windowing
- **OpenGL** for graphics
- parses `.stl` for meshes, `.png` for textures
- Lighting 
- Integrated **Jolt Physics** (tried to build one from scratch; soon realized i'm not a genius)
- simple input processing

- Shadowing (TODO)
- UI (TODO)
- audio (TODO)


# [HakOS](https://github.com/levisJacket/HakOS)

To dabble in the low level arts. 

Single-cored for now

Final goal is to integrate BASH.



- bootloader
- memory size scan
- switching into 32bit protected mode
- settin up gdt
- isr & irq installation
- paging memory manager & page allocation
- page directories for virtual memory mapping
- ~~makeshift shell~~ (moved to a seperate shell process)
- process & pcbs
- scheduling on int 32
- keyboard callbacks & keyboard buffer

- shutting down processes ~~(TODO)~~ Done

- file system (TODO)

- (much work)

### Memory Map - for the record
 
    0x00000 ┌──────────────────────────────────────────┐
            │ Real-Mode IVT (1 KB)                     │ ◄── DEAD (Obsolete once IDT loads)
    0x00400 ├──────────────────────────────────────────┤
            │ BIOS Data Area (BDA) (256 B)             │ ◄── Harmless legacy hardware data
    0x00500 ├──────────────────────────────────────────┤
            │ Unused Conventional RAM (~2.7 KB)        │
    0x01000 ├──────────────────────────────────────────┤
            │ kernel code & data (kernel.bin)          │ ◄── ACTIVE (54 sectors)
            │ (.text, .rodata, .data, .bss)            │
            │                                          │
    0x07C00 ├──────────────────────────────────────────┤
            │ MBR Bootloader (512 B)                   │ ◄── DEAD (Safe to overwrite)
    0x07E00 ├──────────────────────────────────────────┤
            │ E820 Memory Map Table                    │ ◄── Used once by pmm_init()
    0x08200 ├──────────────────────────────────────────┤
            │ Kernel stack    (~540 KB)                │
    0x90000 ├──────────────────────────────────────────┤
            │ EDBA                                     │
    0xA0000 ├──────────────────────────────────────────┤
            │ Video memory                             │
    0xC0000 ├──────────────────────────────────────────┤
            │ Motherboard ROM & BIOS                   │
    1MB     ├──────────────────────────────────────────┤
            │ process page directories                 │
    2MB     ├──────────────────────────────────────────┤
            │ kernel heap                              │
    4MB     ├──────────────────────────────────────────┤
            │ user process                             │
    4GB     └──────────────────────────────────────────┘ 

### Disk Map 

    0x0000  ┌──────────────────────────────────────────┐
            │ Bootloader (446 B)                       │ 
            │ Partition Table Entry (64 B)             │ 
            │ 0xaa55 (2 B)                             │
    0x0200  ├──────────────────────────────────────────┤
            │ kernel binary (sector 1 - 63)            │ 
    0x0800  ├──────────────────────────────────────────┤ 
            │ reserved                                 │
    1MB     ├──────────────────────────────────────────┤
            │ actual disk                              │ 
                                                      

### paging
