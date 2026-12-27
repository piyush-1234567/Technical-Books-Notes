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


## 1.2.2 Storage Structure

### Main Memory (RAM)

- CPU executes instructions loaded into main memory.
- RAM is volatile; data is lost when power is removed.
- DRAM is commonly used as main memory.

### Bootstrap Program

- First program executed when the computer starts.
- Loads the operating system into memory.
- Stored in nonvolatile memory such as EEPROM.

### Storage Units

| Unit | Size |
|---|---|
| Bit | 0 or 1 |
| Byte | 8 bits |
| Word | Architecture-dependent native data unit |
| KB | 1,024 bytes |
| MB | 1,024² bytes |
| GB | 1,024³ bytes |
| TB | 1,024⁴ bytes |
| PB | 1,024⁵ bytes |

### Memory Instructions

- **Load:** Transfers data from memory to CPU registers.
- **Store:** Transfers data from CPU registers to memory.
- **Program Counter (PC):** Holds the address of the next instruction.

### Instruction Execution Cycle

```text
Fetch → Decode → Execute → Store
```

### Secondary Storage

- Provides permanent, nonvolatile storage.
- Stores programs and data when not in use.
- Slower but larger than main memory.
- Examples: HDD, SSD and flash memory.

### Tertiary Storage

- Used for backups and long-term storage.
- Large capacity but slower access.
- Examples: Magnetic tapes and optical disks.

### Storage Hierarchy

```text
       Registers
           ↓
         Cache
           ↓
     Main Memory (RAM)
           ↓
       SSD / NVM
           ↓
          HDD
           ↓
      Optical Disk
           ↓
     Magnetic Tapes
```

- Moving upward: Faster, smaller, more expensive per byte.
- Moving downward: Slower, larger, cheaper per byte.

### Volatile vs. Nonvolatile Storage

| Volatile | Nonvolatile |
|---|---|
| Loses data without power | Retains data without power |
| Registers, cache, RAM | SSD, HDD, flash memory |

### Nonvolatile Storage (NVS)

- **Mechanical Storage:** HDD, optical disks, magnetic tapes.
- **Electrical Storage (NVM):** SSD, flash memory, FRAM, NRAM.

### Cache Memory

- High-speed storage used to reduce access time.
- Bridges the speed gap between faster and slower components.

### Key Takeaway

Storage hierarchy balances speed, capacity, cost, and volatility.

## 1.2.3 I/O Structure

- The operating system manages I/O devices to improve system reliability and performance.
- Interrupt-driven I/O is efficient for small data transfers but creates high CPU overhead for bulk transfers.

### Direct Memory Access (DMA)

- DMA transfers entire blocks of data directly between an I/O device and main memory without continuous CPU intervention.
- The CPU initializes buffers, pointers, and counters before the transfer.
- Only one interrupt is generated per block instead of per byte.
- The CPU can perform other tasks while the transfer is in progress.

### Bus and Switch Architecture

- **Bus Architecture:** Components share a common communication bus.
- **Switch Architecture:** Multiple components communicate simultaneously, reducing contention and improving DMA performance.


## 1.3 Computer-System Architecture

Computer systems are classified based on the number of general-purpose processors.

### 1.3.1 Single-Processor Systems

- Contains one general-purpose CPU with a single processing core.
- May contain special-purpose processors for devices like keyboards, disks, and graphics.
- Special-purpose processors execute limited instructions and do not run general-purpose processes.
- Their presence does not make the system a multiprocessor system.

### 1.3.2 Multiprocessor Systems

- Contains two or more processors or processing cores.
- Increases throughput and enables parallel execution.
- Processors share resources such as memory and peripheral devices.
- Speedup is less than N with N processors due to synchronization overhead and resource contention.

#### Symmetric Multiprocessing (SMP)

- Each processor performs both operating-system and user-level tasks.
- Each processor has its own registers and local cache.
- All processors share physical memory.
- Shared data structures help distribute workloads efficiently.

#### Multicore Systems

- Multiple processing cores are placed on a single chip.
- Each core typically has its own registers and L1 cache.
- Higher-level caches may be shared among cores.
- Provides faster communication and lower power consumption.
- An N-core processor appears as N CPUs to the operating system.

#### Non-Uniform Memory Access (NUMA)

- Each processor or group of processors has its own local memory.
- All processors share a single physical address space.
- Local memory access is faster than remote memory access.
- Reduces bus contention and improves scalability.
- The OS optimizes CPU scheduling and memory allocation to minimize latency.

