# DeepSeek Tutorials

DeepSeek 模型运行机制与推理优化的可视化教程集合。

## 互动游戏

[鲸游山海 · DeepSeek V4.1 Flash 彩墨卷](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-game/) 将模型推理流程拆成六关、30 道互动题。跟随灵鲸走过稀疏注意力、专家路由和投机解码，最后挑战 Ascend 1P1D 部署。[查看玩法与离线版](./deepseek-v41-flash-game/)

## 教程

- [DeepSeek-V4.1-Flash 40 层交互图谱](https://elvisqy.github.io/deepseek_tutorials/deepseek-v41-flash-architecture/) 从一个 Token 的生成开始，逐层查看注意力、专家路由与算子耗时，切换预填充和解码，对照 NPU 0 的实测记录。[速记图、入门视频与离线版](./deepseek-v41-flash-architecture/)
- [SWA Replay 流程](./swa-bound-replay/)：以动态流程说明 DeepSeek V4.1-Flash 在 Replay 开启和关闭时的窗口计算、缓存命中、逐层 SWA 恢复以及双缓存命中边界。
- [Static Kernel 与 Super Kernel](./static-super-kernel/)：从 ACLGraph、npugraph_ex、固定 shape 与连续子图融合出发，说明两类 kernel 优化的执行过程、适用边界、验证方式与 A/B 观测方法。

## 阅读方式

每个教程都提供自包含的 `index.html`。字体、样式和交互逻辑已经内嵌，下载后可以直接使用浏览器打开，不依赖额外资源文件。

## 目录约定

```text
deepseek_tutorials/
└── <tutorial-name>/
    ├── index.html
    └── README.md
```
