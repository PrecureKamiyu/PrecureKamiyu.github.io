---
layout: post
title: "Hot Chips 2026 上的 Attention 和 FFN 分离"
date: 2026-12-17 12:00:00 +0800
---

看了一下今年 Hot Chips 上 NVIDIA 讲 [Groq LPU 的 slides][lpu]，第 34 页有张图，Attention 在一个 rack 上算，FFN 在另一个 rack 上算。这样的话岂不是每层都要来回跑一趟……

想了一下要传的东西其实很少。KV cache 一直放在 GPU 上，FFN 的参数一直放在 LPU 的 SRAM 里面。假设 batch size 是 1，decode 的时候传过去的就只有一个 hidden state，传回来的向量和它一样大。

随便取一个 hidden size 4096，用 BF16 的话就是 8 KiB。假设带宽是 400 Gbps，来回一共要

$$
\frac{2\times 4096\times 2\times 8}{400\times 10^9}\ \mathrm{s}
\approx 0.33\ \mu\mathrm{s}.
$$

算完发现好像没算到想算的东西。把带宽再乘个 10，算出来就只有 0.033 微秒了，然而发一个空消息过去再等它回我一下也得花时间啊。

比如说 FFN 放在 LPU 上算比在 GPU 上算快 8 微秒，那我想知道的其实是，从 GPU 算完 Attention 到拿到 FFN 的结果，扣掉 LPU 算 FFN 的时间，还剩多少微秒。假如剩 10 微秒，算 40 层反而多花了 80 微秒。

顺便翻了一下 [Spectrum-X][spx] 和 [Thor Ultra][thor]。Thor Ultra 第 8 页有个挺有意思的地方，RDMA Write 的数据可以乱序放到内存里，Write with Immediate 的通知又要按序交付。包走不同的路，后发的先到了就先写进去，至于什么时候能用又是另外一回事了。

[OpenAI 的 slides][openai] 第 21 页也在讨论把模型拆开算的问题，不过拆的是 Prefill、Draft 和 Verify。这里反倒要考虑搬 KV cache 了。

还有个问题，等 LPU 的时候 GPU 当然可以去算别的请求的 Attention。这样两边都能忙起来，但是我这个请求还是得等。挺想看一下第 34 页这个配置在 batch size 为 1 的时候一个 token 到底要多久。

[lpu]: https://hc2026.hotchips.org/assets/program/conference/day2/NV_HC2026_LP30_Final.pdf#page=34
[openai]: https://hc2026.hotchips.org/assets/program/conference/day2/OpenAI%20Jalapeno%20-%20V2%20Final%20-%20HotChips%20_26.pdf#page=21
[spx]: https://hc2026.hotchips.org/assets/program/conference/day2/NV_HC2026_SpectrumX_Shainer.pdf#page=15
[thor]: https://hc2026.hotchips.org/assets/program/conference/day2/Thor%20Ultra%20Ethernet%20NIC%20for%20AI%20and%20HPC%20final.pdf#page=8
