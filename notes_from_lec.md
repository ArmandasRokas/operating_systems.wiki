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
- **Process** is instance of program
- Scheduling - priotizing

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
- Every process gets zombie process
- 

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

- What you understand by reflecting other ass.

#### Process

- Steps of process
  - need
  - environment
  - execution
  - termination
- childs will be terminated when a parent is terminated



#### threads

- Threads is more faster than process
- TCB - thread control block, like PCB - process control block
- Threads sharing heaps, global variables, code
- synchronization is difficult(concurrency). Can mess up other threads
- Type
  - user level threads
  - kernel level threads
- Every process has a thread, when you create a thread you need synchronize them
- Every thread has a pointer to PCB. There is no concept parent and child. There is a concept of joint
- Threads in user level is fast, because it does not to switch to kernel mode
- How do you release control for a thread
  - internally - helt - threads  give up (there is timer, do net to care about)
  - externally - hardware interrupt
- problem 4.9 code
- global variabal - every thread can access
- fucntion varbiales, threads has own 
- `thread_function` argument, what is threads start point
- `pthread_exit`
- in threads there is join instead of `wait()`
- Kernel level threads scheduled by kernel
- `pthreads` is user level threads
- interrupt - created kernel level threads
- interrupt means that is smash all CPU



| **Threads** | **Processes** |
| ----------- | ------------- |
| No data, heaps | heap, global variables PCB |
| Cannot exist alone | If process dies so does all this threads |
| if Each thread  dies, stack is preclaimed |  |
| Each thread has private TID, state, TCB, stack, reg | Threads shares code, files, etc. |


