# PurusOS — Architecture

PurusOS is structured into several layers that separate the
architecture-independent kernel from CPU and microcontroller-specific code.

The main components are:

```text
┌──────────────────────────────┐
│            app/              │
│       Application Layer      │
│                              │
│  main.c   rtos_config.h      │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│           kernel/            │
│        Kernel Layer          │
│                              │
│  Scheduler                   │
│  Tasks                       │
│  Memory / Allocator          │
│  Fault handling              │
│  Kernel interface            │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│            arch/             │
│      Architecture Layer      │
│                              │
│  CPU-specific functionality  │
│  Context switching            │
│  Exception handling           │
│  Architecture mechanisms     │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│            soc/              │
│        SoC / MCU Layer       │
│                              │
│  Startup code                │
│  Linker scripts              │
│  MCU-specific definitions   │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│          Hardware            │
│        STM32F411             │
└──────────────────────────────┘
```

## Application Layer

The `app/` directory contains the application running on top of PurusOS.

Currently it contains:

```text
app/
├── main.c
└── rtos_config.h
```

`main.c` contains the application entry point and application-level code.

`rtos_config.h` contains configuration parameters used to configure the
operating system for a particular application.

The application layer should not need to contain architecture-specific
implementation details.

## Kernel Layer

The `kernel/` directory contains the core implementation of PurusOS.

The kernel is intended to be architecture-independent wherever practical.

```text
kernel/
├── include/
│   ├── allocator.h
│   ├── fault_code.h
│   ├── kernel_interface.h
│   ├── PurusOS.h
│   ├── scheduler.h
│   └── task.h
│
└── src/
    ├── allocator.c
    ├── kernel_interface.c
    ├── PurusOS.c
    ├── scheduler.c
    └── task.c
```

The major kernel components are:

### Task Management

`task.c` and `task.h` contain task-related functionality and data
structures.

Tasks represent independently schedulable units of execution managed by
PurusOS.

### Scheduler

`scheduler.c` and `scheduler.h` implement the kernel scheduler.

The scheduler is responsible for determining which task should execute.

### Memory Management

`allocator.c` and `allocator.h` provide the kernel's memory allocation
functionality.

### Fault Handling

`fault_code.h` contains definitions related to kernel and processor fault
conditions.

Architecture-specific fault handling is implemented outside of the kernel
core.

### Kernel Interface

`kernel_interface.c` and `kernel_interface.h` provide the interface between
the architecture-independent kernel and architecture-specific
implementation.

This allows the kernel to request operations that depend on the underlying
processor without directly implementing those mechanisms inside the kernel
itself.

## Architecture Layer

The `arch/` directory contains CPU architecture-specific functionality.

The current implementation targets ARM Cortex-M.

The architecture layer currently contains:

```text
arch/
└── arm/
    └── cortex-m4/
        ├── core.c
        ├── core.h
        └── core_asm.S
```

The architecture layer exists separately from the SoC layer because CPU
architecture mechanisms and microcontroller-specific functionality are not
necessarily the same thing.

For example, functionality such as processor context management and
exception mechanisms belongs to the Cortex-M architecture, while peripheral
and device-specific initialization belongs to the SoC layer.

### `core.c` / `core.h`

These files contain the C portion of the Cortex-M architecture support.

### `core_asm.S`

Architecture-specific assembly is used where direct access to processor
state and mechanisms is required.

This includes low-level operations that cannot be expressed conveniently or
reliably in portable C.

## SoC Layer

The `soc/` directory contains microcontroller-specific implementation.

The current target is the STM32F411.

```text
soc/
└── stm32/
    └── f411/
        ├── startup.S
        └── linker/
            ├── xc.ld
            └── xe.ld
```

### Startup Code

`startup.S` contains the initial code executed when the microcontroller
starts.

It is responsible for establishing the initial execution environment before
control is transferred to the C runtime and application.

### Linker Scripts

The linker scripts define how the resulting firmware image is laid out in
the STM32F411 memory map.

Separate linker scripts are currently provided for the project's different
build configurations.

## Separation of Responsibilities

The separation between `kernel`, `arch`, and `soc` is intentional.

The kernel should contain the operating-system logic itself, while the
architecture layer provides CPU-specific mechanisms and the SoC layer
provides microcontroller-specific integration.

This allows the same kernel concepts to potentially be reused on different
ARM Cortex-M processors without placing MCU-specific implementation directly
inside the kernel.

Conceptually:

```text
                PurusOS Kernel
                      │
                      │
              Kernel Interface
                      │
              ┌───────┴───────┐
              │               │
        Architecture          ...
         ARM Cortex-M
              │
              ▼
        SoC / MCU Support
              │
              ▼
          STM32F411
```

## Current Platform

The current development platform is the **STM32F411CEU6**, based on an
ARM Cortex-M4 processor.

The architecture and SoC layers are currently specialized for this target.

As the project develops, additional architecture or SoC implementations can
be added without requiring the architecture-independent kernel to be
rewritten.
