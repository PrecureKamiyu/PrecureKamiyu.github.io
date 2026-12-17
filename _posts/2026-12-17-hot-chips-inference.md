---
layout: post
title: "Hot Chips 2026 随记：为了算一次 FFN，值得跨机架跑一趟吗？"
date: 2026-12-17 12:00:00 +0800
---

今年 Hot Chips 有两页 slides 很适合放在一起看。先翻到 [NVIDIA LPU 的第 34 页][lpu]。在这张图里，生成一个 token 的过程中，数据要在两个机架之间来回跑很多趟。

Rubin GPU 负责长上下文的 attention，KV cache 留在 GPU 的显存里。另一个机架里的 Groq LPU 负责前馈网络（FFN），权重放在片上 SRAM 里。两边各自守着一大块数据，每次过网的只是中间激活值。

再看 [OpenAI Jalapeño 的第 21 页][openai]。如果把 prefill、草稿生成和验证分给不同的芯片，阶段之间就得搬运或共享 KV cache。如果让一颗芯片都做，随着工作负载变化，芯片上总有一部分计算单元可能闲着。

这两张图切分模型的位置不同，算账的方法倒是一样。**切一刀以后，每生成一个 token，要搬多少数据，又得等多少次？**

## 8 KiB 能花多长时间？

假设一次只处理一个 token，隐藏维度是 4096，每个元素占 2 字节。发给 FFN 的向量只有 8 KiB。在一条 400 Gb/s 的链路上，把这些字节送上线路只要约 0.16 微秒。结果同样大，来回加起来也只有 0.33 微秒。

但下一层 attention 要等 FFN 的结果。哪怕链路空着，发起传输、经过交换机、通知对端数据就绪都要时间。能和其他计算重叠的部分可以扣掉，剩下的等待会逐层累积。

举个假想的例子。把 FFN 放到 LPU 上，每层能省 8 微秒计算。假设有 40 层需要这样的往返。

| 每层无法隐藏的通信与同步时间 | 生成一个 token 的耗时变化 |
| --- | --- |
| 6 微秒 | 快了 80 微秒 |
| 8 微秒 | 刚好打平 |
| 10 微秒 | 慢了 80 微秒 |

## 最后一个包到哪儿了？

这也是我读完芯片报告又去翻网络报告的原因。[Spectrum-X 第 15–19 页][spx]画出了多条并行路径。[Broadcom Thor Ultra 第 8–9 页][thor]则展示了接收端要处理的一个细节。假如第 2 个包先到了，网卡可以把 RDMA Write 的数据直接写进对应的位置。此时第 1 个包留下的空缺还在，消费者仍得等完整的数据就绪。

如果能拿到一次推理的 trace，我最想在上面标出三个时刻：GPU 算完 attention、远端 FFN 算完、GPU 真正开始下一层。再和全程跑在 GPU 上的版本对照，看看最慢的那 1% 的 token，时间到底花在了哪里。

[lpu]: https://hc2026.hotchips.org/assets/program/conference/day2/NV_HC2026_LP30_Final.pdf#page=34
[openai]: https://hc2026.hotchips.org/assets/program/conference/day2/OpenAI%20Jalapeno%20-%20V2%20Final%20-%20HotChips%20_26.pdf#page=21
[spx]: https://hc2026.hotchips.org/assets/program/conference/day2/NV_HC2026_SpectrumX_Shainer.pdf#page=15
[thor]: https://hc2026.hotchips.org/assets/program/conference/day2/Thor%20Ultra%20Ethernet%20NIC%20for%20AI%20and%20HPC%20final.pdf#page=8
