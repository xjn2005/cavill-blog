---
title: "CPU 调度"
description: "平均等待时间从 5 降到 2.75，为什么有个进程反而多等了 8 个时间单位？用同一组进程的动态甘特图对比 FCFS、SJF、SRTF 和时间片轮转（RR），再看多级反馈队列（MLFQ）如何调整进程优先级。"
pubDatetime: 2026-12-21T12:13:51.877Z
tags:
  - OS
  - CPU 调度算法
draft: false
---

几乎所有程序都有某种交替的 CPU 运算与等待某种 I/O 的周期。（甚至从内存中简单读取数据，相对于 CPU 速度来说也需要很长时间。）

如果不允许其它进程在等待I/O过程中占用CPU，那么CPU将会面临一段时间的空置，这段时间就没有被用起来，很浪费。因此，调度系统允许一个进程在另一个进程等待 I/O 时占用 CPU，从而充分利用原本会浪费掉的 CPU 周期。每当 CPU 空闲时，CPU 调度器的任务是从就绪队列中选择另一个进程来继续运行。

这样一来，我们面对的挑战就是如何让CPU的调度既高效又公平。遗憾的是，并没有一个统一的标准，高效和公平的偏重，往往因实际需求而定。

为了在具体场景下做取舍，操作系统通常用以下尺度来衡量一个调度器的表现。有意思的是，这些指标之间往往是互相矛盾的：

- CPU 利用率（CPU Utilization）与吞吐量（Throughput）：代表“高效”。CPU 越忙、单位时间内跑完的任务越多，系统吞吐量就越高。这对后台批处理服务器最重要。
- 周转时间（Turnaround Time）：从任务提交到完成所经历的总时间，包括在就绪队列中等待、占用 CPU 和等待 I/O 的时间。
  - 周转时间 $= \text{完成时刻} - \text{到达时刻}$
  - 周转时间 $= \text{等待时间} + \text{CPU 执行时间}$
- 响应时间（Response Time）：从用户敲下键盘或点击鼠标，到系统第一次给出反馈的时间。
- 公平性（Fairness）：确保每个进程都能分到合理的 CPU 时间，不会出现某个低优先级任务永远排不到队的“饥饿（Starvation）”现象。

> [!note] 就绪和等待有什么区别？
> 就绪的进程只差 CPU 就能运行。处于等待状态（也叫阻塞状态）的进程还得等某个事件发生，比如磁盘读完数据。即使这时 CPU 空闲，它也没法继续运行。

CPU 调度器什么时候可以介入呢？通常有四种情况。

1. 一个进程从运行状态切换为等待状态时（通常是由于 I/O 请求）
2. 一个进程从等待状态转变为就绪状态
3. 一个进程从运行状态切换到就绪状态（如中断）
4. 一个进程终止或完成

> [!info] 为什么 I/O 请求和中断会导致状态切换？
> 比如，进程发起一次阻塞式读取，数据还没准备好，它就从运行状态转入等待状态。磁盘读完数据后，会通过中断通知操作系统，操作系统再把这个进程放回就绪队列。
>
> 时钟中断也可能触发调度。比如，当前进程用完了时间片，调度器可以把它放回就绪队列，让另一个进程运行。中断发生时，操作系统也可以在处理完中断后继续运行原来的进程。

如果调度器只在第 1 种和第 4 种情况下才调度，这就叫非抢占式调度（Non-preemptive），否则就叫抢占式调度（Preemptive）。

> [!example]
> 为了便于讲解，后面都用这四个进程来举例。
>
> 假设只有一个 CPU，每个进程只需要完成一段计算，中途不需要等待 I/O。我们也忽略进程切换的开销。
>
> | 进程 | 到达时刻 | CPU 执行时间（Burst Time） |
> | :--- | :------: | :------------------------: |
> | P1   |    0     |             7              |
> | P2   |    2     |             4              |
> | P3   |    3     |             1              |
> | P4   |    5     |             3              |

## 非抢占式调度

在非抢占式调度中，即使有其他进程就绪，调度器也会等当前进程完成或进入等待状态，才把 CPU 交给下一个进程。
非抢占式调度算法最典型的两个例子：

- 先到先服务（FCFS）算法：调度顺序严格依据进程的到达时间，最先进入就绪队列的进程将最先获得 CPU 资源并运行至完成。
- 最短作业优先（SJF）算法：每次调度时，从就绪队列中选出预计下一段 CPU 执行时间最短的进程。

通常来说，所有非抢占式调度都以此运行：

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/0d3028ab-ccc4-41ad-a39f-c1d117650358.png"
    alt="非抢占式调度"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    非抢占式调度
  </figcaption>
</figure>

FCFS 非常简单——就是一个先进先出队列，就像顾客在银行或邮局、或是复印机前排队等待一样。
<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/903be0ba-a11a-4141-ba2e-d0ef03f460af.gif"
    alt="FCFS 先来先服务调度甘特图"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    先来先服务（FCFS）
  </figcaption>