#### Blade Servers

- Multiple independent processor boards are placed in a single chassis.
- Each blade runs its own operating system.
- A blade may itself contain multiple processors.

### Key Terminologies

| Term | Definition |
|---|---|
| CPU | Hardware responsible for executing instructions |
| Processor | Physical chip containing one or more CPUs |
| Core | Basic computational unit |
| Multicore | Multiple cores on a single chip |
| Multiprocessor | System containing multiple processors |

### Advantages of Multiprocessor Systems

- Increased throughput
- Parallel execution
- Resource sharing
- Improved performance

### Limitations

- Synchronization overhead
- Resource contention
- Load imbalance
- Memory access latency


## 1.3.3 Clustered Systems

- A clustered system consists of multiple independent computers (nodes) connected through a network.
- Nodes typically share storage and are loosely coupled.
- Its primary purpose is high availability, reliability, and improved performance.

### Types of Clustering

- **Asymmetric Clustering:** One node runs applications while another remains in hot standby, ready to take over upon failure.
- **Symmetric Clustering:** Multiple nodes run applications and monitor each other.
- **Parallel Clustering:** Multiple nodes access shared data simultaneously.

### Key Concepts

- **High Availability:** Services continue even when a node fails.
- **Graceful Degradation:** The system continues operating with reduced performance after hardware failure.
- **Fault Tolerance:** The system continues operating despite component failure.
- **Parallelization:** Dividing a task across multiple nodes and combining their results.
- **Distributed Lock Manager (DLM):** Prevents conflicting operations on shared data.
- **Storage Area Network (SAN):** Provides shared storage accessible by multiple nodes.

### Advantages

- High availability and reliability
- Increased computational power
- Fault tolerance
- Better scalability
- Automatic failover


## 1.4 Operating-System Operations

- The OS provides an environment for program execution and manages system resources.
- **Bootstrap Program:** Initializes hardware, loads the kernel into memory, and starts its execution.
- **Kernel:** Provides essential operating-system services.
- **Daemons:** Background system programs that provide services (e.g., systemd in Linux).
- **Interrupt:** Signals an event requiring CPU attention.
- **Trap (Exception):** Software-generated interrupt caused by an error or system call.
- **System Call:** A program's request for an OS service.

### Boot Process

`Power On → Bootstrap → Kernel Loading → Daemon Initialization → System Ready`

### Hadoop

- Open-source framework for distributed processing of big data.
- Supports parallel computation, scalability, and fault tolerance.

| Component | Purpose |
|---|---|
| HDFS | Distributed data storage |
| YARN | Resource management and task scheduling |
| MapReduce | Parallel data processing |

## 1.4.1 Multiprogramming and Multitasking

- **Multiprogramming:** Keeps multiple processes in memory and switches to another when one waits for I/O, improving CPU utilization.
- **Multitasking:** Switches between processes frequently to provide fast response times and interactive execution.
- **Process:** A program in execution.

### Key OS Responsibilities

- **Memory Management:** Allocates and manages memory among processes.
- **CPU Scheduling:** Selects the next process for execution.
- **Virtual Memory:** Allows programs to execute without being entirely loaded into RAM.
- **File and Storage Management:** Organizes files and manages secondary storage.
- **Protection:** Prevents unauthorized resource access.
- **Synchronization and Communication:** Coordinates concurrent processes.
- **Deadlock Handling:** Manages situations where processes wait indefinitely for each other.

## 1.4.2 Dual-Mode and Multimode Operation

- **User Mode (1):** Executes user applications with restricted privileges.
- **Kernel Mode (0):** Executes OS code with full hardware access.
- **Mode Bit:** Indicates the current execution mode.
- **Privileged Instructions:** Instructions executable only in kernel mode (I/O control, timer and interrupt management).
- **System Call:** Allows user programs to request OS services.
- **Trap:** Transfers control to the kernel when an exception or system call occurs.
- **Multimode Operation:** Supports additional privilege levels, such as protection rings and virtualization modes.

### Mode Transition

`User Mode → System Call/Interrupt/Trap → Kernel Mode → User Mode`

### System Call Execution

1. User program requests an OS service.
2. Hardware switches to kernel mode.
3. Kernel validates parameters and executes the request.
4. Control returns to user mode.

### Importance

