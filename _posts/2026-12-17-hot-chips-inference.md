---
layout: post
title: "Hot Chips 2026 阅读笔记"
date: 2026-12-17 12:00:00 +0800
---

[Hot Chips 2026](https://hc2026.hotchips.org/) 的 slides 都可以下了。挑了几份看，记一下觉得有意思的地方。页码按 PDF 的算。

## [Google TPU 8i 和 8t][tpu]

第 8 页把 RL sampling 和 inference 放在一起，想了一下确实如此。比如说给同一道数学题采样 16 个解，光是把这 16 个解写完就要做半天的 autoregressive decoding。虽然我是在训练模型……

8i 的 BoardFly 在第 10 页。一个 tray 上 4 个 TPU，8 个 tray 组成一个 group，最多 36 个 group，于是一个 pod 有 1152 个 TPU。图上有两处写了 fully connected，一处是 group 内的 tray 之间，一处是 group 之间。这样就看得懂为什么下面又写了最多 7 hops。到了对方的 group 还得走到具体的那颗 TPU 上。

第 11 页讲 Collective Acceleration Engine，放在 inter-chip interconnect 的 I/O die 上。做 collective 的时候可以少在封装里面走一段路，还可以省掉对 HBM 的访问。这里写的 5 倍是 on-chip latency。

8t 一个 Superpod 有 9600 颗芯片。第 16 页讲可靠性，甚至会趁空闲的时候在芯片上跑 unit test。随便算一下，假如每颗芯片平均十年出一次故障，独立且故障率恒定，那这一堆芯片平均隔九个多小时就会有一颗出故障。当然出一次故障和整个 job 得从 checkpoint 重来一次之间还有很大的区别。

## [Intel Crescent Island][intel]

第 12 页把 Bytes Held 和 Bytes Read Per Token 画在一起。从 Llama 2 70B 到 Kimi K2 1T，按 Intel 选的模型配置和精度，前者变成了 7.5 倍，后者反而只有原来的 1/4.4。这里算的是权重。MoE 的参数都得找地方放，算一个 token 只用到其中几个 expert。

不过一次 decode 一整个 batch 呢？假设有 64 个 expert，每个 token 均匀随机选两个不同的 expert。一个给定的 expert 没被选到的概率是 62/64。假设 token 之间独立，batch size 为 128 的时候，至少被选到一次的 expert 数目的期望是

$$
64\left(1-\left(\frac{62}{64}\right)^{128}\right)\approx 62.9.
$$

几乎全读了一遍！而且一共只有 256 次选择，平均下来一个 expert 也就分到 4 个 token。以后看到 MoE 的 batch size 得想一下具体是哪个矩阵乘法的 batch size。

## [OpenAI Jalapeño][openai]

第 23 页也算了一笔账。128 颗芯片的 HBM 带宽加起来有 1 PB/s 以上，1T 参数每个 4 bit，一共 0.5 TB，于是一秒钟能把整个模型读 2000 多遍。下面紧接着写实际离这个数远得很……

第 24 页举的例子里面我觉得最好理解的是 global memory fence。各个 core 独立往前跑，跑着跑着进度就不一样了，到要同步的时候快的那几个就得等。第 30 页再看 Gluon 的编程模型，一个 physical core 当成一个 thread block 来写，跨 core 的部分有专门的 collective。

另外第 19–21 页把一次请求拆成 Prefill、Draft 和 Speculative Verification。Draft model 很小，batch size 又小，这时候一次通信的延迟就很显眼。Verify 可以把猜出来的好几个位置一起算。假如给这几件事各买一种芯片，还得考虑请求变了以后这几种芯片的数量配比对不对，以及 KV cache 怎么搬。

## [NVIDIA Groq 3 LPU][lpu]

第 14–20 页最好连着翻，是同一个例子。第 0 个 cycle 从 MEM2 读一个操作数，第 1 个 cycle 从 MEM4 读另一个，第 3 个 cycle 在 ALU1 做加法。后面把另外一个计算的时间表也填进去。想象一下写程序的时候连加数哪一拍经过加法器都知道。

那有分支怎么办？第 32 页画了几段事先排好时间的 basic block，运行时根据数据选一段走。静态调度和动态选择走哪条分支倒是没什么矛盾。

第 34 页把 Attention 放在 Rubin GPU 上算，FFN 放在另一个 rack 的 LPU 上算。KV cache 留在 GPU 上，FFN 的权重留在 LPU 的 SRAM 里。假设 batch size 为 1，hidden size 4096，BF16 的 hidden state 只有 8 KiB。按 400 Gbps 算，一来一回把这些字节送上线路只要 0.33 微秒。

算完发现好像没算到想算的东西。带宽乘个 10 就变成 0.033 微秒了，然而发个空消息过去再等它回我一下也得花时间啊。挺想看一下这里一次往返的 latency。

## [AMD MI400 System Architecture][amd]

Helios 的图在第 9 页。一个 rack 里 18 个 compute tray，72 个 GPU，12 个 scale-up switch。每个 GPU 单方向 1.8 TB/s。第 12 页画的是一个 GPU 怎么 load/store 另一个 GPU 的 HBM 里的 buffer。

第 18、19 页有个区别。断一条 link 只影响本地的 virtual pod，坏一个 switch 则所有 virtual pod 都受影响。后面这种情况下 DMA 会把流量重新分到剩下的 11 个 switch 上，GPU 上的 workgroup 发出的访存请求却要软件帮忙重新分配。看到这里有点好奇软件具体要改什么，已经发出去的 load 又怎么办？

## [NVIDIA Spectrum-X][spx]

第 15–19 页讲 Multiplane。数据本来就在几个平面上同时传，坏掉一路，剩下的几路还可以继续传。第 18 页的例子里，检测故障花了 2.68 ms，这段时间还有 90% 的 RDMA 带宽。

如果我在等一次 All-to-All 结束，恰好还有一个包在坏掉的那条路上呢？光看这张带宽随时间变化的图好像看不出来这次 All-to-All 要等多久。

## [Broadcom Thor Ultra][thor]

第 8 页有一张表，正好记一下。可以逐包选路，最多往 8 个 plane 上发。后发的包先到了，RDMA Write 和 RDMA Read 的 response 都可以先把数据写到对应的位置。Write with Immediate 的通知仍然要按序交付。Send、Read Request 和 Atomic 也有顺序要求。

第 18 页差点把图看错了。两台机器，每台 8 张 GPU，All-Reduce 跑到 383.93 GB/s，All-to-All 只跑到 84.62 GB/s。再看右边一列，给这两个操作算的上限分别是 400 GB/s 和 93 GB/s。后者也跑到了上限的 91%。这两个峰值分别是在 2 GB 和 8 GB 测到的。前面算的 8 KiB 得往图的左边找很远……

## [NVIDIA BlueField-4][bf]

第 24 页给 KV cache 分了好几层。正在用的在 GPU HBM 里，放不下的可以暂存在主存，本地存储留着以后可能复用的，冷的或者需要共享的还可以放到网络另一头。

于是 prefix cache hit 了以后还要决定一下要不要用。比如命中了 1 GiB 的 KV，假设能以 50 GB/s 的速度取回来，也要 21.5 ms。如果重新做一遍 prefill 只要 15 ms，那就尴尬了。当然如果请求还在排队的时候就知道命中了，倒是可以先把它读回来。这里调度器得知道的事情还挺多的……

[amd]: https://hc2026.hotchips.org/assets/program/conference/day1/FINAL_AMD%20MI400_System_Arch_Hot_Chips_2026.pdf#page=9
[spx]: https://hc2026.hotchips.org/assets/program/conference/day2/NV_HC2026_SpectrumX_Shainer.pdf#page=15
[thor]: https://hc2026.hotchips.org/assets/program/conference/day2/Thor%20Ultra%20Ethernet%20NIC%20for%20AI%20and%20HPC%20final.pdf#page=8
[bf]: https://hc2026.hotchips.org/assets/program/conference/day2/NV_HC2026_BlueField-4_For_Presenting.pdf#page=24
[tpu]: https://hc2026.hotchips.org/assets/program/conference/day2/HotChips2026GoogleTPU8FinalFix.pdf#page=8
[lpu]: https://hc2026.hotchips.org/assets/program/conference/day2/NV_HC2026_LP30_Final.pdf#page=14
[openai]: https://hc2026.hotchips.org/assets/program/conference/day2/OpenAI%20Jalapeno%20-%20V2%20Final%20-%20HotChips%20_26.pdf#page=19
[intel]: https://hc2026.hotchips.org/assets/program/conference/day1/FINAL_Intel%20Crescent%20Island%20GPU%20Hot%20Chips%202026.pdf#page=12
