# Chapter 01 – Introduction to Operating Systems

## 1. What is an Operating System?

An **Operating System (OS)** is system software that manages hardware resources and acts as an intermediary between users, applications, and hardware.

### Components of a Computer System

```text
+--------------------------+
|          Users           |
+--------------------------+
|   Application Programs   |
+--------------------------+
|     Operating System     |
+--------------------------+
|    Computer Hardware     |
+--------------------------+
```

### Responsibilities of an OS

- CPU management
- Memory management
- Storage management
- I/O device management
- Resource allocation
- Program execution and protection

## 2. Operating System Views

### User View

- Focuses on ease of use and user experience.
- Maximizes the user's work or entertainment.

### System View

- **Resource Allocator:** Allocates CPU, memory, storage, and I/O devices efficiently.
- **Control Program:** Controls program execution and prevents improper resource usage.

## 3. Defining Operating Systems

- **Kernel:** The core component that manages hardware and system resources.
- **System Programs:** Utilities that help manage the system.
- **Middleware:** Frameworks that provide additional services to applications.
- **Application Programs:** Software that performs user-specific tasks.

## 4. Computer-System Organization

A modern computer system consists of:

- CPU
- Main memory
- Device controllers
- Device drivers
- System bus

### Device Controller vs. Device Driver

| Device Controller | Device Driver |
|---|---|
| Hardware component | Software component |
| Controls physical devices | Communicates with the controller |
| Contains registers and buffers | Provides an interface to the OS |

## 5. Interrupts

An **interrupt** is a signal that alerts the CPU to an event requiring attention.

### Interrupt Handling Process

```text
CPU executes a program
         |
         v
Interrupt occurs
         |
         v
Save current CPU state
         |
         v
Execute Interrupt Service Routine (ISR)
         |
         v
Restore CPU state
         |
         v
Resume program execution
```

### Interrupt Vector

A table containing addresses of interrupt service routines, enabling faster interrupt handling.

### Types of Interrupts

| Type | Description |
|---|---|
| Maskable | Can be temporarily disabled by the CPU. |
| Non-maskable | Cannot normally be disabled; handles critical events. |

### Interrupt Chaining

Multiple interrupt handlers are associated with a single interrupt-vector entry and checked sequentially.

### Interrupt Priority

- High-priority interrupts can preempt low-priority interrupts.
- Critical operations can defer lower-priority interrupts.

## 6. Interrupt-Driven I/O

1. Device driver initiates an I/O operation.
2. Device controller performs the operation.
3. CPU continues executing other instructions.
4. Controller generates an interrupt upon completion.
5. CPU executes the interrupt handler.
6. CPU resumes the interrupted task.

## 7. Why Study Operating Systems?

- Write efficient and secure programs.
- Understand hardware interaction.
- Improve resource utilization.
- Understand application execution.
- Develop better system-level software.

---

**Key Concepts:** Kernel, Resource Allocation, Device Controller, Device Driver, Interrupt Vector, ISR, Interrupt Chaining, Interrupt Priority.