- Protects the operating system and user processes.
- Prevents unauthorized hardware and memory access.
- Ensures safe and controlled resource management.

## 1.4.3 Timer

- A timer ensures that the OS maintains control over the CPU.
- Prevents user programs from monopolizing the CPU through infinite loops.
- The OS sets the timer before executing a user process.
- When the timer expires, an interrupt transfers control to the OS.
- Timer modification is a privileged operation.

### Linux Timers

- **HZ:** Number of timer ticks per second.
- **Jiffies:** Number of timer ticks since boot.
- Example: HZ = 250 means one tick every 4 ms.

## 1.5 Resource Management

The OS manages CPU time, memory, storage, and I/O devices.

### 1.5.1 Process Management

- **Program:** A passive entity stored on disk.
- **Process:** An active instance of a program in execution.
- **Single-threaded Process:** Has one program counter.
- **Multithreaded Process:** Each thread has its own program counter.
- Processes execute concurrently on a single core or in parallel across multiple cores.
- The OS allocates resources to processes and reclaims reusable resources upon termination.

### OS Responsibilities

- Creating and terminating processes.
- Scheduling processes and threads.
- Suspending and resuming processes.
- Providing process synchronization.
- Enabling interprocess communication (IPC).

### 1.5.3 File-System Management

- **File:** A collection of related information stored on secondary storage.
- The OS provides a logical view of storage, hiding physical device details.
- Files are organized into directories and protected through access permissions.

### OS Responsibilities

- Create and delete files and directories.
- Provide operations to manipulate files and directories.
- Map files onto physical storage.
- Manage file access permissions (read, write, append).
- Back up files on nonvolatile storage.


### 1.5.4 Mass-Storage Management

- **Secondary Storage:** HDDs and SSDs store programs and data persistently.
- **Tertiary Storage:** Tapes and optical discs are used for backups and long-term archiving.

### OS Responsibilities

- Mount and unmount storage devices.
- Manage free space and storage allocation.
- Schedule disk I/O requests.
- Partition and protect storage.
- Manage tertiary storage or delegate it to applications.

### 1.5.5 Cache Management

- **Cache:** Fast, temporary storage that reduces data access time.
- **Cache Hit:** Requested data is found in the cache.
- **Cache Miss:** Data is fetched from slower storage and copied into the cache.
- **Cache Replacement:** Determines which data to remove when the cache is full.
- **Cache Coherence:** Keeps cached copies consistent across multiple processors.
- **Replica Consistency:** Keeps copies of data synchronized across distributed systems.

### Key Points

- Hardware manages CPU caches; the OS typically manages disk-to-memory transfers.
- The compiler manages register allocation.
- Efficient caching improves system performance and reduces memory access latency.

### 1.5.6 I/O System Management

- The OS hides hardware-specific details from users.
- **Buffering:** Temporarily stores data during transfers.
- **Caching:** Stores frequently accessed data for faster retrieval.
- **Spooling:** Queues I/O jobs for later processing.
- **Device Drivers:** Enable communication with specific hardware devices.

## 1.6 Security and Protection

- **Protection:** Controls authorized access to system resources.
- **Security:** Defends the system against internal and external threats.
- **User ID (UID):** Uniquely identifies a user.
- **Group ID (GID):** Identifies a group of users for permission management.
- **Privilege Escalation:** Grants additional permissions when required (e.g., UNIX `setuid`).

### Protection Mechanisms

- Memory isolation
- CPU timer
- File access permissions
- Restricted hardware access
## 1.7 Virtualization

- **Virtualization:** Abstracts physical hardware into multiple independent virtual machines (VMs).
- Each VM runs its own operating system and applications.
- **Host OS:** Operating system managing the physical computer.
- **Guest OS:** Operating system running inside a VM.
- **VMM (Hypervisor):** Manages VMs, allocates resources, and isolates guests.

### Virtualization vs Emulation

| Virtualization | Emulation |
|---|---|
| Uses the same CPU architecture | Can simulate a different CPU architecture |
| Near-native performance | Generally slower |
| Example: VMware | Example: Rosetta |

### Advantages

- Runs multiple operating systems simultaneously.
- Improves hardware utilization.
- Provides isolation between VMs.
- Simplifies development and testing.
- Reduces infrastructure costs.

### Applications

- Cloud computing
- Data centers
- OS testing
- Running different operating systems on one machine
## 1.9 Kernel Data Structures

