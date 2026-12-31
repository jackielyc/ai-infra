# AI Infra Lab

NVIDIA 与华为昇腾训练、推理性能交互实验台。

在线访问 https://jackielyc.github.io/ai-infra/

## 使用

直接打开 index.html，或访问 GitHub Pages。切换训练和推理，调整模型规模、卡数、精度、批大小、序列长度、利用率、算子融合和通信重叠。训练可选择 ZeRO 分片级别，推理可调整 KV 缓存精度和前缀命中率。支持优化预设、硬件参数编辑、基线对比及 CSV 导出。

## 数据与方法

默认数据为解析模型模拟，尚未开展硬件实测。训练使用 6 × 参数量 × token 数估算 FLOPs，推理采用计算与带宽瓶颈模型。显存估算采用理想均匀分片，KV 结构使用简化假设。计算算力、效率、精度倍率、融合及通信系数均为演示假设。昇腾部分规格为可编辑假设，具体支持情况依赖硬件与软件栈。

规格参考 NVIDIA HGX https://docs.nvidia.com/reference-architectures/hgx-ai-factory-h100-h200-b200/components.html 和华为昇腾介绍 https://www.hiascend.com/developer/blog/details/0235195889675735005

技术背景参考 AIInfraGuide 的分布式训练 https://caomaolufei.github.io/AIInfraGuide/distributed/ 和推理优化 https://caomaolufei.github.io/AIInfraGuide/inference/ 。基准测试方法参考 MLCommons https://mlcommons.org/working-groups/benchmarks/ 。

## 导入实测 CSV

必需列为 device、mode、tokens_per_second。可添加模型、精度、卡数、延迟和测试环境等列。导入数据仅在浏览器本地显示，与模拟结果独立。示例格式如下，数值仅为格式示例。

~~~csv
device,mode,tokens_per_second,model,precision
Example,train,1234,7B,bf16
~~~