</figure>

SJF 实则也不困难，调度顺序严格依据进程的执行时间。但依然需要依照到达顺序，假使第一个到达的是执行时间长的进程，那也必须等这个进程执行完，在这之间到达的进程才会依照执行时间的长短进行排序。

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/ed04dafa-677b-48b3-8cf7-8dbb44e1e7fe.gif"
    alt="SJF 最短作业优先调度甘特图"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    最短作业优先（SJF）
  </figcaption>
</figure>

> [!note] 平均等待时间是怎么算出来的？
> 上面两张动图右侧的**平均等待时间**，反映了每个进程平均要在就绪队列里排多久的队。在这两个非抢占式调度的例子里，用开始运行的时刻减去到达时刻，就能算出每个进程的等待时间。
>
> 拿 `P3` 来说，它在时刻 3 到达。按 FCFS，它要等到时刻 11 才能运行，等了 8 个时间单位。按 SJF，它在时刻 7 就能运行，只等了 4 个时间单位。
>
> 按 `P1`、`P2`、`P3`、`P4` 的顺序列出各自的等待时间，再求平均值。
>
> - FCFS：$(0 + 5 + 8 + 7) / 4 = 5$ 个时间单位。
> - SJF：$(0 + 9 + 4 + 3) / 4 = 4$ 个时间单位。

> [!info] 操作系统怎么知道一个进程要运行多久？
> 在复印机前，我们可以自己查看，那么在操作系统里，我们是否也可以如此轻易地得知进程运行时间呢？
>
> 遗憾的是，通常我们事先并不知道。好在同一个进程往往要反复做类似的事情。既然如此，不妨看看它前几次各用了多久，估计一下这次的用时。一个常用的办法是[指数平均法](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/6_CPU_Scheduling.html)（Exponential Averaging）。
>
> $$
> \tau_{n+1}=\alpha t_n+(1-\alpha)\tau_n
> $$
>
> $t_n$ 是第 $n$ 段 CPU Burst 的实际用时，$\tau_n$ 是我们先前对它的估计，$\tau_{n+1}$ 便是对下一段用时的估计。$\alpha$ 取值在 0 和 1 之间，越接近 1，就越看重最近一次的实际用时。
>
> 比如，我原先估计这次要用 6 ms，结果只用了 2 ms。取 $\alpha=0.5$，下次就估计为 $0.5\times 2+0.5\times 6=4$ ms。假使下次依然只用了 2 ms，再下一次的估计就变成了 3 ms。

## 抢占式调度

而在抢占式调度中，只要发生时间片耗尽或更高优先级进程就绪等事件，调度器就会直接打断当前正在运行的进程，强行收回控制权并将 CPU 交给下一个进程。

抢占式调度的典型示例是：

- 最短剩余时间优先（SRTF）算法。
- 时间片轮转（RR）算法。

通常来说，所有抢占式调度都以此运行：

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/97003b24-fc4c-44bc-bdc6-5102e1ee9de8.png"
    alt="抢占式调度"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    抢占式调度
  </figcaption>
</figure>

SRTF的执行步骤相较于前两个算法会稍显复杂一些：

1. 从就绪队列中挑选预计执行时间最短的进程投入运行。
2. 每当有新进程到达就绪队列时，立即将其所需总时间与当前运行进程的剩余时间对比；若新进程更短，则立刻抢占 CPU，原进程退回就绪队列。
3. 当前进程运行完毕后，再次从就绪队列中选出剩余时间最短的进程接管 CPU，直至所有进程执行结束。

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/86da35d1-7999-4f12-a432-04e96e9ce06d.gif"
    alt="最短剩余时间优先甘特图"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    最短剩余时间优先（SRTF）
  </figcaption>
</figure>

> [!note] SRTF 的平均等待时间怎么算？
>
> 如果一个进程被抢占了好几次，逐段相加就有些麻烦了。好在这个例子里，进程从到达到完成，要么在运行，要么在就绪队列里等待。因此，只要从这段时间里扣掉它实际占用 CPU 的时间，就能算出它一共等了多久。
>
> **等待时间 = 完成时刻 − 到达时刻 − CPU 执行时间**
>
> | 进程 | 运行时段     | 等待时间         |
> | :--- | :----------- | :--------------- |
> | P1   | 0～2、10～15 | $15 - 0 - 7 = 8$ |
> | P2   | 2～3、4～7   | $7 - 2 - 4 = 1$  |
> | P3   | 3～4         | $4 - 3 - 1 = 0$  |
> | P4   | 7～10        | $10 - 5 - 3 = 2$ |
>
> 所以，SRTF 的平均等待时间为 $(8 + 1 + 0 + 2) / 4 = 2.75$ 个时间单位。

