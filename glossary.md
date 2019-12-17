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

##### Interrupt
Interrupt is a signal emitted by hardware or software when a process or an event needs immediate attention

**Time-sharing**

 is a technique which enables many people, located at various terminals, to use a particular computer system at the same time

##### Thrasing
A state in which the system spends most of its time swapping process pieces rather than executing instructions. To avoid this, the operating system tries to guess, based on recent history, which pieces are least likely to be used in the near future.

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