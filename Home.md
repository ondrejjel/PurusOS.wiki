# PurusOS — Introduction

## Overview

PurusOS is a small real-time cooperative operating system developed from scratch
for ARM® microcontrollers.

The project is primarily intended as a learning and experimentation platform
for low-level embedded systems, operating-system design, and ARM Cortex-M
microcontrollers.

PurusOS is written primarily in C with architecture-specific code written in
ARM assembly.

## Goals

The main goals of PurusOS are:

* understand how a real-time operating system works internally
* implement the core kernel without relying on an existing RTOS
* understand task scheduling and context switching at a low level
* work directly with ARM Cortex-M processor mechanisms
* develop a clear separation between architecture-independent kernel code
  and architecture-specific code
* provide a foundation for experimenting with embedded operating-system
  concepts

The project intentionally avoids hiding important mechanisms behind existing
RTOS abstractions.

## Current Status

The kernel implementation is complete enough to begin hardware-specific
porting and testing.

Current development is focused on the ARM Cortex-M port, including:

* startup code
* exception and interrupt handling
* task context switching
* stack initialization
* timer/tick handling
* integration with the scheduler

Hardware-specific functionality is currently being developed and tested on
STM32 microcontrollers.

## Architecture

PurusOS is divided into two major parts:

```text
                    ┌─────────────────────────┐
                    │       Application       │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │       PurusOS API       │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │          Kernel         │
                    │                         │
                    │  Scheduler              │
                    │  Tasks                  │
                    │  Synchronization        │
                    │  Timers                 │
                    │  Kernel primitives      │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │    Kernel Interface     │
                    │                         │
                    │  ARM Cortex-M           │
                    │  Context switching      │
                    │  Interrupt handling     │
                    │  Startup code           │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │         Hardware        │
                    │     STM32 / Cortex-M    │
                    └─────────────────────────┘
```

The kernel is intended to remain as architecture-independent as practical,
while processor-specific functionality is isolated in the architecture port.

## Design Philosophy

PurusOS is developed with an emphasis on understanding the underlying
mechanisms rather than simply reproducing the API of an existing RTOS.

Important parts of the system are implemented explicitly, including:

* task management
* scheduling
* stack management
* context switching
* interrupt interaction
* synchronization primitives
* system timing

The implementation is kept intentionally small so that the relationship
between the kernel and the underlying processor remains visible.

## Why PurusOS?

Existing RTOS implementations such as FreeRTOS provide mature and highly
useful solutions for production systems. PurusOS is not intended to compete
with them.

Instead, the purpose of the project is to understand the mechanisms that make
an RTOS work.

Building these components directly provides practical experience with:

* CPU exception mechanisms
* register state and processor context
* stack frames
* interrupt priorities
* concurrency
* scheduling
* memory management
* embedded system constraints

## Documentation

The documentation is organized into several areas:

* Introduction — project overview and design goals
* [Architecture](https://github.com/ondrejjel/PurusOS/wiki/Architecture) — kernel and hardware architecture
* Kernel Interface — close-up on the kernel–architecture relationship
* Scheduler — scheduling implementation and behavior
* Tasks — task lifecycle and task control structures
* Context Switching — processor context and switching mechanism
* Synchronization — synchronization primitives and concurrency
* Memory — memory management and stack handling
* ARM Cortex-M Port — architecture-specific implementation
* Build System — building and running PurusOS
* Testing — testing methodology and results
* Development Notes — implementation notes and lessons learned

## Project Status

PurusOS is an experimental and educational operating-system project.

The implementation is under active development and APIs, internal structures,
and architecture may change as the project evolves.

