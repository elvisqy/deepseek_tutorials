# DeepSeek V4.1-Flash 2P1D 供给与解码时延分析

[在线阅读](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-2p1d/) · [查看 HTML 文件](./index.html)

在 128K 输入、1K 输出、约 90% 前缀复用和 KV 池化条件下，对比 240、250、272 三档并发的压测结果。并发增加时，为什么首个 token 的等待时间变长，TPOT 却保持在约 15.1 ms？两台 Prefill 合计每秒交付 10.37 个请求，能让 Decode 保持多大的批量？

- [三轮对比](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-2p1d/#evidence)可切换并发，查看 TTFT 和 TPOT 的实测值与目标区间。
- [供给分析](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-2p1d/#supply)把请求速率换算为输入计算量和解码在途请求数。
- [负载测算](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-2p1d/#calc)可调整供给速率和假设的 TPOT，查看每个 DP 的平均在途请求数。测算结果不代表实测的批量与时延曲线。

下载 `index.html` 后可直接用浏览器离线打开。报告中的数据、图表和交互均包含在这一个文件里。
