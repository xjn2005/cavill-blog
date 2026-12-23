---
title: "进程与线程"
description: "从单线程进程的状态转换和上下文切换出发，讨论进程与线程在资源分配和 CPU 调度中的区别，并以数组求和为例说明竞态条件和线程同步。"
pubDatetime: 2026-12-22T13:15:52.348Z
tags:
  - OS
  - 进程
  - 线程
draft: false
---

## 进程

### 程序与进程

程序（Program）由指令和数据组成。**进程**（Process）是操作系统对运行中的程序的抽象。例如，两个用户用同一个编译器编译不同的源文件，两个进程执行的代码相同，但各自打开的文件、计算的中间结果和当前的执行位置都可能不同。

为了管理进程，操作系统在内核中为每个进程维护一个**进程控制块**（Process Control Block，PCB）。除了进程标识符（PID）、进程状态和调度信息，PCB 还记录了两类与程序执行有关的信息。

- **进程占用的资源**，如虚拟地址空间和打开的文件。PCB 通常保存指向相应管理结构的引用。
- **进程的执行上下文**，包括程序计数器（Program Counter，PC）、栈指针（Stack Pointer，SP）和通用寄存器的值。

<figure style="max-width: 460px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://openstax.org/apps/archive/20260604.144757/resources/9d42171f654ed50f36af61e449711cfa03034871"
    alt="进程控制块中记录的进程标识符、状态、寄存器、打开的文件、调度优先级和退出码等信息"
    style="display: block; width: 100%; height: auto; margin: 0 auto; background: white;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    进程控制块中的主要信息<br>
    <small>© Rice University，<a href="https://openstax.org/books/introduction-computer-science/pages/6-3-processes-and-concurrency">OpenStax《计算机科学导论》图 6.16</a>，<a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">CC BY-NC-SA 4.0</a></small>
  </figcaption>
</figure>

### Unix 中的进程创建与程序执行

在 Unix 中，创建进程和执行新程序是两个独立的操作。以命令解释器（Shell）执行 `wc -l` 为例，这条命令统计文件中的换行符个数。假设 `notes.txt` 中有三行文字，每行都以换行符结束。

```shell
$ wc -l notes.txt
3 notes.txt
$
```

Shell 执行这条前台命令后，还要显示提示符，继续读取下一条命令。但如果 Shell 直接调用 `exec` 执行 `wc`，它自身的程序映像就会被替换。等到 `wc` 退出，由谁来读取下一条命令呢？

Unix 中常见的做法是让 Shell 创建一个子进程来执行 `wc`，自己等待子进程结束。

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/images/Chapter3/3_10_ProcessCreation.jpg"
    alt="fork 成功后，父进程等待子进程退出，子进程通过 exec 执行新程序，退出后父进程继续执行"
    style="display: block; width: 100%; height: auto; margin: 0 auto; background: white;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    Unix 中父子进程的执行过程<br>
    <small>图源：<a href="https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/3_Processes.html">伊利诺伊大学芝加哥分校操作系统课程讲义，图 3.10</a></small>
  </figcaption>
</figure>

下面的 C 程序演示了这一过程，其中 `argv` 是 Shell 解析命令后得到的参数数组。

```c
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    char *argv[] = {"wc", "-l", "notes.txt", NULL};
    pid_t pid = fork();

    if (pid < 0)
        return 1;

    if (pid == 0) {
        execvp(argv[0], argv);
        _exit(1);  // 只有 execvp 失败才会执行到这里
    }

    int status;
    if (waitpid(pid, &status, 0) < 0)
        return 1;

    return WIFEXITED(status) ? WEXITSTATUS(status) : 1;
}
```