RR算法的抢占思路与 SRTF 类似，但它不再比较任务的剩余时间，而是引入了一个新概念——时间片（Time Quantum，记为 $q$），将所有就绪进程排成一个先进先出（FIFO）的队列，让它们轮流使用 CPU：

1. 每当有新进程到达，直接排在就绪队列的队尾。
2. 调度器每次只从就绪队列的队首取出一个进程，分配给它最多一个时间片 $q$ 的 CPU 时间。
3. 到期切换或提前结束：
   - 如果进程在时间片 $q$ 内提前运行结束（或因等待 I/O 阻塞），它会立刻让出 CPU，调度器马上调入下一个队首进程。
   - 如果时间片 $q$ 用完时进程还没跑完，时钟中断会强行打断它，将它重新放回就绪队列的队尾排队，然后把 CPU 交给新的队首进程。
4. 重复上述步骤，直到所有进程运行完毕。

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/d07fd8c6-45a3-40ee-9d4d-2ebbc5fc6c5a.gif"
    alt="时间片轮转（RR）算法甘特图"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    时间片轮转（RR）算法
  </figcaption>
</figure>

> [!note] RR 的平均等待时间怎么算？
> 这次 `P1` 一共用了四次 CPU，分别在时刻 2、6、13 回去排队。把这三段等待时间加起来，便有
>
> $$
> (4-2)+(11-6)+(14-13)=8
> $$
>
> 当然，用前面的公式就省事多了。沿着甘特图从右往左看，找到每个进程最后一次运行结束的时刻即可。
>
> | 进程 | 完成时刻 | 等待时间         |
> | :--- | :------: | :--------------- |
> | P1   |    15    | $15 - 0 - 7 = 8$ |
> | P2   |    9     | $9 - 2 - 4 = 3$  |
> | P3   |    7     | $7 - 3 - 1 = 3$  |
> | P4   |    14    | $14 - 5 - 3 = 6$ |
>
> 所以，RR 的平均等待时间为 $(8 + 3 + 3 + 6) / 4 = 5$ 个时间单位。

尽管上述算法都基本符合人的直觉，但仍各有各的问题，非抢占式受限于长作业的阻塞（FCFS [护航效应](https://www.bohrium.com/sciencepedia/feynman/keyword/convoy_effect)）和短作业偏置而造成的饥饿。**抢占式**虽能及时打断，却要为频繁上下文切换付出开销，且 SRTF 仍困于执行时长不可知、RR 则难兼顾时间片与吞吐。

因此现代通用操作系统更常采用**抢占式、动态优先级的调度思路**，其中最经典的代表就是**多级反馈队列（MLFQ）**：

- 维护多条优先级不同的就绪队列，调度器始终优先从最高非空队列取进程。高层常用较短的时间片（RR），底层时间片更长（甚至退化为 FCFS）。
- 进程若用完当前层的时间片仍未结束，就降到下一级队列，让短任务和交互任务留在高优先级。
- 每隔一段时间将所有进程统一放回最高优先级队列，避免低优先级任务长期饿死，也顺便应对阶段性切换为 I/O 密集型的程序。

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/2d557aa2-ba81-43ad-b530-92a56dbb229a.gif"
    alt="多级反馈队列（MLFQ）"
    style="display: block; width: 100%; height: auto; margin: 0 auto;"
  >
  <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
    多级反馈队列（MLFQ）算法
  </figcaption>
</figure>

> [!info] 假使进程没有用完时间片呢？
> 前面我们提到，假使一个进程用完了当前层的时间片仍未运行结束，就会被降到下一级队列。那么，假使它没有用完时间片就主动让出了 CPU 呢？
>
> 直觉上，我们似乎应该让它留在原来的队列中。毕竟，这很可能是一个频繁进行 I/O 操作的进程，而我们恰好希望这类进程能够得到及时的响应。
>
> 但这样一来，就有一个很有意思的问题了。假使我事先知道时间片的大小为 8 ms，那么我只需要让我的程序每运行 7 ms 就发起一次 I/O 请求，岂不是就能一直享有最高的优先级了？
>
> <figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
>   <img
>     src="https://picgocloud.com/m/22b2jxrd/9be2bd81-7def-4f5d-9894-57c1165d634c.gif"
>     alt="进程在 Q0 运行 7 ms 后发起 I/O，返回时又获得完整的 8 ms 时间片"
>     style="display: block; width: 100%; height: auto; margin: 0 auto;"
>   >
>   <figcaption style="margin-top: 0.5rem; font-size: 0.9em; opacity: 0.75;">
>     I/O 完成后，进程回到 Q0，时间片重置为 8 ms
>   </figcaption>
> </figure>
>
> 解决这个问题的办法倒也很简单。我们只需要记录一个进程在当前优先级下**累计使用的 CPU 时间**，无论它在此期间主动让出了多少次 CPU，一旦用完了这一层所分配的时间配额，就将其降到下一级队列。

至于多核的情况，详见[OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-multi.pdf)，相信在理解本文的基础上再阅读会好许多。
