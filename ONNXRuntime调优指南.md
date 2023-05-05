#### 引言
- 平时推理用的最多是ONNXRuntime，推理引擎的合适调配对推理性能有着至关重要的影响。但是有关于ONNXRuntime参数设置的资料却散落在各个地方，不能形成有效的指导意见。
- 因此，决定在这一篇文章中来梳理一下相关的设置。

#### `enable_cpu_mem_arena`参数作用
- Mac端测试情况
    <details>

    - 测试环境：
        - OS： Mac
        - Python: 3.7.13
        - ONNXRuntime: 1.14.1
    - 测试代码（来自[issue 11627](https://github.com/microsoft/onnxruntime/issues/11627)，[enable_cpu_memory_area_example.zip](https://github.com/microsoft/onnxruntime/files/8772315/enable_cpu_memory_area_example.zip)）
        ```python
        import numpy as np
        import onnxruntime as ort
        from memory_profiler import profile


        @profile
        def onnx_prediction(model_path, input_data):
            ort_sess = ort.InferenceSession(model_path)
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
    - 运行结果：
        - `enable_cpu_mem_arena=False`
            ```bash
            (base) ➜  python ✗ python test_enable_cpu_mera.py
            enable_cpu_mem_arena: False
            input_data shape: (32, 200, 200, 1)
            Filename: test_enable_cpu_mera.py

            Line #    Mem usage    Increment  Occurrences   Line Contents
            =============================================================
                9     44.8 MiB     44.8 MiB           1   @profile
                10                                         def onnx_prediction(model_path, input_data):
                11     58.0 MiB     13.2 MiB           1       ort_sess = ort.InferenceSession(model_path)
                12     58.0 MiB      0.0 MiB           1       preds = ort_sess.run(output_names=["predictions"],
                13   5637.0 MiB   5579.0 MiB           1                            input_feed={"input_1": input_data})[0]
                14   5637.0 MiB      0.0 MiB           1       return preds
            ```
        - `enable_cpu_mem_arena=True` 
            ```bash
            (base) ➜  python ✗ python test_enable_cpu_mera.py
            enable_cpu_mem_arena: True
            input_data shape: (32, 200, 200, 1)
            Filename: test_enable_cpu_mera.py

            Line #    Mem usage    Increment  Occurrences   Line Contents
            =============================================================
                9     44.1 MiB     44.1 MiB           1   @profile
                10                                         def onnx_prediction(model_path, input_data):
                11     57.3 MiB     13.2 MiB           1       ort_sess = ort.InferenceSession(model_path)
                12     57.3 MiB      0.0 MiB           1       preds = ort_sess.run(output_names=["predictions"],
                13   4839.5 MiB   4782.1 MiB           1                            input_feed={"input_1": input_data})[0]
                14   4839.5 MiB      0.0 MiB           1       return preds
            ```
    </details>