- Data structures are used extensively in operating-system implementation.
- They organize and manage kernel data efficiently.

### Singly Linked List
- Each node contains data and a pointer to the next node.
- The last node points to `NULL`.

`Data → Data → Data → NULL`

## 1.9.1 Lists, Stacks, and Queues

### Lists
- **Array:** Direct access in O(1).
- **Linked List:** Sequential access in O(n); supports easy insertion and deletion.
- **Singly Linked List:** Points to the next node.
- **Doubly Linked List:** Points to both previous and next nodes.
- **Circular Linked List:** Last node points to the first node.

### Stack (LIFO)
- Last In, First Out.
- **Push:** Insert an element.
- **Pop:** Remove the top element.
- **OS Use:** Function calls, local variables, and return addresses.

### Queue (FIFO)
- First In, First Out.
- **Enqueue:** Insert an element.
- **Dequeue:** Remove the front element.
- **OS Use:** CPU scheduling and printer queues.
## 1.9.2 Trees

- **Tree:** Organizes data hierarchically through parent–child relationships.
- **Binary Tree:** Each node has at most two children.
- **Binary Search Tree (BST):** Left subtree values ≤ root ≤ right subtree values.
- **Search complexity:** O(n) worst case; O(log n) for balanced BSTs.
- **OS Use:** Linux uses red-black trees for CPU scheduling.

## 1.9.3 Hash Functions and Maps

- **Hash Function:** Converts a key into a numeric table index.
- **Hash Map:** Stores key-value pairs using hashing.
- **Average lookup:** O(1).
- **Hash Collision:** Different keys produce the same index.
- **Collision Handling:** Store colliding elements in a linked list.

## 1.9.4 Bitmaps

- **Bitmap:** A sequence of bits representing the status of resources.
- **0:** Available resource; **1:** Unavailable resource (or vice versa).
- **Advantage:** Space-efficient, using only one bit per resource.
- **OS Use:** Tracks free and allocated disk blocks.

### Linux Kernel Data Structures

- **Linked List:** `linux/list.h`
- **Queue (kfifo):** `kernel/kfifo.c`
- **Red-Black Tree:** `linux/rbtree.h`

## 1.10 Computing Environments

- Operating systems manage resources across different computing environments.

### 1.10.1 Traditional Computing

- **Traditional Computing:** Desktops, laptops, servers, and network-connected devices.
- **Thin Clients:** Lightweight systems relying on remote servers for computing.
- **Batch Systems:** Execute predefined jobs without user interaction.
- **Interactive Systems:** Allow direct user interaction.
- **Time-Sharing:** CPU scheduling divides processing time among multiple processes.
- **Firewalls:** Control network traffic to protect systems.
- Modern systems use time-sharing to execute multiple applications concurrently.

## 1.10.2 Mobile Computing

- **Mobile Computing:** Computing using portable, lightweight devices like smartphones and tablets.
- **Sensors:** GPS, accelerometers, and gyroscopes enable navigation, motion detection, and augmented reality.
- **Connectivity:** Wi-Fi and cellular networks provide online access.
- **Limitations:** Lower processing power, memory, storage, and battery capacity compared to PCs.
- **Operating Systems:** Android and iOS.

## 1.10.3 Client–Server Computing

- **Client:** Sends requests to a server over a network.
- **Server:** Processes requests and returns results.

### Types of Servers
- **Compute Server:** Performs requested operations (e.g., database queries).
- **File Server:** Allows clients to create, read, update, and delete files.

**Workflow:** Client → Request → Server → Response → Client

## 1.10.4 Peer-to-Peer Computing

- **P2P:** Each peer can act as both a client and a server.
- **Advantage:** Distributes workload and reduces server bottlenecks.
- **Centralized Discovery:** A central server maintains a service index (e.g., Napster).
- **Decentralized Discovery:** Peers discover services through network requests (e.g., Gnutella).
- **Hybrid P2P:** Combines centralized and decentralized communication (e.g., Skype).

## 1.10.5 Cloud Computing

- **Cloud Computing:** Delivers computing, storage, and applications over the internet on a pay-per-use basis.
- **Virtualization:** A key technology underlying cloud computing.

### Cloud Deployment Models
- **Public Cloud:** Available to general customers.
- **Private Cloud:** Dedicated to a single organization.
- **Hybrid Cloud:** Combines public and private clouds.

