#### 引言
- 平时推理用的最多是ONNXRuntime，推理引擎的合适调配对推理性能有着至关重要的影响。但是有关于ONNXRuntime参数设置的资料却散落在各个地方，不能形成有效的指导意见。
- 因此，决定在这一篇文章中来梳理一下相关的设置。

#### `enable_cpu_mem_arena`参数作用

- 相关[issue 11627](https://github.com/microsoft/onnxruntime/issues/11627)
