---
title: "关于xv6里exec与pipe的相关解释"
description: "在 xv6 中，为什么调用 exec 后，wc 还能从管道读取数据？结合 MIT 6.1810 的代码示例，图解 pipe 如何创建管道、fork 如何复制文件描述符，以及子进程如何用 close 和 dup 重定向标准输入。"
pubDatetime: 2026-12-26T07:00:31.109Z
tags:
  - OS
  - xv6
draft: false
---

我在学习[MIT 6.1810](https://pdos.csail.mit.edu/6.1810/2025/)的过程中最初碰到的比较困难的地方就是这个`pipe`机制和`exec`的理解上。我也看了许多博客，但总感觉没有解释到我能理解的程度。我没有继续去深究，就是继续往下学，现在回过头来看，好像很自然的就明白了。

首先，我还是要陈列一段代码：

```c
int p[2];
char *argv[2];

argv[0] = "wc";
argv[1] = 0;

pipe(p);
if(fork() == 0) {
  close(0);
  dup(p[0]);
  close(p[0]);
  close(p[1]);
  exec("/bin/wc", argv);
} else {
  close(p[0]);
  write(p[1], "hello world\n", 12);
  close(p[1]);
}
```
在讲述这段代码前，首先由如下约定：
1. `fork()`后，对于父进程返回子进程的PID,子进程返回0。
2. 文件描述符（fd）是一个整数，其中：
   1. 0是标准输入。
   2. 1是标准输出。
   3. 2是标准错误。
3. `dup(fd)`的作用是复制一个已有的文件描述符，返回当前最小的空闲文件描述符，使两者指向同一个底层文件对象。
4. `pipe(p)`的作用是创建一个管道，并将两个文件描述符写入数组 p 中：
   1. `p[0]`是读端，用于读取数据。
   2. `p[1]`是写端，用于写入数据。

基于这些约定，我们再看这段代码。

在`pipe(p)`后，我们就在内核空间创建了一个管道：

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/39b9264f-f1a2-492c-a1e8-d87eaf433c60.png"
    alt="调用 pipe(p) 后，xv6 在内核空间创建一个带有读端和写端的管道"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    内核中的管道
  </figcaption>
</figure>

因为fd=0、1、2都已经被占据，因此fd = 3和4成为了新的读端和写端：

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/bb8c91df-800b-462a-bd63-c170df98a0b3.png"
    alt="文件描述符 3 指向管道读端，文件描述符 4 指向管道写端"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    管道两端对应的文件描述符
  </figcaption>
</figure>

`fork()`后，假设父进程的PID为6，子进程的PID为7，大致情形如下：

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/cba0b5d7-975f-45a4-8805-fcafb6e3529c.png"
    alt="父进程（PID 6）和子进程（PID 7）的文件描述符 3 和 4 分别指向同一管道的读端和写端"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    fork 后，父子进程共享同一条管道
  </figcaption>
</figure>

此后，我们单独将fd的部分抽象出来看，首先在子进程里，`close(0)`就是关闭了fd = 0这个读端，`dup(p[0])`就是让fd = 0指向fd = 3所指的读端。接着将fd = 3和4的读写端关闭，只留下fd = 0指向管道的读端，然后`exec()`后，子进程程序被替换成wc，具体流程大致如下：

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/7ee574ad-b51b-42be-a447-cf5252809341.gif"
    alt="子进程用 close 和 dup 将文件描述符 0 指向管道读端，关闭描述符 3 和 4，再调用 exec 运行 wc"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    标准输入重定向后，wc 从管道读取数据
  </figcaption>
</figure>

> [!note]
> 到这里，你可能会对`exec()`具体做了什么有些困惑，我会在下文进行详细讲解的。

之后，就会执行父进程的程序，即关闭fd = 3的读端，写入fd = 4的写端，最后关闭fd = 4的写端。
>[!note]为什么最后要关闭fd = 4的写端呢？
> 因为fd = 4指向管道的写端，如果不关闭，读端就会认为还需要读取内容，程序就会永不停歇。

pipe的机制大概就是如此，现在我要解释`exec()`的做法了。

对于子进程而言，它的程序其实是这样的：

```c
int p[2];
char *argv[2];

argv[0] = "wc";
argv[1] = 0;

pipe(p);
if(fork() == 0) {
  close(0);
  dup(p[0]);
  close(p[0]);
  close(p[1]);
  exec("/bin/wc", argv);
```
当执行到`exec()`的时候，前面在内核空间做的事情是无法改变的，而在执行`exec()`时，整个子进程程序会被替换成[wc.c](https://github.com/mit-pdos/xv6-riscv/blob/riscv/user/wc.c)程序。可以理解为一个工人换了一个说明书进行工作。






