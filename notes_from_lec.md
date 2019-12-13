## Lenktion 1

### Chapter 1

- putting layers of abstractions. 
- OS provide communication layer to hardware
- Volitile - reboot. data no longer there
- IR instruction fatched and ready to execute
- PSW information that is needed when program needs to be restored
- registers - is fast memory inside CPU
- hit - in which level of cache is received

### Chapter 2

- fd - integer value  (fd = open("filename.txt")) 
- offset - where you are in a file
- stdin stout first three fd is taken
- open/write/read is **system calls** 

```c
fd = open("filename.txt") // fd is integer value
    
read(fd, buff, 100)  // fd file descriptor
read(0, buff, 100)    // sdin 
write(1, buff, 100)   // 1 console
```

- ISA low level abstractions
- Linux multiple user can log in and do stuff.. Time sharing 
- Scheduling - prioriterizing

```
shell <--> OS
```

- Program that runs another program remains the same PID
- execv is system call. That has no respect for original program that is called. That means lines after execv is not executed
- fork returns two values. Two differnt PIDs
- creates two processes
- if p == 0 after fork is the child
- after fork calls exec to change context of the program
- `wait` waits when child process terminates
- | pipe - input redirection

```c
while(1){
    write(1,'$');
    read commend (0, command, arg); // parse so become a command
    if(fork == 0){
        child exec
        
    } else{
        //parent
        wait(0)
    }
}
```

- fd array. fd[0] input   -------- fd[1] output

```c
fd[2] 
pipe(fdarray);
fork 
read
write
exec
```

- fork duplicates everyting it has
- pipe - established a pipe, where you can write and read
- start pipe in shell/ Write program creates a pipe
- input can be read from another fd
- when do fork create another similet with differnt PID and have access to the same pipe
- before doing exec . I am reading from parent process and writng to the child process
- and then execute exec



- if  fork 0 0 You are in child process
- if fork > 1 you are in parent process



`execvp`

### Week3

- /bin all binaries. All commands can be run from shell
- procedure call - call another function
- unix start with init process and all others is childs from that. If iinit terminates so init everyting terminates
- process switch. Save state

#### Fork()

- changes only PID
-  New and ready state
- `COW` copy and write
- Optimization of process. pointer changes after variable modified. That menas it does not copy the process. At first it points only to the same adress
- on exit. parent process goes to chil process and reads status. Child in Zmobie state meanwhile. Parent responsibility to clean the child

### Pipe

- can communicate only on start program and termination

- Virtual uses more memoery vs res. Virtual pointing to the same physical memory because of fork()
- there are some alternatives:
  - sockets
  - shared memory
  - messaging
- but process communication is expansive
- and it is diffuclt to know when the message is read
- threads is much better alternative

### Trap proces

- switch to kernel mode
- for evrry trap is there specifik tasks
- trap is responsibel for switiching from user to kernel mode
- printf switch to kernel mode, becasue there is some security of OI



### Week 4
- Multiprogramming - uniprocessor system
- Multiprocess - parallel execution
- **atomic** - write/read console. Should be atomic
- `critical section` -  should not interleaves
- **race condition** - the last who wrties persist
- if statment in ehile checks if other code not in critical section
- Cooperation  by sharing / by sending messages (signal, more tight), but problem are the same: deadlocks, interleaving
- if value less than 0, so process is block
- Binary semaphy is just 0 and 1. Availble or not
- 

### Week 6
- **Mutual exclution ** mean kritikal sketion, need exclusive access to behave. not interrupted by other threads. preventing from that is mutual exclution. One precess should be acess resource at one time
- ** DEadlock** situation where bunch of process. one process is waiting from anothe process to release. and other dirrection. Permennent
- Consume resoruces - f.ek.s signal
- **Circular Wait** just a deadlock.
- **safe state** , if it can be lead to deadlock
- Deadlock avoidance. No roll backs.  need to know a head of time
- Will try to find process that will not end up i deadlock
- Figure 6.12
- **Shared memeory**. Application should implement sync.
- **Signal**. Should be signal handler. Can be prioritized
- put to the block state, waitning for resource 
- writer/consumer. Client/server


### Week 7
- they block for som reason, e.g.  they are waiting for IO
- IPC -one of is  shared memory. More diffuclt in Memeory protecton
- Process divided to pages
- Memory divided to frames

### Week 8
- not physical data represended to programmer. Only virtual
- Thrasing, not able to load right process
- Paging vs segmentation - segments is dynamic grow and shrank.  Length property
- Inverted page table - makes pages table smaller. Maps  frames to pages. Needs to add process id to frame. Increase look up time. Hash function. 
- TLB- faster memor acess, caching
- Arrays handled by segmantation. 
- 2`*` - use bit is one
- if modified, so update value in seconday memory. Free page list do not need write back to secondary memory


- own `malloc`
- next-fit. like clock
- buddy system. locate bigger location



### Week 11

- DMA totally independe from CPU
- Interrupt low coupling
- Logical -> Device OI . Becomes device specific. goes through layer of abstraction
- I/O sheduler for every O/I
- Single buffer. The idea After I/O request a process can be swapped out . The system can take over, when O/I send everytinhg,  interrupt made and process swapped again back. So there is no need to keep process in MM
- RAID optimization O/I, RAID is not replacment for backup
- RAID 0 - multiple physical device to on virtual device
- 

### Week 12

- not valotile - persist them
- directoty is just a list of files
- direct data pointer 12. Points to the data

### Week 13

- **Exam** Presentation of ass'es. 
- virtualaztion used for testing purposes
- purpose with virtulaztion to isolate applications
- virtualu machine does not know if it runs in virtual environment
- Hypervisor between hardware and virtual OS
- Type 1 is faster and easir to deploy. Type 2
-  Type 1 provides diffrent device driver fro different OS
- Paravirtualized modified drives.  Knows that runs on virtual
- Paravirtualizied vs Hardware-Assisted Virtualization.  other way around than paravirtualized
- Container Virtualalization. Docker. Lighter and faster
- Container Engine. Just a module in linux
- Container sepeeration modules. Can specifies application used ,libraries
- Ring O: how privigaled application run on kernel. Hypervisor  catches system calls
- Decoupled access virtual machines and hardware
- 