### Other

##### Batch processing
jobs that can run without end user interaction, or can be scheduled to run as resources permit

##### Kernel

a computer program that is the core of a computer's operating system, with complete control over everything in the system

##### File descriptor

an abstract indicator used to access a file or other input/output resource

##### I/O bound 
condition in which the time it takes to complete a computation is determined principally by the period spend waiting for input/output
##### CPU-bound
when the time for it to complete a task is determined principally by the speed of the central processor

##### Multiprogramming
multiprogramming operating system allows more than one program to run simultaneously using a single CPU

##### Multiprogramming vs Multitasking

| Multiprogramming                                             | Multitasking                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| In multiprogramming, multiple processes run concurrently at the same time on a single processor | Multitasking is when more than one task is executed at a single time |
| It is based on the concept of context switching              | It is based on the concept of time sharing                   |
| Multiple programs reside in the main memory simultaneously to improve CPU utilization so that CPU doesn't sit idle for a long time | It enables execution of multiple tasks and processes at the same time to increase CPU performance |
| It utilizes single CPU for execution of processes            | It utilizes multiple CPUs for task allocation                |
| It takes more time to execute the processes                  | It takes less time to execute the tasks or processes         |
| The idea is to reduce the CPU idle time for as long as possible | The idea is to allow multiple processes to run simultaneously via time sharing |



##### Interrupt
Interrupt is a signal emitted by hardware or software when a process or an event needs immediate attention

**Time-sharing**

 is a technique which enables many people, located at various terminals, to use a particular computer system at the same time

##### Thrasing
A state in which the system spends most of its time swapping process pieces rather than executing instructions. To avoid this, the operating system tries to guess, based on recent history, which pieces are least likely to be used in the near future.

##### Registers
A register may hold an <u>instruction</u>, a <u>storage address</u>, or any kind of data. Some instructions specify registers as part of the instruction. For example, an instruction may specify that the contents of two defined registers be added together and then placed in a specified register.
<u>A register must be large enough to hold an instruction</u> - for example, in a 64-bit computer, a register must be <u>64 bits in length</u>
##### Kernel
is a software layer that provides you some basic functionalities to abstract the hardware to you. Roughly, the kernel is <u>something that turns your hardware into software</u>.
##### Trap 
is like a exception in Java. Code throws an excepion that is catched and handled depend on trap. and resume process afterwards

### Week 4 Threads
##### Context switch
is a procedure that a computer's CPU (central processing unit) follows to change from one task (or process) to another 

### Week 10

##### block

 Fixed size chunk of data.  Normally the block size is determined by the file system and not the characteristics of the disk. Once a file system is established the block size remains the same. Sure you can write 10 bytes to a file, but behind the scenes it is allocated 1 block whether you use it all or not. 

##### block-oriented device

 Block Device are hardware devices which randomly access fixed-sized chunks of data.   For example, Hard disks, USB cameras,

 https://www.embhack.com/block-driver-vs-character-driver/   

##### character device
Character devices are accessed as a stream of sequential data, one byte after another. For example, serial ports, parallel ports, sounds cards etc.

##### circular buffer

  [data structure](https://en.wikipedia.org/wiki/Data_structure) that uses a single, fixed-size [buffer](https://en.wikipedia.org/wiki/Buffer_(computer_science)) as if it were connected end-to-end. This structure lends itself easily to buffering [data streams](https://en.wikipedia.org/wiki/Data_stream) 

##### device I/O

any hardware used by a human operator or other systems to communicate with a computer. 

##### direct memory access

Direct memory access (DMA) is a method that allows an input/output (I/O) device to send or receive data directly to or from the main memory, bypassing the CPU to speed up memory operations. The process is managed by a chip known as a DMA controller 

##### disk access time



##### disk cache
##### interrupt-driven I/O
##### input/output (I/O)
##### I/O buffer
##### I/O channel
##### I/O processor
##### logical I/O
##### magnetic disk
##### programmed I/O
##### read/write head
##### RAID
##### rotational delay
##### sector
##### seek time
##### stream-oriented device
##### track
##### transfer time



### Week 11
##### File 
Logical unit of data on a storage device

##### External fragmentation
External fragmentation arises when free memory is separated into small blocks and is interspersed by allocated memory
![external_frag](pics/external_frag.png)

##### Internal fragmentation
Is a condition  in fixed blocking, when there are unused space at the end of each block. 
##### Portion
Is a contiguous set of allocated blocks. The size of a portion can range from a single block to the entire file