1. **创建进程**。`fork()` 成功后，父进程和子进程分别从调用处返回。父进程得到子进程的 PID，子进程得到 0。因此，只有子进程进入 `pid == 0` 的分支。
2. **执行程序**。子进程成功调用 `execvp()` 后开始执行 `wc`，PID 保持不变。
3. **等待与回收**。父子进程的执行次序由调度器决定。父进程调用 `waitpid()` 时，若子进程尚未退出，父进程便会阻塞。否则，它可以立即取得子进程的退出状态并完成回收。

### 文件描述符与 I/O 重定向

现在对原来的命令稍作修改，将统计结果保存到文件中。

```shell
$ wc -l notes.txt > count.txt
$ cat count.txt
3 notes.txt
```

两次执行 `wc` 时，传给它的参数完全相同。`>` 和 `count.txt` 由 Shell 处理，`wc` 仍将结果写入标准输出。

在 Unix 中，**文件描述符**（File Descriptor）是一个非负整数，用作进程文件描述符表的下标。按照惯例，0、1、2 分别表示标准输入、标准输出和标准错误。

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://cs61.seas.harvard.edu/site/2026/img/fork-fd-table.png"
    alt="fork 后父进程 P1 和子进程 P2 各有一张文件描述符表，两张表中的对应项仍指向相同的打开文件或终端"
    style="display: block; width: 100%; height: auto; margin: 0 auto; background: white;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    调用 fork 后，父子进程各自的文件描述符表及其指向的资源<br>
    <small>图源：<a href="https://cs61.seas.harvard.edu/site/2026/Process/">哈佛大学 CS 61，Process Control</a></small>
  </figcaption>
</figure>

调用 `fork()` 后，子进程得到父进程文件描述符表的一份副本。起初，两张表中的描述符 1 都指向终端。

**重定向就发生在 `fork()` 和 `exec` 之间。** 子进程打开 `count.txt`，调用 `dup2()` 将自己的描述符 1 指向该文件。`execvp()` 保留了这一设置，因此 `wc` 的输出写入文件，而父进程的提示符仍然显示在终端上。

**管道**（Pipe）也利用了这一机制。例如，执行 `grep ERROR app.log | wc -l` 时，Shell 将 `grep` 的标准输出接到管道的写端，将 `wc` 的标准输入接到读端。这样，`wc` 统计的就是 `grep` 输出的匹配行数。

## 进程状态与上下文切换

### 进程的三种基本状态

假设系统中只有一个逻辑 CPU。无论有多少个进程具备运行条件，在任一时刻都只能有一个进程占用该 CPU。另一方面，即使某个进程已经获得了 CPU，也可能由于等待 I/O 操作完成而暂时无法继续执行。

因此，按照进程是否具备运行条件以及是否占用 CPU，可以区分以下三种基本状态。

| 进程状态 | 是否具备运行条件 | 是否占用 CPU |
| :--- | :---: | :---: |
| 运行（Running） | 是 | 是 |
| 就绪（Ready） | 是 | 否 |
| 阻塞（Blocked） | 否 | 否 |

仍以前面的 `wc -l notes.txt` 为例。假设 Shell 已经阻塞在 `waitpid()` 上，执行 `wc` 的进程 A 正在运行，另有一个进程 B 处于就绪状态。如果 `notes.txt` 中所需的数据尚未读入内存，A 需要等待磁盘完成读取，那么 A 也将进入阻塞状态。此时调度器选择 B，B 由就绪状态转为运行状态。

有意思的是，虽然 Shell 和 A 都处于阻塞状态，但二者等待的事件不同。磁盘读取完成以后，A 由阻塞状态转为**就绪状态**，至于它何时再次进入运行状态，则取决于 CPU 调度器的选择。而 Shell 等待的是子进程退出，因此仍然处于阻塞状态。

<figure style="max-width: 480px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://openstax.org/apps/archive/20260604.144757/resources/ee17261bb8393c8b7491f1d9d7b30ef1b9efbd9a"
    alt="进程在就绪、运行和阻塞三种状态之间的转换，以及创建和退出的路径"
    style="display: block; width: 100%; height: auto; margin: 0 auto; background: white;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    进程的状态转换<br>
    <small>© Rice University，<a href="https://openstax.org/books/introduction-computer-science/pages/6-3-processes-and-concurrency">OpenStax《计算机科学导论》图 6.20</a>，<a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">CC BY-NC-SA 4.0</a></small>
  </figcaption>
