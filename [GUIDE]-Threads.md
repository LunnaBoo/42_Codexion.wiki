In process management, a program under execution is known as a process and thread is a basic unit of execution. Which means each program can have a number of processes associated with it, and each process can have a number of threads executing in it.

It is a basic unit of CPU utilization. \
Each thread comprises:
1. A thread ID
2. A program counter
3. A register set
4. A stack
It shares with other threads belonging to the same process its code section, data section and other operating-system resources, such as open files and signals.

A traditional / heavyweight process has a single thread of control. If a process has multiple threads of control, it can perform more than one task a time.

<img width="783" height="333" alt="image" src="https://github.com/user-attachments/assets/5ec0d845-2eb1-47f5-9dfa-69d5bbc9622e" />