### Cloud Service Models
- **SaaS:** Ready-to-use software over the internet.
- **PaaS:** Platform for developing and deploying applications.
- **IaaS:** Virtual servers, storage, and infrastructure.

### Cloud Management
- Manages virtual machines and allocates resources.
- Uses firewalls and load balancers to protect and distribute traffic.
## 1.10.6 Real-Time Embedded Systems

- **Embedded Systems:** Dedicated computers designed for specific tasks, often with limited user interfaces.
- **Real-Time Systems:** Must produce correct results within fixed deadlines.
- **RTOS:** Manages time-critical tasks to meet deadlines.
- **Implementation:** Embedded systems may use a general-purpose OS, a specialized OS, or no OS.
- **Examples:** Industrial robots, medical imaging systems, and automobile engine controllers.

## 1.11 Free and Open-Source Operating Systems

- **Free Software:** Allows users to use, modify, and redistribute software freely.
- **Open-Source Software:** Source code is available, but licensing freedoms may vary.
- **Proprietary Software:** Source code is closed and controlled by its owner.
- **GNU/Linux:** Popular open-source operating system.
- **Windows:** Proprietary, closed-source OS.
- **macOS:** Hybrid OS with an open-source Darwin kernel and proprietary components.

### Advantages of Open-Source OS
- Easier to study, modify, compile, and test.
- Community-driven development and debugging.
- Faster identification and fixing of bugs.
- Greater transparency and potential security improvements.
- Companies can generate revenue through support services and hardware.

## 1.11.1 History

- **1950s:** Software was distributed with source code for sharing and modification.
- **1970s:** User groups exchanged source code, while companies began restricting access.
- **1980s:** Proprietary software became the norm.
- Companies distributed only binaries to protect their code and generate revenue.


## 1.11.2 Free Operating Systems

- **GNU (1984):** Richard Stallman's free UNIX-compatible OS.
- **Free Software:** Freedom of use, not necessarily zero cost.
- **Four Freedoms:** Run, study, modify, and redistribute software.
- **FSF (1985):** Promotes free software development.
- **Copyleft:** Ensures redistributed software preserves the original freedoms.
- **GPL:** Requires corresponding source code availability and preserves licensing freedoms in redistributed versions.

## 1.11.3 GNU/Linux

- **1991:** Linus Torvalds released the Linux kernel.
- **1992:** Linux was released under the GPL, becoming free software.
- **GNU/Linux:** Combination of the Linux kernel and GNU tools.
- **Distributions:** Ubuntu, Debian, Fedora, Red Hat, SUSE, and Slackware.
- **Distributions** differ in applications, hardware support, and purpose.
- **Live OS:** Runs without installation using external media.
- Linux can also run inside virtual machines using VirtualBox or QEMU.
## 1.11.4 BSD UNIX
- **1978:** Developed from AT&T UNIX at Berkeley.
- **1994:** 4.4BSD-lite released as open source.
- Distributions: FreeBSD, NetBSD, OpenBSD, DragonFlyBSD.
- Version control systems (Git, SVN) track changes and file history.
- macOS includes the open-source Darwin kernel.

## 1.11.5 Solaris
- Commercial UNIX-based OS developed by Sun Microsystems.
- **2005:** OpenSolaris was released.
- **Illumos:** Extended the OpenSolaris codebase.

## 1.11.6 Open-Source Systems as Learning Tools
- Helps students understand, modify, and test OS source code.
- Encourages debugging and collaborative development.
- Virtualization allows testing different operating systems without dedicated hardware.
- Promotes innovation and knowledge sharing.

## 1.12 Chapter Summary
- **OS:** Manages hardware and provides an execution environment.
- **Interrupt:** Signals the CPU that an event requires attention.
- **Memory:** Manages allocation and deallocation of RAM.
- **Storage Hierarchy:** Organizes storage by speed and cost.
- **Multiprogramming:** Keeps multiple jobs in memory.
- **Multitasking:** Rapidly switches between processes.
- **Modes:** User mode and kernel mode.
- **Process Management:** Handles process creation, synchronization, and communication.
- **File Management:** Organizes files, directories, and storage.
- **Protection:** Controls access to system resources.
- **Virtualization:** Creates multiple execution environments on one machine.
- **Data Structures:** Lists, stacks, queues, trees, and maps.
- **Computing Environments:** Traditional, mobile, client-server, P2P, cloud, and embedded.
