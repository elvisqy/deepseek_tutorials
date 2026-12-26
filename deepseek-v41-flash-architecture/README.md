# DeepSeek-V4.1-Flash 40 层交互图谱

**[打开交互图谱](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-architecture/)** · [自动播放 7 章导览](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-architecture/?play=1) · [查看高清速记图](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-architecture/overview.svg) · [观看幻灯片版视频](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-architecture/intro.mp4)

模型读完一句话，怎样选出下一个 Token？跟随「新手导览」走过词嵌入、40 层语言主干和输出头。遇到生词，点击下划线就能看解释。

[![DeepSeek-V4.1-Flash 架构速记图，前 20 层为因果编码器，后 20 层为解码器](./overview.svg)](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-architecture/)

## 第一次看，试着回答三个问题

| 想弄懂的问题 | 在图里怎么找 |
| --- | --- |
| 为什么一个 Token 对应 5,120 个数？ | 打开「新手导览」第一讲，点击 Embedding。5,120 是模型配置指定的隐藏维度。 |
| 为什么预填充每轮共 8,192 个 Token，图里却只有 2,042 或 2,048 行？ | 在「40 层分工」里点击「注意力行数」，看 4 张卡怎样分担输入，以及 NPU 0 如何排除填充位置。 |
| 每层实际运行了哪些算子？ | 在「40 层全景」选中 L14，进入「算子拆解」查看输入输出和耗时，再到「P/D 对照」比较预填充与解码。 |

## 数据与版本

架构参考 DeepSeek-V4.1-Flash-1214 的[模型配置](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/main/inference/config.json)和[推理实现](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/main/inference/model.py)。图谱覆盖 L00–L39，另列 Decode 阶段的 3 个 DSpark 草稿层。

算子汇总和 P/D 对照使用 Ascend NPU 0 的全部 40 轮 Prefill 和 257 轮 Decode。算子拆解和时间轴各提供 3 轮示例，保留原始轮号。可以在 L14 切换 Prefill 第 3 轮和第 11 轮，直接对照注意力输入的 2,048 行和 2,042 行。

采样早于 1214 版本发布，无法据此确认权重版本。层号与算子功能根据重复调用、执行顺序和张量形状推断。两阶段负载不同，耗时只描述本次运行。详细口径见图中的「数据说明」。

## 离线使用

打开 [index.html](./index.html)，点击 GitHub 的下载按钮，保存后用新版 Chrome 或 Edge 打开。交互图谱内含算子数据，可以单独使用。也可以分别下载[速记图](./overview.svg)和[入门视频](./intro.mp4)。
