# llm-inference-journey

> 用一年时间，把自己练成一个真正能扛住线上流量的大模型推理工程师。

这个仓库不是简历，是工作台。笔记、实验、复盘都在这里公开生长——因为能被别人挑错，是进步最快的方式。

**起点**：2026-12　　**终点**：2027-12

---

## 一年后，我应该能独立做到这些

写可验证的，不写「熟练掌握」。

- [ ] 给一个模型 + 一张卡 + 一个 QPS 目标，能算出跑不跑得动、瓶颈在哪、要几张卡
- [ ] 看到一份 TTFT / TPOT 曲线，能定位到是算子、调度、显存还是通信的问题
- [ ] 能自己写 Triton kernel，在同等精度下跑赢参考实现
- [ ] 能说清 vLLM / SGLang / TensorRT-LLM 三者调度策略的差异与取舍
- [ ] 能做 PD 分离的容量规划，并用数据说明分离到底赚了什么、付出了什么
- [ ] 至少一个 PR 被主流推理框架合入
- [ ] 在真实压测下把服务的单位 token 成本降下来，且能给出归因

---

## 能力地图

推理这一行，本质是**在四个约束之间做交换**：算力、显存带宽、显存容量、延迟。

| 域 | 要啃的东西 | 核心问题 |
|---|---|---|
| **数值与精度** | dtype、量化（INT8 / FP8 / INT4）、AWQ / GPTQ / SmoothQuant、精度-吞吐权衡 | 少算一点，掉多少精度？ |
| **计算与 Kernel** | CUDA 编程模型、occupancy、Triton、FlashAttention、算子融合、CUDA Graphs | 这次运算卡在算力还是带宽？ |
| **内存与缓存** | KV cache、PagedAttention、prefix caching、offload、显存碎片 | 显存里每一 MB 该放什么？ |
| **调度与批处理** | continuous batching、chunked prefill、speculative decoding、抢占与重算 | 排队顺序决定吞吐，怎么排最优？ |
| **分布式与通信** | TP / PP / EP、NCCL、通信-计算重叠、拓扑感知 | 多卡是加速，还是互相拖累？ |
| **服务与观测** | PD 分离、路由与负载均衡、SLO、tracing、容量规划、故障排查 | 线上抖了，怎么在五分钟内找到原因？ |

---

## 一年怎么走

不排到周，排到季度——计划太细一定崩。

| 季度 | 主题 | 交付物 |
|---|---|---|
| Q1 | 打地基：推理数学 + 框架解剖 | roofline / KV cache 容量计算器；vLLM 架构精读笔记 |
| Q2 | 下沉到 kernel | 一个 Triton 写的 paged decode kernel + 对比基准 |
| Q3 | 系统层：调度与并行 | 调度策略横向压测报告；PD 分离容量规划 |
| Q4 | 生产化与影响力 | 端到端性能归因方法论；被合入的 upstream PR |

---

## 目录约定

先约定，用到再建。空目录不占地方，但会分散注意力。

```
notes/        学习笔记，文件名带日期：2027-01-15-kv-cache.md
projects/     项目复盘，一个项目一个目录，内含 README
experiments/  带数字的实验记录，脚本、配置、原始数据都进这里
```

三条规矩：

1. **笔记必须写「我原来以为 / 实际是什么」**——只记结论的笔记，三个月后自己都看不懂
2. **任何性能结论必须带数字和测试条件**——「快了很多」不是结论
3. **复盘必须写「如果重来」**——不复盘的失败等于没发生

---

## 进度

| 月份 | 笔记 | 实验 | 复盘 | 一句话 |
|---|---|---|---|---|
| 2026-12 | | | | 开篇 |

---

## 已有的弹药

这些不是空想，是已经在手上的东西：

- [vllm-scheduler-bench](https://github.com/Willowkk/vllm-scheduler-bench) — 调度器横向压测，Q3 的主战场
- [mini-kernel-verifier](https://github.com/Willowkk/mini-kernel-verifier) — 算子验证与性能回归，Q2 的脚手架
- [ltx-trace-viewer](https://github.com/Willowkk/ltx-trace-viewer) — 推理时间线可视化，Q4 观测性的底子
- [grafana-collector](https://github.com/Willowkk/grafana-collector) — 指标采集，服务化的基础设施

---

## 节奏

- 每周至少一篇笔记。写不动就写半篇，但不许断
- 每月一次复盘，允许写「这个月白干了」
- 不追求好看，追求**半年后回看仍然有用**
