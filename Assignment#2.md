# Multi-Threading in Operating Systems

***

## Abstract

How the multi-threading has been improved as time passed and what advantages and disadvantages has led to this great development to improve the performance of computers. This topic is very important because time ago we could not execute more than one software at the same time due that we had one simple processor. Now a days, we have a complex processor whose allows us execute and use more than one software at a time.

***

## Introduction

Now a days, all of us use every day the PC/laptop and we execute more than one software at a time. But, before start talking what we have today, I will start talking about how threading in Operating systems works.

Thread in Operating systems, is the smallest sequence of programmed instructions that can be executed in the context of a process, which is tipically a part of the operating system. Each thread belongs to a just one process, and can't be shared by several process. But you can have one process running in several threads. 

Thread, also called lightweight process, has their advantages, which they are: are cheaper to create cthread than processes, threads improve performance through parallelism (you can run several tasks simultaneosly), context switching between threads is much faster than context switching between processes. Also, have their disadvantages, which they are: as all threadings share the same memory space, if just one thread corrupts the memory space, all the others threads will suffer as well, and all the threads have to run on the same PC.

There are two types of threading. The first one is called user level threads, which all applications threadings map to one operating system kernel, which doesn't care about the existence of the threads; all thread management is done by the application. The second type is called kernel level threads, which threads created by the user are managed by the operating system kernel.


![](https://www.tutorialspoint.com/operating_system/images/user_threads.jpg)


Now we have the multi-threadin, which is the ability of a central processing unit (CPU) to provide multiple threads of execution concurrently, supported by the operating system. Multi-threading has their advantages, which they are: improvement of the performance and the concurrency, access to multiple applications at the same time, reduced the number of servers, etc. But also has their disadvantages, which they are: difficulty of writing code, difficulty of testing, difficulty of managing concurrency, etc. So, multihtreading is good for the improvement of the PC but, otherwise, has its complications.


![](https://www.tutorialspoint.com/operating_system/images/thread_processes.jpg)


There are three types of multi-threading. The first one is called many to many relationship, which X user levels threads are multiplexing with X kernel levels threads. This model supply the best accuracy on concurrency. 


![](https://www.tutorialspoint.com/operating_system/images/many_to_many.jpg)


The second type is called many to one relationship, which many user levels threads maps to one kernel levels thread.


![](https://www.tutorialspoint.com/operating_system/images/many_to_one.jpg)


The last type is called one to one relationship, which one user levels threads maps to one kernel levels threads. This type provides more concurrency than the many to one model. 


![](https://www.tutorialspoint.com/operating_system/images/one_to_one.jpg)


Threading was exploted with the final purpose that some programs will be easier to write: if a program can be split up in some tasks, it would be easer to program the algorithm as tasks or independents threads. 

The multithreading was developed as a consequence of the stuck of the threadings in the lates 90s. This advance allows accelerate the total perfomance of the system processing in all the tasks, as well as execute more than one program at a time. Additionally of other PC improvements, the multithreading it is been developed more and more until reaching a point where we cannot imagine.

***

### Details of all items used

CPU (central processing unit) interprets and carries out the basic instrcutions that operate a computer. 

A PC (personal computer) is a computer that can perform all by itself and it can be used just by one person at a time. 

Operating system is a set of programs that administrate all the activities among device hardware. 

Software (program) tells to the computer what tasks to perform and how to perform them. 

Parallelism is when tasks run at a time on a multicore processor.

Kernel is a software that constitutes a fundamental part of the operating system with complete control over everything in the system.

***

### Problem statement

What are the differences between threading and multi-threading and why multi-threading is better.

***

## Methodology

I've searched different web pages about the topic and I contrasted it to write the true about it. First fo all, I've searched about the meaning, the advantages and disadvantages and the differents types of threading and multi-threading. Consequently, I've searched about the purpose of each one. Finally, I've taken the information contrasted and I have written a report talking about threading and multi-threading and why is better multithreading than threading.

***

## Results

The results are very simple. After look for some pages, I got the results that multithreading is much better than threading becuase we can execute more than one software at a time in compared with threading. 

***

## Conclusions 

All in all, multithreading is much better for these reasons I commented before and this is why threading has been developed to multithreading. However, multithreading has their disadvantages.

***

## Future works

Next future work I will write a report about the difference between multithreading and multiprocessing. The questions will be, what are the differences between both and why people confuse why do people confuse.
***

## References

- Chsosunal20162911526, /. (2016, September 30). MultiHilos. Retrieved October 20, 2020, from https://chsosunal20162911526.wordpress.com/2016/09/29/multihilos/

- The BEA Documentation Source. (2016). BEA Tuxedo Release. Retrieved October 20, 2020, from https://docs.oracle.com/cd/E13203_01/tuxedo/tux71/html/pgthr5.htm

- Tutorialspoint. (2016). Operating System - Multi-Threading. Retrieved October 21, 2020, from https://www.tutorialspoint.com/operating_system/os_multi_threading.htm

- https://github.com/DanielMartinez22/Intro-to-CIS/tree/master/Assignment%20%232

- https://github.com/DanielMartinez22/Intro-to-CIS/tree/master/Assignment%20%232/Documentation

- https://github.com/DanielMartinez22/Intro-to-CIS/tree/master/Assignment%20%232/Source

- https://github.com/DanielMartinez22/Intro-to-CIS/blob/master/Assignment%20%232/Read%20me.txt