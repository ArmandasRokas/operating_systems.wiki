[TOC]

- [Operating system structure](#operating-system-structure)
- [1. What are processes?](#1-what-are-processes-)
  * [a) What are the different process states? (s.146)](#a--what-are-the-different-process-states---s146-)
  * [b) Explain a bit about process control in Linux.](#b--explain-a-bit-about-process-control-in-linux)
- [2.What are threads? (30:00)](#2what-are-threads---30-00-)
  * [a) Name different types of implementations of threads and discuss their respective characteristics (s. 183)](#a--name-different-types-of-implementations-of-threads-and-discuss-their-respective-characteristics--s-183-)
  * [b) How do they differ from processes?](#b--how-do-they-differ-from-processes-)
  * [c)  Give examples of when to use processes over threads.](#c---give-examples-of-when-to-use-processes-over-threads)
- [3. Define Mutual Exclusion](#3-define-mutual-exclusion)
  * [a. What is Peterson’s Algorithm achieve and how?](#a-what-is-peterson-s-algorithm-achieve-and-how-)
  * [b. Explain difference between semaphores and monitor. [^monsem] (s.258)](#b-explain-difference-between-semaphores-and-monitor---monsem---s258-)
  * [c. What is Readers/writers problem?](#c-what-is-readers-writers-problem-)
- [4. What are deadlocks and how can they occur?](#4-what-are-deadlocks-and-how-can-they-occur-)
  * [a. How can you resolve deadlocks? Discuss various techniques.](#a-how-can-you-resolve-deadlocks--discuss-various-techniques)
  * [b. How does concurrency work in Linux?](#b-how-does-concurrency-work-in-linux-)
  * [c. Explain Dinning Philosophers problem.](#c-explain-dinning-philosophers-problem)
- [5. What are the different types of processor scheduling](#5-what-are-the-different-types-of-processor-scheduling)
  * [a. Compare the difference scheduling algorithms (page 436)](#a-compare-the-difference-scheduling-algorithms--page-436-)
  * [b. How does scheduling works in Linux](#b-how-does-scheduling-works-in-linux)
- [6. Explain the different techniques of memory management, for example fixed partition, dynamic partitioning, paging, segmentation (s 346)](#6-explain-the-different-techniques-of-memory-management--for-example-fixed-partition--dynamic-partitioning--paging--segmentation--s-346-)
  * [a. Explain different placement algorithms and explain which one works best](#a-explain-different-placement-algorithms-and-explain-which-one-works-best)
- [7. How does virtual memory work](#7-how-does-virtual-memory-work)
  * [Compare different page replacement algorithms](#compare-different-page-replacement-algorithms)
  * [a. What is a translation look aside buffer (TLB) and what are its applications](#a-what-is-a-translation-look-aside-buffer--tlb--and-what-are-its-applications)
  * [b. How does combined paging and segmentation work](#b-how-does-combined-paging-and-segmentation-work)
- [8. What are the different disk scheduling policies](#8-what-are-the-different-disk-scheduling-policies)
  * [a. Compare different levels of RAID](#a-compare-different-levels-of-raid)
    + [Striping, mirroring, parity and spanning(not part of RAID)](#striping--mirroring--parity-and-spanning-not-part-of-raid-)
    + [RAID 0 (Block Striping, No Mirroring, No Parity)](#raid-0--block-striping--no-mirroring--no-parity-)
    + [RAID 1 (No Striping, Mirroring, No Parity)](#raid-1--no-striping--mirroring--no-parity-)
    + [RAID 2 (Bit Striping, No Mirroring, No Parity)](#raid-2--bit-striping--no-mirroring--no-parity-)
    + [RAID 3 (Byte Striping, No Mirroring, Dedicated Parity)](#raid-3--byte-striping--no-mirroring--dedicated-parity-)
    + [RAID 4 (Block Striping, No Mirroring, Dedicated Parity)](#raid-4--block-striping--no-mirroring--dedicated-parity-)
    + [RAID 5 (Block Striping, No Mirroring, Distributed Parity)](#raid-5--block-striping--no-mirroring--distributed-parity-)
    + [RAID 6 (Block Striping, No mirroring, Distributed Parity)](#raid-6--block-striping--no-mirroring--distributed-parity-)
- [9. What are common file organizations](#9-what-are-common-file-organizations)
  * [a. Discuss various file allocation methods](#a-discuss-various-file-allocation-methods)
  * [b. What are access rights, explain methods to achieve access control.](#b-what-are-access-rights--explain-methods-to-achieve-access-control)
  * [c. What are inodes? [^inode][^inodejavapoint]](#c-what-are-inodes----inode---inodejavapoint-)
- [10. What is Virtualization?](#10-what-is-virtualization-)
  * [a. Discuss hypervisor type1 vs hypervisor type 2 vs Containerization](#a-discuss-hypervisor-type1-vs-hypervisor-type-2-vs-containerization)


## Operating system structure
![os_structure](pics/os_structure.PNG)

- The kernel; is the protected part of the OS that runs in kernel mode, protecting the critical  OS data structures and devices registers from user programs.
- everything in the kernel runs as one process

## 1. What are processes?

- A process is an active program i.e. a program that is under execution. It is more than the program code as it includes the **program counter, process stack, registers, program code** etc. Compared to this, the **program code is only the text section**.
- **Process** is instance of a program
- Steps of process
  - need
  - environment
  - execution
  - termination
- Childs will be terminated when a parent is terminated
- identified by its process ID (**PID**)
- **Type of processes in Linux**[^linuxprocess]:
  - **Foreground processes** (interactive processes) -  initialized and controlled through a terminal session. In other words, there has to be a user connected to the system to start such processes
  - **Background processes** - are processes not connected to a terminal; they don’t expect any user input.
- Processes can further be categorized into:
  - **Parent processes** – these are processes that create other processes during run-time.
  - **Child processes** – these processes are created by other processes during run-time.
- **init** process is the mother (parent) of all processes on the system, it’s the first program that is executed when the [Linux system boots up](https://www.tecmint.com/linux-boot-process/); it manages all other processes on the system.
- **IPC** -  the mechanisms an operating system provides to allow the processes to manage shared data. Methods[^ipc]

```c
#include <stdio.h>
#include <stdlib.h>									

int calls; 					// DATA

void fact(int a, int *b){								
    calls++;
    if(a == 1) return;
    *b = *b *a;
    fact(a-1,b); 			// STACK 
}

int main(){  
    int n, *m; 				// STACK
    scanf("%d", &n);
    m = malloc(sizeof(int)); // HEAP
    *m = 1;
    fact(n,m);
    printf("Factorial(%d) is %d\n", n, *m);
    free(m);
}
```

<img src="pics/process.PNG" alt="process" style="zoom:50%;" />

- **Process in memory**
  
  - **Stack**:
    - temporary data such as local variables, such as `int n` and information about function invocation
  - **Heap**
    - Dynamically allocated memory using `malloc` 
  - **Data**
    - Global data
  - **Text**
    - instructions from `main()`
  - Also includes the current activity represented by the value of the **Program counter**
  
- **Attributes or Characteristics of a Process**

  - Every process has its own <u>program control block(PCB)</u>, i.e. each process will have a unique PCB. Attributes of PCB

    - **Process Id**
    - **Process state**
    - **CPU registers** - like the program counter(CPU registers must be saved and restored when a process is swapped in and out of CPU)
    - **I/O status information**: for example, devices allocated to the process, open files etc.
    - **CPU scheduling information**: For example, priority

    



### a) What are the different process states? (s.146)

1. **Running**: The process that is currently being executed. With single processor, at most, one process at a time can be in this state.
2. **Ready** : The process is in <u>main memory</u> and <u>available for execution</u>
3. **Block**: The process is in <u>main memory</u> and <u>awaiting an event</u>
4. **Blocked/Suspend**: The process is in <u>secondary memory</u> and <u>awaiting an event</u>
5. **Ready/Suspend**: The process is in <u>secondary memory</u> but is <u>available for execution as soon as it is loaded into main memory</u>
6. **Zombie** Process no longer exists, but it leaves a record for its parent process to collect. Every process enters zombie process. Zombie processes don't use up any system resources

- **Waiting** *means the as blocked*

![process_state](pics/process_states.PNG)

### b) Explain a bit about process control in Linux.

==What do mean here exactly? Is it e.g. fork() or more like command in linux like kill, bg, fg and so on?==



- **Process creation** with **fork()**. A new process is normally created when an existing process makes an exact copy of itself in memory. The child process will have the same environment as its parent, but only the process ID number is different. All of this work is accomplished in kernel mode in the parent process:
  
  1. allocates a slot in the **process table** for the new process.
  2.  assigns a **unique process ID** to the child process.
  3. makes a **copy of the process image of the parent,** with the exception of any
     shared memory
  4. **increments counters for any files** owned by the parent, to reflect that an
     additional process now also owns those files.
  5. assigns the **child process to the Ready to Run** state.
  6. returns the ID number of the child to the parent process, and a 0 value to
     the child process.
  
- **top**:
   - PR is a real **priority** of a process at the moment inside of the kernel **and** NI is just a hint for the kernel what the **priority** the process should have.
   - VIRT – virtual memory size, RES – resident memory size, SHR – shared memory size
   - S – process status (which could be one of the following: D (uninteruptible sleep), R (running), S (sleeping), T (traced or stopped) or Z (zombie)
   - %CPU – the share of cpu time used by the process since last update
   - %MEM – share of physical memory used
   - TIME+ – total cpu time used by the task in hundredths of a second
   - COMMAND – command name or command line (name + options)
   
- **Changing Linux Process Priority**
  
  - `NI` shows priority. `renice +8 PID`
  
- **Signal**[^signals] 
  - a mechanism for one-way asynchronous notifications.
  - may be sent from the kernel to a process, from a process to another process, or from a process to itself. 
  - `kill -l` list all signals
  - E.g. `kill -STOP PID` to suspend and `kill -CONT PID` to continue
  - alert a process to some event, such as a segmentation fault, or the user pressing Ctrl-C.
  - With the exception of **SIGKILL** and **SIGSTOP** which always terminates the process or stops the process, respectively, processes may control what happens when they receive a signal. **Ignored signals**, **Handled signals**
  
- Other commands:

   - ```
      bg - put suspended process into background
      fg - bring process into foreground
      jobs - list processes
      User can run a job in the background by adding a “&” symbol at the end of the command
      ```

## 2.What are threads? (30:00)

- Thread is a single sequence stream within a process. Threads have same properties as of the process so they are called as light weight processes.
- executing in parallel
- **Thread states**:
  - Running, ready, blocked
- Every process has at least one a thread
- Every thread has a pointer to PCB.
- How do you release control for a thread
  - internally -- threads  give up 
  - externally - hardware interrupt



### a) Name different types of implementations of threads and discuss their respective characteristics (s. 183)

- **User-level threads**
  - a process that keeps track of the thread using the Thread table
  - all of the work of thread management is done by the application and the kernel is not aware of the existence of threads
  - `pthreads` is user level threads
  - **Advantages**[^geeksthread]:
    - Can be implemented on an OS that doesn’t support multithreading
    - Simple to create since no intervention of kernel.
    - is fast, because it does not to switch to kernel mode
  - **Disadvantages**:
    - No or less co-ordination among the threads and Kernel.
    - If one thread causes a page fault, the entire process blocks
- **Kernel-level threads**
  -  Thread Table (TCB) as well as the Process Table (PCB)
  - all of the work of thread management is done by the kernel(**scheduled by kernel**). There is **no thread management code in the application level,** instead of thread table in each process, the kernel itself has thread table (a master one) that keeps track of all the threads in the system. **Windows** is an example of this approach.  
  - **Advantages**:
    - Since kernel has full knowledge about the threads in the system, scheduler may decide to give more time to processes having large number of threads.
  - **Disadvantages**:
    - Slow and inefficient.

### b) How do they differ from processes?

| Comparison Basis                                  | Process                                                      | Thread                                                       |
| ------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Definition                                        | A process is a program under execution i.e an active program. | A thread is a lightweight process that can be managed independently by a scheduler. |
| Blocked                                           | If a process gets blocked, remaining processes can continue execution. | If a <u>user level</u> thread gets blocked, all of its peer threads also get blocked. |
| Dependency                                        | Individual processes are independent of each other.          | Threads are parts of a process and so are dependent.         |
| Treatment by OS                                   | All the different processes are treated **separately** by the operating system. | All <u>user level</u> peer threads are treated as **a single task** by the operating system. |
| Time for creation/ termination/ context switching | more time                                                    | less time                                                    |
| Resource Consumption                              | Processes require more resources than threads.               | Threads generally need less resources than processes.        |
| Joining                                           | `wait()`                                                     | `join()`                                                     |
| Synchronization                                   | -                                                            | difficult                                                    |
| Lifetime                                          | Cannot exist alone                                           | If process dies so does all this threads                     |

```
Per process items             | Per thread items
------------------------------|-----------------
Address space                 | Program counter
Global variables              | Registers
Open files                    | Stack (function variables)
Child processes               | State
Code						  |
Heap						  |
Signals and signal handlers   |
```

![threads](pics/multithreaded.PNG)

### c)  Give examples of when to use processes over threads.

Google Chrome, however, chose to create a process-per-tab. That consumes more resources, however offers isolation between the tabs. If a web page triggers a bug in a tab, or if a plugin crashes a tab, the other tabs are not affected. [^chrome]

## 3. Define Mutual Exclusion 

- **Mutual exclusion** is a property of concurrency control for preventing <u>race conditions</u> in <u>critical section</u>.
- Mutual exclusion is a <u>condition</u> in which there is a set of <u>concurrent processes</u>, only one of which is able to <u>access a given resource or perform a given function at a time.</u> Mutual exclusion techniques can be used to resolve conflicts, such as competition for resources, and to synchronize processes so they can cooperate.

### a. What is Peterson’s Algorithm achieve and how?

- Peterson’s Algorithm provides a simple, elegant solution to a mutual exclusion problem for two processes.

```c
boolean flag [2]; 
int turn; // turn resolves simultaneity conflicts, because both can set flag to true, but one only can set turn to show that I have to wait
void P0()
{
	while (true) {
		flag [0] = true; 
		turn = 1;
		while (flag [1] && turn == 1) /* do nothing */;
		/* critical section */;
		flag [0] = false;
		/* remainder */;
	}
}
void P1()
{
	while (true) {
		flag [1] = true;
		turn = 0;
		while (flag [0] && turn == 0) /* do nothing */;
		/* critical section */;
		flag [1] = false;
		/* remainder */
	}
}
void main()
{
	flag [0] = false;
	flag [1] = false;
	parbegin (P0, P1);
}
```



### b. Explain difference between semaphores and monitor. [^monsem] (s.258)

| BASIS FOR COMPARISON |                          SEMAPHORE                           |                           MONITOR                            |
| :------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
|        Basic         |         Semaphores is an <u>integer variable</u> S.          |           Monitor is an <u>abstract data type</u>.           |
|        Action        | The value of Semaphore S <u>indicates the number of shared resources available</u> in the system | The Monitor type <u>contains shared variables and the set of procedures</u> that operate on the shared variable. |
|        Access        | When any <u>process access the shared resources it perform wait() operation on S</u> and <u>when it releases the shared resources it performs signal()</u> operation on S. | When any process wants to access the shared variables in the monitor, it <u>needs to access it through the procedures</u>. |
|  Condition variable  |         Semaphore does not have condition variables.         |               Monitor has condition variables.               |

**In General** differences:

- Semaphore and Monitor both allow processes to access the shared resources in mutual exclusion. Both are the process synchronization tool. 
- basically semaphores is just a counter, but monitor is object with some procedures  and shared variables that is synchronized. 
- If you calling `singal()` in semaphore it will modify semaphore. On the other hand if you call `notify()` on monitor and if there is not threads sleeping, so nothing will going to happen. So Monitors does not have any history
- `wait()` and `signal()` work differently! refer to code examples. 


A **Monitor** 

- Monitor is a class with some shared data and  methods  working on these data designed to be accessed from multiple threads. class with provided synchronization. 
  - only one thread may execute a given monitors method at a time
  - monitors require all data to be private 
- do not need to manage **lock** be ourselves. Monitor do this for us.
- **Condition variable**:
  - releasing the lock, but still remaining in the critical section
  - queue of threads waiting for something inside a critical section
  - `wait(Lock lock)`: atomic(release lock, go to sleep) 
  - `signal()`: wake up waiting thread, if one exists
  - `broadcast()`: wake up all waiting threads
  - associated with locks
- **A monitor is like a public toilet. Only one person can enter at a time. They lock the door to prevent anyone else coming in, do their stuff, and then unlock it when they leave.**

```java
// turn java class into a monitor
class Queue{
    private ....; // queue data
    public void synchronized add(Object item){
        // put item on queue
        notify(); // java method for signal()
    }
    public Object synchronized remove(){
        while(queue is empty){
            wait(); // give up lock and go to sleep
        }
        // remove item
        return item;
        
    }
}
 // Synchronized just means take a lock when you going there and release when you done. We say that we want to have mutual exclusion on these
// In C++ you should manage mutual exclusion by yourself
```



A **Semaphore**. 

- A semaphore essentially is just a counter.  Can call multiple times because it is just a integer
- We can use semaphores for to **lock** but not necessary. Mutual exclusion with semaphore just initial value should be set 1. 
- Another thing you can do with semaphores you can do is **scheduling constrains**, because you have more control over it. Initialize with -1 and call `signal()` from some processes.
- useful when multiple units of recourses is available. You giving value when you initialize semaphore. It means how many processes can you resource. Multicore system. 4cores execute 4 processes at the same time, no more than 4. 
- **Disadvantages**:
  - no clear connection between the semaphore and the data to which the semaphore controls access
  - access to semaphore can come from anywhere in a program
  - as mantion they serve multiple purposes
  - there is no control or guarantee of proper usage
- **A semaphore is like a bike hire place. They have a certain number of bikes. If you try and hire a bike and they have one free then you can take it, otherwise you must wait. When someone returns their bike then someone else can take it. If you have a bike then you can give it to someone else to return --- the bike hire place doesn't care who returns it, as long as they get their bike back.**




```c
struct semaphore {
	int count; // negative  value equals to the number of processes waiting to be unblocked
	queueType queue;
};
void semWait(semaphore s)
{
	s.count--;
	if (s.count < 0) {
		/* place this process in s.queue */;
		/* block this process */;
	}
}
void semSignal(semaphore s)
{
	s.count++;
	if (s.count<= 0) { // if something in the queue
		/* remove a process P from s.queue */;
		/* place process P on ready list */;
	}
}

/* program mutual exclusion using semaphores */
const int n = /* number of processes */;
semaphore s = 1;
void P(int i)
{
	while (true) {
	semWait(s);
	/* critical section */;
	semSignal(s); // executes the next waiting block in the queue
	/* remainder */;
	}
}
void main()
{
	parbegin (P(1), P(2), . . . , P(n));
}
```


```c
/* A Solution to the Bounded-Buffer Producer/Consumer Problem Using Semaphores */
/* audio/video player ,web server */
const int sizeofbuffer = /* buffer size */;
semaphore s = 1, n = 0, e = sizeofbuffer;
void producer()
{
	while (true) {
		produce();
		semWait(e);
		semWait(s);
		append();
		semSignal(s);
		semSignal(n);
	}
}
void consumer()
{
	while (true) {
		semWait(n);
		semWait(s);
		take();
		semSignal(s);
		semSignal(e);
		consume();
	}
}
void main()
{
	parbegin (producer, consumer);
}
```



```c
/* A Solution to the Bounded-Buffer Producer/Consumer Problem Using a Monitor*/

void producer()
{
	char x;
	while (true) {
		produce(x);
		append(x);
	}
}
void consumer()
{
	char x;
	while (true) {
		take(x);
		consume(x);
	}
}
void main()
{
	parbegin (producer, consumer);
}
```



### c. What is Readers/writers problem?

- Definition
  - a **data area shared** among a number of processes (file, block of memory and so on)
  - a number of processes that only read data area (**readers**)
  - a number of processes that only write to the data area (**writers**)
- Conditions must be satisfied
  - **Any number** of readers may simultaneously **read** the file
  - **Only one** writer at a time may **write** to the file
  - If a **writer is writing** to the file, **no readers** may read it and **no other writers**
- Two implementations:
  - **Readers** have **priority**
    - Writers are subject to **starvation**
  - **Writers** have **priority**
    - guarantees no new readers are allowed access to the data area once at least one writer has declared a desire to write.
- **Real world**: bank systems read account versus update

## 4. What are deadlocks and how can they occur?

- Basically when the program is stuck, where threads can not make any progress0
- A condition where two or more threads are **waiting** for an **event** that can only be generated by these same threads.

```
Proces A: 						Process B:

printer.wait();					disk.wait();
disk.wait(); // locks here 		pinter.wait(); // locks here

// copy from disk				// copy from disk
// to printer					// to printer

printer.signal();				printer.signal();
disk.signal();					disk.signal();
```



- **Two trains are coming toward each other on same track and there is only one track, none of the trains can move once they are in front of each other.**
- It is **not** the same as **starvation**, where threads making some progress but **very slow**. because CPU is busy with other work. Deadlock is never end
- For example, in the below diagram, Process 1 is holding Resource 1 and waiting for resource 2 which is acquired by process 2, and process 2 is waiting for resource 1.



![deadlock](pics/deadlock.PNG)

- **Conditions** 1.-3. conditions must exists before 4. occurs as a consequence of deadlock: 

  1. **Mutual exclusion**. Only one process may use a resource at a time. No process
     may access a resource unit that has been allocated to another process.

  2. **Hold and wait**. A process may hold allocated resources while awaiting assignment
     of other resources.

  3. **No preemption**. No resource can be forcibly removed from a process holding it.
  4. **Circular wait**. A closed chain of processes exists, such that each process holds
     at least one resource needed by the next process in the chain

### a. How can you resolve deadlocks? Discuss various techniques.


**There are three ways to handle deadlock**

1. Deadlock **prevention or avoidance**: The idea is to not let the system into deadlock state.
   - **Prevention** is done by <u>negating one of above mentioned necessary conditions for deadlock</u>. This leads to inefficient use of resources and inefficient execution of processes. Constrains the way you can write a program
   - **Avoidance**, on the other hand, <u>allows the three necessary conditions</u> , but algorithms checks resource requests and availability at runtime to avoid deadlock. As such, avoidance allows more concurrency than prevention.
   
2. Deadlock **detection and recovery**: Let deadlock occur, then do preemption to handle it once occurred.

3. **Ignore the problem all together**: If deadlock is very rare, then let it happen and reboot the system. This is the approach that both **Windows** and **UNIX** take.

### b. How does concurrency work in Linux?

==Not sure what the question means==

- Multitasking system
- Linux provides a semaphore interface. 
  -  Counting semaphore: `sem_init`.
  -  Binary  semaphore: `init_MUTEX`
- Spinlocks:
  - most common technique used for protecting a critical section in Linux
  - just an integer
  - disadvantage: continue execute in a busy waiting mode, but most effective, in situations where the wait time for acquiring a lock is expected to be very short

### c. Explain Dinning Philosophers problem.

- One of the classic problems used to illustrate both synchronization and deadlock issues
- **Definition**:
  - 5 philosophers, 5 chopsticks
  - philosopher can eat or think
  - need two chopsticks in order to eat
- **Problem**:
  - how can they eat without blocking each other, thus none is stuck
- **Solution 1** with **global lock**:
  - lock, pickup right, pick up left, release lock
  - very inefficient, because you want allow multiple philosophers eat at the same time
- **Solution 2** with **semaphores**
  - Everyone takes left chopstick and it leads to deadlock
- **Solution 3** with **monitors**
  - idea is that before taking left chopstick it checks  if both chopsticks is available. So picking both of them or going to sleep.
- **Very common in real-world** where processes needing multiple resources to proceed. Problem that you take some of resources but not all. It ends in deadlock. Travels reservation: hotel, airline, car rental databases#

## 5. What are the different types of processor scheduling

- The **aim** of processor scheduling is to assign processes to be executed by the processor
  or processors over time
- **Types**:
  - **Long-term scheduling** - the decision to <u>add to the pool</u> of processes to be executed
  - **Medium-term scheduling** - the decision to add a processes to <u>main memory</u>
  - **Short-term scheduling**- the decision as to <u>which available process</u> will be <u>executed</u> by the processor
  - **I/O scheduling** - the decision as to which process's pending I/O request shall be handled by an available I/O device

![typesprocessorsheduling](pics/type_processor_sheduling.PNG)

### a. Compare the difference scheduling algorithms (page 436)

- **First Come First Serve (FCFS):** 
  - schedules according to **arrival times** of processes. 
  - It is implemented by using the **FIFO queue**(first-in, first-out). 
  - a **non-preemptive** scheduling algorithm. (Once resources(CPU Cycle) are allocated to a process, the process <u>holds it till it completes its burst time or switches to waiting state</u>.)
  
- **Round Robin Scheduling**: 

  - Each process is assigned a **fixed time**(Time Quantum/Time Slice) in cyclic way. 
  - It is designed especially for the **time-sharing system**. 
  - The ready queue is treated as a **FIFO queue** and the CPU scheduler pick ups the first executes for time slice and set process back in the queue.

- **Shortest Process Next** 

  - a <u>non-preemptive</u> policy 
  - the process with the shortest expected processing time is selected next. Thus, a short process will jump to the head of the queue past longer jobs.
  - the possibility of <u>starvation</u> for longer processes
  - <u>not desired in time sharing</u> or transaction-processing environment

- **Shortest remaining time**

  - is a <u>preemptive</u> version of SPN
  - When a new process joins the ready queue, it may in fact have a shorter remaining time than the currently running process. Accordingly, the scheduler may preempt the current process when a new process becomes
  - elapsed service times must be recorded, contributing to overhead

- **Highest response ratio next**

  - the ratio gives priority to shorter processes, but avoid starvation of longer processes

  - ```
    Response Ratio = (Waiting Time + Burst time) / Burst time
    ```

  - **Burst Time:** *Time required by a process for CPU execution.*

- **Feedback** (page 444 )

  - if we have no indication of the relative length of various processes, then none of SPN, SRT and HRRN can be used
  -  Establish a <u>set of scheduling queues</u> and allocate processes to queues based on time spent in execution so far. Thus, penalize jobs that have been running longer
  - goes lower in the hierarchy of queues until reaches the lowest. The lowest one is treated in round-robin fashion

### b. How does scheduling works in Linux

- Currently Linux kernel uses **Completely Fair Scheduler** from version 2.6.23 (October 2007)  [^cfs]
  - O(lgn)
  - Rotating Staircase Deadline Scheduler
  - Uses **red-black tree** (self-balancing binary search tree)
  - The nodes are indexed by processor "execution time" in nanoseconds
  1. The leftmost node of the scheduling tree is chosen (as it will have the lowest spent *execution time*), and sent for execution.
  2. If the process simply completes execution, it is removed from the system and scheduling tree.
  3. If the process reaches its *maximum execution time* or is otherwise stopped (voluntarily or via interrupt) it is reinserted into the scheduling tree based on its new spent *execution time*.
  4. The new leftmost node will then be selected from the tree, repeating the iteration.
 - The scheduler code  7000 LOC. Doing a lot of things to try to make better decision, more fair


Why schedulers:
- Use resources well
- limit unnecessary switching
- **save energy**
- *low cost of scheduler itself*
- Pick the most important process
- Provide good system performance


## 6. Explain the different techniques of memory management, for example fixed partition, dynamic partitioning, paging, segmentation (s 346)

| Technique                       | Description                                                  | Strengths                                                    | Weaknesses                                                   |
| ------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Fixed partitioning**          | <u>Main memory is divided into a number of static partitions</u> at system generation time. A process may be loaded into a partition of equal or greater size. | Simple to implement; little operating system overheat        | Ineffective use of memory due to <u>internal fragmentation</u>; maximum number of active processes is fixed |
| **Dynamic Partitioning**        | Partitions are created dynamically, so each process is loaded into a partition of <u>exactly the same size as that process.</u> | <u>No internal fragmentation</u>; more efficient use of main memory | Inefficient use of processor due to the need for compaction to counter <u>external fragmentation</u> |
| **Simple Paging**               | <u>Main memory is divided</u> into a number of equal-size <u>frames</u>. Each <u>process is divide</u>d into a number of equal-size <u>pages</u> of the same length as frames. A process is loaded by loading all of its pages into available, <u>not necessarily contiguous</u>, frames. | <u>No external fragmentation</u>                             | A small amount of <u>internal fragmentation</u>              |
| **Simple segmentation**         | Each process is divided into a number of segments. A process is loaded by loading all of its segments i<u>nto dynamic partitions</u> that need <u>not be contiguous</u>. | <u>No internal fragmentation</u>; improved memory utilization and reduced overhead compared to dynamic partitioning | <u>External framentation</u>                                 |
| **Virtual Memory Paging**       | As with simple paging, except that is <u>not necessary to load all of the pages of a process</u>. Nonresident pages that are needed are automatically brought in later. | <u>No external fragmentation;</u> higher degree of multiprogramming;  <u>large virtual address space</u> | <u>Overhead</u> of complex memory management                 |
| **Virtual Memory segmentation** | As with simple segmentation, except that is <u>not necessary to load all of the segments</u> of a process. Nonresident segments that are needed are automatically brought in later | <u>No internal fragmentation</u>, higher degree of <u>multiprogramming</u>; large virtual address space; protection and sharing support. | <u>Overhead</u> of complex memory management                 |



### a. Explain different placement algorithms and explain which one works best

- **First-fit** 
  - The **purpose** with first-fit is to select the first possible memory block that is large enough to allocate the requested size.
  - **Advantage**: Faster algorithm than Worst and Best because it searches as little as possible. 
  - **Disadvantage**: The remaining unused memory areas left after allocation become waste if it is too smaller. Thus request for larger memory requirement cannot be accomplished. 
- **Best-fit**
  - The **purpose** with best-fit is to select the block that is smallest possible to fit the request.
  - **Advantage**: guarantees that the <u>fragment left behind is as small as possible</u>, so minimizes the wastage space
  - **Disadvantages**:
    -  it consumes a <u>lot of processor time</u> for searching the block which is close to the required size.
    -  the result is that <u>main memory is quickly littered by blocks too small</u> to satisfy memory allocation requests. <u>External fragmentation</u>
    -  Best-fit may perform <u>poorer than other algorithms in some cases</u>

- **Next-fit** 
  - is very similar to first-fit except that it always <u>starts to look</u> for the next available block from <u>where it left off</u>
	- Memory blocks is <u>more evenly distributed</u> in the memory pool, because it does not start looking for a free block every time from the beginning, but from where it left off. 
	-  **Advantage**: run <u>faster</u> than first-fit at least in <u>first run</u>.
	-  **Disadvantage**: <u>fragmentation</u> can become a problem faster than other types.
- **Worst-fit**
  	- The purpose of the worst fit is to find and allocate the <u>biggest free block</u> in the memory. 
   
   	  	- **Advantage**: Reduces the rate of production of small gaps. In other words, it <u>reduces external fragmentation</u>
   
           	 	- **Disadvantage**: If a process requiring <u>larger</u> <u>memory</u> arrives at a later stage then it <u>cannot be accommodated</u> as the largest hole is already split and occupied. 



## 7. How does virtual memory work 

Is this not like this that virtual memory allows to have  just a small part of process in memory, while without virtual memory you can swap only the whole process at the time, not a part of that. 

- **Virtual memory** - is a section of a hard disk that's set up to emulate the computer's RAM. **Benefits**:
  - a process to be <u>larger</u> than physical memory
  - a process to execute <u>even if not all of the process is in memory</u>
  - allow more processes than <u>fit in memory to run concurrently</u>



-  **Two characteristics** fundamental to memory management:
  1. All memory references are **logical addresses** that are dynamically translated into physical addresses at run time
  2.  A process may be **broken up into a number of pieces** that don't need to be contiguously located in main memory. 



- **Execution of a process**

1. Operating system **brings into main memory a few pieces** of the program
2. An **interrupt** is generated when an address is needed that is not in main memory
3. Operating system places the process in a **blocking state**
4. Page/Segment of process that **contains the logical address is brought into main memory**
   1. Operating system issues a disk I/O Read request
   2. Another process is dispatched to run while the disk I/O takes place
   3. An interrupt is issued when disk I/O is complete, which causes the operating system to place the affected process in the Ready state



### Compare different page replacement algorithms

- Algorithms used for the **selection of a page to replace**:
- **First In First Out (FIFO)**
  - <u>Simplest</u>
  - keeps track of all pages in the memory in a <u>queue</u>
  - When a page needs to be replaced <u>page in the front of the queue is selected for removal</u>
- **Least Recently Used(LRU)**
  - replace the page that has <u>not been referenced for the longest time</u>
  - compared with FIFO:  if your process is frequently accessing a page, you really don't want it to be paged to disk, even if it was the very first one you accessed. 
  - **Disadvantage**: requires a great deal of <u>overhead</u>( tagged each page with the time of last reference
- **Clock**
  - First time set the value Use=0 and the next time frame will be replaced with the request
  - <img src="pics/clock.PNG" alt="clock" style="zoom:100%;" />
- **Optimal**
  - the time to the next reference is the longest
  - impossible to implement in real-world because impossible to have prefect knowledge of future event

https://www.geeksforgeeks.org/page-replacement-algorithms-in-operating-systems/

### a. What is a translation look aside buffer (TLB) and what are its applications

- a memory cache that is used to **reduce the time taken to access a user memory location**.
- a part of the chip's **memory-management unit** (MMU). 
- stores the **recent translations of virtual memory to physical memory** and can be called an address-translation cache.



### b. How does combined paging and segmentation work

- In a combined paging/ segmentation system a <u>user's address space is broken up into a number of segments</u>. Each segment is <u>broken up into a number of fixed-sized pages</u>
- **Why**? Both paging and segmentation have their strengths. **Paging**, which is transparent to the programmer, eliminates external fragmentation. **Segmentation**, which is visible to the programmer, has the strengths, including the ability to handle growing data structures, modularity, and support for sharing and protection.
- *Segmentation is visible to the programmer*
- *Paging is transparent to the programmer*
- Each process is associated with a segment table and a number of page tables, one per process segment

![segm_paging](pics/segm_paging.PNG)

## 8. What are the different disk scheduling policies
- **Seek time** is the time taken to locate the disk arm to a specified track where the data is to be read or write. 
- **Rotational Latency**: Rotational Latency is the time taken by the desired sector of disk to rotate into a position so that it can access the read/write heads. 
- **Transfer Time**: Transfer time is the time to transfer the data.
![disk_access_response_time](pics/disk_access_response_time.PNG)
- **Why** **disk scheduling policies** ? For a single disk, there will be a number of I/O requests(read and writes) from various processes in the queue. If we select items from the queue in random order then we can expect that tracks to be visited will occur randomly, giving poor performance
- The requested tracks, in the order received by the disk scheduler, are <u>55, 58, 39, 18, 90, 160, 150, 38, 18</u>
- **First-In, First-Out(FIFO)**
  - Approximates **random** scheduling in performance if there are many processes competing for the disk

![fifo](pics/fifo_disk.PNG)

- **Priority**

  - the scheduling is outside the control of disk management software. 
  - short batch jobs and interactive jobs are given higher priority than jobs that require longer computation
  - **Disadvantage**: longer jobs may have to wait excessively. Starvation

- **Shortest Service Time First(SSTF)**

  - Select the disk I/O request that requires the <u>least movement of disk arm</u> from its current position

  - Always choose the minimum seek time

  - Better performance than FIFO

  - **Disadvantages**: risk for starvation, some request unfulfilled until the entire queue is emptied

![sstf](pics/sstf.png)

- **SCAN** (also know as the elevator algorithm):
	
	- Arm moves in one <u>direction only</u>, satisfices all outstanding requests until it reaches the last track in that direction then the <u>direction is reversed</u>
	- Favors jobs whose request are for tracks nearest to both innermost and outermost tracks and favors the latest-arriving jobs
	
	![scan](pics/scan.png)
- **C-SCAN** :
	- Resticts scnning to one direction only, so when the last track has been visited in one direction, the arm is returned to the opposite end of the disk and the can begins again 
	- Reduces the maximum delay experienced by new requests
- **Problem** with SSTF, SCAN and C-SCAN, it is possible the arm may not move for a considerable period of time. For example, if one or a few processes have high access rate to one track, they can monopolize the entire device by repeated request to that track.
- **N-STEP-SCAN**
	- Breaks the request queue into subqueues of length N
	- Subqueues are processed one at a time, using SCAN
	- While a queue is being processed new requests must be added to some other queue
- **FSCAN** 
	- Uses two subqueues
	- When a scan begins, all of the requests are in on of the queues. Other queue is empty
	- During scan, all new requests are put into the other queue 
	- Service of new requests is delayed until all of the old requests have processed
### a. Compare different levels of RAID
- **Raid**( **Redundant Array of Inexpensive Disks or Drives, or Redundant Array of Independent Disks**):
	- A method to improve **system performance** or to provide **fault tolerance** to a system.
	- The concept behind RAID is simple: many drives working as one to achieve one of the advantages
	- There are two ways to achieve RAID:
		- Software: almost cost-less but doesn’t support all the types of RAID, and usually a bit slower than Hardware.
		- Hardware: faster than software, supports every RAID type but it comes at a cost

#### Striping, mirroring, parity and spanning(not part of RAID)

These three concept are the base of RAID, since the result **in each RAID configuration**, that’s done in order to provide flexibility and to achieve different purposes.

- **Striping**: means that data is stored across multiple drives, this achieves **performance**. Disc speeds are increased exponentially with each drive that is added. This method is commonly used in video editing studios. 
- **Spanning**(not part of RAID) that allows multiple hard drives to behave as a single large drive. When the <u>first drive becomes full, it simply overflows into the next</u>. This method is useful because additional drives can be added easily without having to make major system modifications.  Spanning is great for everyday users who have upgraded their system's data storage capacity. 
- **Mirroring**: it creates a perfect copy of the data, this avoids **data loss**.
- **Parity**: this means creating [*parity*](http://en.wikipedia.org/wiki/Parity_bit) in order to achieve **fault tolerance**.

```
********* Parity *********
Alice wants to transmit: 1001
Alice computes parity bit value: 1^0^0^1 = 0
Alice adds parity bit and sends: 10010

...TRANSMISSION ERROR...

Bob receives: 11010
Bob computes overall parity: 1^1^0^1^0 = 1
Bob reports incorrect transmission after observing unexpected odd result.

```

#### RAID 0 (Block Striping, No Mirroring, No Parity)

This is the most basic form of RAID, it uses **a minimum of two drives**, to achieve **better performance**, but provides no **fault tolerance**, and if one of the drives breaks **data loss** risk is really high.

#### RAID 1 (No Striping, Mirroring, No Parity)

This one is the most basic RAID setup to avoid **data loss**. With **a minimum of two drives**, if one fails there is the other containing the exact same copy of data. It is quite good if you have important data, but you will have to pay double for each drive you decide to add. Meaning you will have 50% of the space you would have without RAID.

#### RAID 2 (Bit Striping, No Mirroring, No Parity)

RAID 2 **is not used anymore** since it is really expansive and most of its functions are now available within drives themselves. It will require **a minimum of three drives**. Striping is not done at **block-level**, it is instead at **bit-level**. It uses a particular algorithm called **Hamming** as **error correction code**. It will require separate group of drives: **one for data**, **one for** **error correction**. In this setup the controller must instruct the drives to reach the same angular orientation to read and check the data on the fly, correcting eventual errors. Provides one drive **fault tolerance**.

#### RAID 3 (Byte Striping, No Mirroring, Dedicated Parity)

This one has the same advantage as **RAID 0**, it is used with **a minimum of three drives**, in which one is dedicated to parity. In this setup disks have to spin at the same time to retrieve data. Consequently it has a **great sequential speed** but a **poor random one**. It **is not used anymore**. Provides one drive **fault tolerance**.

#### RAID 4 (Block Striping, No Mirroring, Dedicated Parity)

Another **mostly unused** setup is RAID 4. It will require **a minimum of three** **drives**, and one dedicated drive for parity. It is almost like RAID 3 but striping is done at **block-level**. Provides one drive **fault tolerance**.

#### RAID 5 (Block Striping, No Mirroring, Distributed Parity)

This is one of the most common setups in small environments. It provides a good combination of all the advantages RAID has to offer. It requires **a minimum of three drives**, and if one of these three drives fails you can recover almost painlessly. Parity is distributed among all the drives and data is striped at **block-level**. Provides one drive **fault tolerance**.

#### RAID 6 (Block Striping, No mirroring, Distributed Parity)

Almost identical to RAID 5 it uses two parity blocks instead of one (RAID 5 uses one). Provides **two** drives **fault tolerance**, but will require **a minimum of four drives**.

## 9. What are common file organizations

- **Field**: basic element of data, e.g. last name
- **Record**: is a collection of related field, e.g. employee record
- **File**: is a collection of similar record
- **Database**: is a collection of related data
- In choosing a file organization, several criteria are important:
  - Short access time
  - Ease of update
  - Economy of storage 
  - Simple maintenance
  - Reliability
- For example, for economy of storage, there should be <u>minimum redundancy in the data</u>. On the other hand, redundancy is a primary <u>means of increasing the speed of access to data</u>. An example of this is the use of indexes.

- **The pile**
  - Least complicated form of file organization
  - Data are collected in the order they arrive
  - Purpose is simply to accumulate the mass of data and save it
  - **Disadvantage**:
    - If we wish to find a record that contains a particular field with particular value, it is necessary to examine each record in the pile until the desired record is found
  - ![pile](pics/pile.PNG)
- **The sequential file**
  - Most common form of file structure
  - A fixed format is used for records
  - Key field uniquely identifies the record
  - Typically used in batch application
  - ![sequential](pics/sequential.PNG)
- **Indexed sequential file**
  - Records are <u>organized in sequence based on key field</u>
  - An index to the file <u>support random access</u>
  - The <u>index</u> in this case is a <u>simple sequential file</u>.
  - <u>Each record</u> in the index file consists of <u>two fields</u>: a key field, which is the same as the key field in the main file, and a <u>pointer</u> into the <u>main file</u>.
  - To see the effectiveness of this approach, consider a sequential file with 1 million records. To search for a particular key value will require on average one-half million record accesses. Now suppose an index containing 1,000 entries is constructed, with the keys in the index more or less evenly distributed over the main file. Now it will
    take on average 500 accesses to the index file followed by 500 accesses to the main
    file to find the record. The average search length is reduced from 500,000 to 1,000
  - When <u>a new record is to be inserted</u> into the file, it is added to the <u>overflow file</u>. The record in the main file that immediately precedes the new record in logical sequence is updated to contain a pointer to the new record in the overflow file.
  
- **Index file**
  - <u>effective search</u>, when it is necessary to search for a record on the basis of some <u>other attribute than the key field</u>
  - in <u>some applications</u> the flexibility of efficiently searching by <u>various attributes</u> is desirable
  - <u>multiple indexes</u>, one for each type of field that may be the subject of searches

### a. Discuss various file allocation methods

- The allocation methods define how the files are stored in the disk blocks.
- **Contiguous Allocation**:
  - each file occupies a contiguous set of blocks on the disk
  - The directory entry for a file with contiguous allocations contains
    - Address of **starting block**
    - **Length** of the allocated portion
  - ![contiguous_file_allocation](pics/contiguous_file_allocation.PNG)
  - **Advantages**:
    - Both the <u>Sequential</u> and <u>Direct Accesses</u> are supported by this. For direct access, the address of the kth block of the file which starts at block b can easily be obtained as (b+k).
    - This is <u>extremely fast</u> since the number of seeks are minimal because of contiguous allocation of file blocks.
  - **Disadvantages**:
    - This method suffers from both <u>internal and external fragmentation</u>. This makes it <u>inefficient in terms of memory utilization</u>
    - <u>Increasing file size is difficult</u> because it depends on the availability of contiguous memory at a particular instance.
    - ![Contiguous_File_Allocation_After_Compaction](pics/Contiguous_File_Allocation_After_Compaction.PNG)
- **Chained Allocation**:
  -  each file is like a linked list of disk blocks which **need not be** contiguous
  - **Advantages**:
    - This is very flexible in terms of file size. File size can be increased easily since the system does not have to look for a contiguous chunk of memory.
    - This method does not suffer from external fragmentation. This makes it relatively better in terms of memory utilization.
  - **Disadvantages**:
    - Because the file blocks are distributed randomly on the disk, a large number of **seeks** are needed to access every block individually. This makes linked allocation **slower**.
    - It does **not support random or direct access**. We can not directly access the blocks of a file. A block k of a file can be accessed by traversing k blocks sequentially (sequential access ) from the starting block of the file via block pointers.
    - **Pointers** required in the linked allocation incur some extra overhead.
  - ![chained_alloc](pics/chained_alloc.PNG)

- **Indexed allocation**
  - **Index block** contains the pointers to all the blocks occupied by a file
  - **Advantages**:
    - This supports direct access to the blocks occupied by the file and therefore provides fast access to the file blocks.
    - It overcomes the problem of external fragmentation.
  - **Disadvantages**:
    - For very small files, say files that expand only 2-3 blocks, the indexed allocation would keep one entire block (index block) for the pointers which is inefficient in terms of memory utilization. However, in linked allocation we lose the space of only 1 pointer per block.
  - ![indexed_alloc](pics/indexed_alloc.PNG)
- **Multilevel indexing**:
  - Inodes 
  - **Advantages**:
    -  eliminates the need for allocating the entire index block for small files

### b. What are access rights, explain methods to achieve access control.

- **Access rights** - control the ability of the users to view, change, navigate and execute a file 
- Two approaches:
- **Access list and groups** (Windows NT) 
  - Keep an access list for each file with user name and type of access
  - **Disadvantage**: lists can become large and tedious to maintain
- **Access control bits** (Unix)
  - Only three categories of users (owner, group, world)
  - Three types of access privileges (read, write, execute)
  - Maintain a bit for each combination (111101000 = rwxr-x---) .  9 bits in total. 3bit the users himself, three bits for a group and last 3 bits for the world. d stands for directory

### c. What are inodes? [^inode][^inodejavapoint]
- `inodes` is a control structure that contains the key information needed by operating system for a particular file. 
- Files are indexed by a number, called the `inode`
- when you delete a file, what is the inode is unlinked from the filename.  if some other program is using the file, it still has a link open to the OS, and will continue to be updated. A file is not really deleted until all links have been removed
- **Advantages**: 
	
	- Changes files while they are open (unlike NTFS, FAT)
- inode has several attributes associated with it, like permissions
- **filename** is not in inode since we have ==hard link== that two filenames can point to the same inode, so the name of the file is stored within the directories' information structure.
- ![filenames](pics/filenames.PNG)
- ![inode](pics/inodes.PNG)
- Multi-level indexed files ()
- in order to look up inode number: `ls -l ` 

  ## 10. What is Virtualization?

- Virtualization technology **enables a single PC** to run **multiple operating system** or **multiple sessions of a single OS**  
- **Abstraction layer between the software and the physical hardware**.
- Virtualization turn **physical resources** into logical/ **virtual resources**
- one of **purpose** with virtualization is to isolate applications
- Virtualization: extends or place an existing interface to mimic the behavior of another system.

![virtualization](pics/virtualization.PNG)

- In addition for example: **Wine** not presenting different architecture, but implementing **win32 API** in Linux. JVM is another example of virtualization

### a. Discuss hypervisor type1 vs hypervisor type 2 vs Containerization

- Extra level that is providing virtualization called Hypervisor that is the main piece of software in virtualization
- **Hypervisor Type 1**
	- runs directly on a machine
	- **Examples**: VMware ESX, Microsoft Hyper-V
- **Hypervisor Type 2**
	-  runs on Host operating system that provides virtualization services, such as I/O device support and memory management
	-  **Examples**: VMware Workstation, Oracle VM VirtualBox

![hypervisors](pics/hypervisors.PNG)

- **Containerization**:

  - runs on top of the host OS kernel 
  - provides an isolated execution environment for application
  - all containerized applications on host share a **common OS kernel**. This eliminated the resources needed to run a separate OS for each application and greatly **reduce overhead**.
  - containers emerged as a way of running applications in more **flexible and agile** way
  - Linux container enables running **lightweight applications in isolation in the same operating system**
- A concept related to containers is that of **microservices**
  -  instead of having a monolithic application stack, each specific service in an application is broken out into individual parts
  - **Benefits**:
		- Microservices implement much smaller deployable unit, which then enables the user to push out updates or do features and capabilities much more quickly
		- Microservices also support precise **scalability**. Because a microservice is section of much larger application, it can easily be replicated to create multiple instances, and spread to load for just that one small piece of the application instead of having to do so for the entire application
		- Can be by small teams from the beginning separated by service boundaries
- **Docker**
  - Docker provides a simple and standardized way to run containers
  - encapsulate applications from infrastructure
  - Docker platform **remove the hypervisor layer** from your Hardware, It run directly on top of bare metal Operating system
  - you can **multiple isolated applications** or **services run on a single host**
  - Docker container also run in Linux
  - Docker containers are <u>stored in the cloud as images</u> and called upon for execution by users when needed
  - **Docker image**: Docker images are <u>read-only templates</u> from which Docker containers are instantiated
  - **Docker client**: A docker client request that an image be used to create a new container. The client can be on the same platform as a Docker host or a Docker machine. 
  - **Docker host**: a platform with it own host OS that executes containerized application
  - **Docker engine**: is the core of Docker system; it is the application installed on the host machine
  - **Docker machine**: The Docker machine can run on a separate system from the
    Docker hosts, used to set up Docker engines. The Docker machine installs the
    Docker engine on a host and configures the Docker client to talk to the Docker
    engine. The Docker machine can also be used locally to set up a Docker image
    on the same host as is running Docker machine.
  - **Docker registry**: A docker registry <u>stores Docker images</u>. After you build a Docker image, you can push it to a public registry such as Docker hub or to a private registry running behind your firewall. You can also search for existing images and pull them from the registry to a host
  - **Docker hub**: This is the collaboration platform, public repository of Docker container images. <u>Users can use images stored in a hub that are contributed by others</u> and contribute their own custom images. 
  - https://vmarena.com/docker-architecture-and-components/




[^inode]: https://en.wikipedia.org/wiki/Inode_pointer_structure#Key_features
[^inodejavapoint]: https://www.javatpoint.com/os-inode 
[^linuxprocess]: https://www.tecmint.com/linux-process-management/
[^signals]: https://www.bogotobogo.com/Linux/linux_process_and_signals.php
[^ipc]: https://en.wikipedia.org/wiki/Inter-process_communication
[^geeksthread]: https://www.geeksforgeeks.org/threads-and-its-types-in-operating-system/
[^chrome]: https://stackoverflow.com/questions/9876648/how-to-choose-between-process-and-threads
[^monsem]: https://stackoverflow.com/questions/7335950/semaphore-vs-monitors-whats-the-difference

[^cfs]: https://en.wikipedia.org/wiki/Completely_Fair_Scheduler