</figure>

图中的「完成」（Complete）指进程所等待的事件已经发生，因此箭头从阻塞指向就绪。右上角的 Zombie 则表示进程已经退出，但父进程尚未取得其退出状态。前面 Shell 调用的 `waitpid()` 就负责回收子进程。

### 上下文切换

调度算法决定了下一个使用 CPU 的进程。为了使这个进程能够从上次中断的位置继续执行，操作系统还需要恢复它当时的执行状态。

以 x86-64 为例，图中左侧的 `RAX` 是一个通用寄存器，`RSP` 是栈指针，中间的 `RIP` 是指令指针，相当于前面所说的程序计数器。

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://upload.wikimedia.org/wikipedia/commons/3/3e/X86_64-registers.svg"
    alt="x86-64 寄存器分布图。左侧是 RAX、RSP 等通用寄存器，中间是指令指针 RIP 和标志寄存器等"
    style="display: block; width: 100%; height: auto; margin: 0 auto; background: white;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    x86-64 的寄存器布局（<a href="https://upload.wikimedia.org/wikipedia/commons/3/3e/X86_64-registers.svg">查看矢量原图</a>）<br>
    <small><a href="https://commons.wikimedia.org/wiki/File:X86_64-registers.svg">Bobmon，Wikimedia Commons</a>，<a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a></small>
  </figcaption>
</figure>

假设进程 A 刚刚将两个数相加，结果暂存在 `RAX` 中，下一条指令将把结果写回内存。此时如果发生进程切换，进程 B 在执行过程中完全可能使用同一个寄存器。因此，仅仅记录 A 下一条指令的地址是不够的，还必须保存该寄存器中的值。

我们把恢复执行所需要的这部分状态称为**上下文**（Context）。在硬件的配合下，操作系统保存当前执行流的上下文，恢复另一条执行流的上下文，这一过程称为**上下文切换**（Context Switch）。

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://openstax.org/apps/archive/20260604.144757/resources/56f43e733ee7409614978222e6d533c1fc5bb40b"
    alt="中断或系统调用发生后，内核保存进程 P0 的上下文，恢复 P1 的上下文，随后再从 P1 切换回 P0"
    style="display: block; width: 100%; height: auto; margin: 0 auto; background: white;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    两个进程之间的上下文切换<br>
    <small>© Rice University，<a href="https://openstax.org/books/introduction-computer-science/pages/6-3-processes-and-concurrency">OpenStax《计算机科学导论》图 6.21</a>，<a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">CC BY-NC-SA 4.0</a></small>
  </figcaption>
</figure>

图中上、下两条时间线分别对应前面例子中的进程 A（P₀）和进程 B（P₁），时间从左向右推进。绿色箭头表示 CPU 正在执行该进程的指令。标有 Idle 的区间表示该进程暂停执行，其间 CPU 可以执行内核代码或另一个进程的指令。

假设 P₀ 刚完成加法，还没来得及将结果写回内存，时钟中断便触发了调度。调度器选中 P₁，于是发生了图中的第一次切换。按照图中的简化模型，内核先将 P₀ 的上下文保存到 PCB₀ 中，其中包括 `RAX` 中的加法结果和 `RIP` 中的下一条指令地址。随后，内核从 PCB₁ 中恢复 P₁ 的上下文，CPU 便从 P₁ 上次暂停的位置继续执行。

第二次切换时，内核将 P₁ 的上下文保存到 PCB₁ 中，再从 PCB₀ 中恢复 P₀ 的上下文。即使 P₁ 在运行期间改写过 `RAX`，此时 `RAX` 中也已恢复了 P₀ 的加法结果。由于 `RIP` 指向的正是那条写回指令，P₀ 接下来就可以直接将结果写入内存。

