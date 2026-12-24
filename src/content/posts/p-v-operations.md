---
title: "P-V 操作"
description: "介绍信号量的 P、V 两种原子操作，并以两个线程交替输出 ping 和 pong 为例，说明如何确定信号量的初值。"
pubDatetime: 2026-12-24T07:15:44.455Z
tags:
  - OS
  - 信号量
draft: false
---

## P、V 操作的定义

**信号量**（Semaphore）是一种用于进程或线程同步的变量。设信号量 $S$ 的值表示当前可用的资源数。初始化后，只能通过 P、V 两种原子操作改变它的值。

- **P 操作**（wait）。若 $S > 0$，则将 $S$ 减 1。若 $S = 0$，则调用线程阻塞，直到取得一个资源。
- **V 操作**（signal）。将 $S$ 加 1，并唤醒等待该信号量的线程。若没有线程等待，增加的计数仍然保留。

## P、V 操作的伪代码

以下伪代码中，$S$ 按引用传递。锁 $L$ 使检查 $S$ 和将其减 1 这两步具有原子性。

```text
P(S):
    lock(L)
    while S == 0:
        sleep(S, L)
    S = S - 1
    unlock(L)

V(S):
    lock(L)
    S = S + 1
    wakeup(S)
    unlock(L)
```

`sleep(S, L)` 将释放锁和进入等待作为一个原子操作，返回前重新取得锁。`wakeup(S)` 唤醒所有等待 $S$ 的线程。一次 V 操作只增加一个资源，因此各线程醒来后都要用 `while` 重新检查 $S$。

## 例题：两个线程交替执行

设线程 A 和 B 分别循环输出 `ping` 和 `pong`，要求输出序列为 `ping pong ping pong …`。试用 P、V 操作实现这一要求。

**解**　设 $S_A$ 和 $S_B$ 分别表示 A 和 B 当前可以输出的次数。第一次输出应由 A 完成，故取 $S_A = 1$，$S_B = 0$。

<figure style="text-align: center;">
  <img
    src="https://pages.mtu.edu/~shene/NSF-3/e-Book/SEMA/DIAGRAM-ping-pong.jpg"
    alt="线程 A 执行 P(S_A)、输出 ping、执行 V(S_B)，线程 B 执行 P(S_B)、输出 pong、执行 V(S_A)，各自循环"
    width="251"
    height="285"
    style="display: block; margin: 0 auto; height: auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em;">
    图 1　红色方框表示 P 操作，绿色圆圈表示 V 操作。<br>
    <small>图引自 <a href="https://pages.mtu.edu/~shene/NSF-3/e-Book/SEMA/sema-techniques.html">密歇根理工大学《Three Commonly Used Techniques》</a></small>
  </figcaption>
</figure>

即使 B 先运行，也会阻塞在 $P(S_B)$ 处。A 执行 $P(S_A)$ 后，$S_A$ 变为 0。A 输出 `ping`，再执行 $V(S_B)$，使 B 可以输出一次 `pong`。

若 A 立即开始下一轮循环，它就会阻塞在 $P(S_A)$ 处。只有 B 输出 `pong` 并执行 $V(S_A)$ 后，A 才能再次输出 `ping`。如此反复，两个线程便严格交替输出。

若初值均为 0，两个线程都会在第一次执行 P 操作时阻塞。若初值均为 1，则 B 可能先输出 `pong`。
