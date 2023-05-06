#### 引言
- 平时推理用的最多是ONNXRuntime，推理引擎的合适调配对推理性能有着至关重要的影响。但是有关于ONNXRuntime参数设置的资料却散落在各个地方，不能形成有效的指导意见。
- 因此，决定在这一篇文章中来梳理一下相关的设置。

#### [`enable_cpu_mem_arena`](https://onnxruntime.ai/docs/api/python/api_summary.html#onnxruntime.SessionOptions.enable_cpu_mem_arena)参数
- 作用：启用CPU上的**memory arena**。Arena可能会为将来预先申请很多内存。如果不想使用它，可以设置为`enable_cpu_mem_area=False`，默认是`True`
- 结论：建议关闭
  - 开启之后，占用内存会剧增（5618.3M >> 5.3M），且持续占用，不释放；推理时间只有大约13%提升

- 测试环境：
    - Python: 3.7.13
    - ONNXRuntime: 1.14.1
- 测试代码（来自[issue 11627](https://github.com/microsoft/onnxruntime/issues/11627)，[enable_cpu_memory_area_example.zip](https://github.com/microsoft/onnxruntime/files/8772315/enable_cpu_memory_area_example.zip)）
    ```python
    # pip install onnxruntime==1.14.1
    # pip install memory_profiler

    import numpy as np
    import onnxruntime as ort
    from memory_profiler import profile


    @profile
    def onnx_prediction(model_path, input_data):
        ort_sess = ort.InferenceSession(model_path, sess_options=sess_options)
        preds = ort_sess.run(output_names=["predictions"],
                             input_feed={"input_1": input_data})[0]
        return preds


    sess_options = ort.SessionOptions()
    sess_options.enable_profiling = True
    sess_options.enable_cpu_mem_arena = False

    input_data = np.load('enable_cpu_memory_area_example/input.npy')
    print(f'input_data shape: {input_data.shape}')
    model_path = 'enable_cpu_memory_area_example/model.onnx'

    onnx_prediction(model_path, input_data)
    ```
- Windows端 | Mac端 | Linux端 测试情况都大致相同
    <details>

    - `enable_cpu_mem_arena=True`
        ```bash
        (demo) PS G:> python .\test_enable_cpu_mem_arena.py
        enable_cpu_mem_arena: True
        input_data shape: (32, 200, 200, 1)
        Filename: .\test_enable_cpu_mem_arena.py

        Line #    Mem usage    Increment  Occurrences   Line Contents
        =============================================================
            7     69.1 MiB     69.1 MiB           1   @profile
            8                                         def onnx_prediction(model_path, input_data):
            9     77.2 MiB      8.1 MiB           1       ort_sess = ort.InferenceSession(model_path, sess_options=sess_options)
            10     77.2 MiB      0.0 MiB           1       preds = ort_sess.run(output_names=["predictions"],
            11   5695.5 MiB   5618.3 MiB           1                            input_feed={"input_1": input_data})[0]
            12   5695.5 MiB      0.0 MiB           1       return preds
        ```
    - `enable_cpu_mem_arena=False`
        ```bash
        (demo) PS G:> python .\test_enable_cpu_mem_arena.py
        enable_cpu_mem_arena: False
        input_data shape: (32, 200, 200, 1)
        Filename: .\test_enable_cpu_mem_arena.py

        Line #    Mem usage    Increment  Occurrences   Line Contents
        =============================================================
            7     69.1 MiB     69.1 MiB           1   @profile
            8                                         def onnx_prediction(model_path, input_data):
            9     76.9 MiB      7.8 MiB           1       ort_sess = ort.InferenceSession(model_path, sess_options=sess_options)
            10     76.9 MiB      0.0 MiB           1       preds = ort_sess.run(output_names=["predictions"],
            11     82.1 MiB      5.3 MiB           1                            input_feed={"input_1": input_data})[0]
            12     82.1 MiB      0.0 MiB           1       return preds
        ```

    </details>

#### 相关资料
- [ONNX Runtime Performance Tuning](https://github.com/microsoft/onnxruntime-openenclave/blob/openenclave-public/docs/ONNX_Runtime_Perf_Tuning.md)