由于 A 和 B 具有不同的虚拟地址空间，从 A 切换到 B 时，操作系统还需要切换地址转换所使用的页表。否则，即使正确恢复了 B 的程序计数器，CPU 也可能从 A 的地址空间中取出指令。

## 线程

### 资源分配与 CPU 调度

前面讨论的进程具有两方面的职能。一方面，操作系统以进程为单位管理地址空间、打开的文件等资源。另一方面，在单线程模型下，进程也是 CPU 调度的基本单位。

这两种职能可以分开考虑。例如，假设我们需要计算一个很大的数组中所有元素的和。为了利用两个 CPU 核心，可以将数组分成两部分，分别计算各自的部分和，最后再将二者相加。

两个计算过程需要分别记录当前的数组下标和部分和，却完全可以使用同一份数组。也就是说，增加一条执行流，并不要求我们同时为它建立一个新的地址空间。

**线程**（Thread）是进程中的一条执行流。在采用内核级线程的系统中，操作系统可以独立地调度各个线程。此时，进程仍然是资源分配和保护的基本单位，而线程是 CPU 调度的基本单位。

### 线程的共享资源与执行状态

设数组 `a` 共有 $n$ 个元素，两个线程分别调用下面的函数，计算区间 $[0,m)$ 和 $[m,n)$ 内各元素的和，其中 $m = \lfloor n/2 \rfloor$。

```c
long long sum(const int *a, int first, int last) {
    long long result = 0;
    for (int i = first; i < last; ++i)
        result += a[i];
    return result;
}
```

两个线程执行的是同一段代码，参数 `a` 也指向同一个数组。但由于这是两次独立的函数调用，分别有各自的局部变量 `i` 和 `result`。即使一个线程已经执行完毕，另一个线程也可能仍在循环中。

一般而言，同一进程中的线程共享进程的代码、全局数据、堆以及打开的文件等资源。每个线程则有自己的程序计数器、寄存器状态和调用栈。因此，同一进程内的线程切换仍然需要保存和恢复寄存器状态，但通常无须切换地址空间。

<figure style="max-width: 570px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://openstax.org/apps/archive/20260604.144757/resources/ae95aa60f4a50aa44f9540f285789f000545ac8b"
    alt="左侧进程只有一个线程，右侧三个线程共享代码、数据和文件，各有一组寄存器状态和一个栈"
    style="display: block; width: 100%; height: auto; margin: 0 auto; background: white;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    单线程进程与多线程进程<br>
    <small>© Rice University，<a href="https://openstax.org/books/introduction-computer-science/pages/6-3-processes-and-concurrency">OpenStax《计算机科学导论》图 6.19</a>，<a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">CC BY-NC-SA 4.0</a></small>
  </figcaption>
</figure>

函数调用时，线程通常会在栈上分配一段空间，保存这次调用的局部变量、返回地址等信息。这段空间称为**栈帧**（Stack Frame）。

<figure style="max-width: 500px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://upload.wikimedia.org/wikipedia/commons/d/d3/Call_stack_layout.svg"
    alt="DrawSquare 调用 DrawLine 后的栈。上方绿色栈帧属于 DrawLine，下方蓝色栈帧属于 DrawSquare，栈指针指向当前栈顶"
    style="display: block; width: 100%; height: auto; margin: 0 auto; background: white;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    函数调用过程中栈帧的布局示例<br>
    <small><a href="https://commons.wikimedia.org/wiki/File:Call_stack_layout.svg">R. S. Shaw，Wikimedia Commons</a>，公有领域</small>
  </figcaption>
</figure>

图中，`DrawSquare()` 调用 `DrawLine()` 时，前者的蓝色栈帧仍然保留，后者的绿色栈帧位于栈顶。`DrawLine()` 返回时，绿色栈帧被释放，程序根据返回地址继续执行 `DrawSquare()`。

