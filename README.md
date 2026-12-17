# 大模型技术导论结课作业：Temperature 与 Softmax 交互演示

《大模型技术导论》结课作业，主题为「Temperature 与 softmax」。

## 打开方式

直接双击 `index.html` 用浏览器打开即可，无框架、无外部依赖、无需联网。
在线版本：https://leopard-cat77.github.io/large-model/

## 页面内容

- **交互参数 1：温度 T**（0.01–10，对数刻度滑块 + 快捷按钮），实时观察 softmax 概率条变化
- **交互参数 2：各 token 的 logit**（可拖动滑块、可改 token 文字、可增删 token）
- **采样实验**：按当前概率分布随机采样，对比不同温度下输出序列的差异
- **边界演示**：温度→0 时概率塌缩为 one-hot、输出退化为固定选择；温度很大时分布趋于均匀
- 页内包含操作说明、参数含义、数值明细表（含 max-subtraction 防溢出写法）

## 核心公式

p_i = exp(z_i / T) / Σ_j exp(z_j / T)

实现中先减去最大值再取指数，避免低温度下的数值溢出。

> AI生成