> [!note] 线程栈与地址空间
>
> 各线程的栈位于同一地址空间。若将局部变量的地址传给另一个线程，就要确保它访问该变量时，变量仍在生存期内，并正确处理并发访问。

前面讨论 Shell 等待 `wc` 退出时，我们假设 Shell 只有一个线程。因此，调用 `waitpid()` 的线程一旦阻塞，整个 Shell 就无法继续执行。在多线程进程中，运行、就绪和阻塞描述的是各个线程的状态。一个线程等待子进程退出时，同一进程中的其它就绪线程仍然可以获得 CPU。

在一个逻辑 CPU 上，多个线程可以交替执行，使多个任务在同一段时间内都有所进展，这体现了**并发**（Concurrency）。如果两个线程分别在两个核心上同时执行，则实现了**并行**（Parallelism）。

## 线程同步

### 竞态条件

假设两个线程直接将数组元素累加到同一个全局变量 `result` 上。为便于分析，我们把一次 `result += a[i]` 分为读出旧值、执行加法和写回结果三步。

设 `result` 的初值为 0，线程 A 和 B 分别累加 3 和 5。即使只有一个逻辑 CPU，也可能出现如下执行次序。

| 执行次序 | 线程 A | 线程 B | 内存中的 `result` |
| :---: | :--- | :--- | :---: |
| 1 | 读出 0，计算得 3 | | 0 |
| 2 | 被抢占 | 读出 0，计算得 5 | 0 |
| 3 | | 将 5 写回内存 | 5 |
| 4 | 恢复执行，将 3 写回内存 | | 3 |

线程 A 恢复执行时，寄存器中保存的仍是 3，而 B 已经将内存中的 `result` 改为 5。A 写回 3 后，B 的更新就丢失了。

如果两个线程依次完成累加，无论谁先执行，结果都应为 8。像这样，程序的正确性取决于两个线程执行的相对次序，就出现了**竞态条件**（Race Condition）。

> [!note] C 语言中的数据竞争
>
> 上表采用了简化的指令执行模型。根据 C11 标准草案第 5.1.2.4 节，上述未经同步的累加操作构成**数据竞争**（Data Race），其行为未定义。

### 临界区与互斥锁

要避免丢失更新，必须保证一次累加相对于其它累加操作具有**原子性**（Atomicity）。如果只对写回操作加锁，两个线程仍可能读到同一个旧值。

访问共享资源时需要互斥执行的代码段称为**临界区**（Critical Section）。下面用 POSIX 线程库（Pthreads）中的**互斥锁**（Mutex）保护整个累加操作。

```c
#include <pthread.h>

static long long result = 0;
static pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

void add(int value) {
    pthread_mutex_lock(&m);
    result += value;  // 临界区
    pthread_mutex_unlock(&m);
}
```

假设 A 执行 `add(3)` 时先取得锁 `m`。即使 A 在写回前被抢占，B 也要等到 A 释放锁才能进入临界区。因此，B 执行 `add(5)` 时读到的是 3，最终结果为 8。

<!-- 配图 4｜加锁前后的执行次序。左侧对应上表，突出 A 恢复后用 3 覆盖 5 的过程。右侧画出 A 持锁期间被抢占、B 等待、A 恢复并写回 3 后释放锁、B 读出 3 并写回 8 的过程。 -->

不过，每次累加都获取同一把锁，$n$ 次累加就只能依次进行。在不发生整数溢出的前提下，利用加法结合律，可以将求和写成

$$
\sum_{i=0}^{n-1} a_i
= \sum_{i=0}^{m-1} a_i + \sum_{i=m}^{n-1} a_i.
$$

因此，两个线程可以分别调用 `sum()`，将部分和写入两个不同的变量。主线程用 `pthread_join()` 等待两者结束后再求和，循环内部便无须加锁。
