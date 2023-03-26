#### 打包环境
- `OS`: Windows11
- `Python`: 3.8.10
- `rapidocr_onnxruntime`: 1.2.0
- `nuitka`: 1.5.3
- `onnxruntime`: 1.14.0

#### 打包步骤
1. 安装`Nuitka`
    ```bash
    pip install nuitka
    ```
   注：第一次安装会自动下载mingw和ccache，也可以手动配置，自行某度。
2. 修改`rapidocr-onnxruntime`源码（修改后可以将所有依赖打包进文件）
   - 进入`rapidocr-onnxruntime`安装位置，一般在`Lib\site-packages\rapidocr_onnxruntime`或者你设置的虚拟环境下。
   - 用编辑器打开`rapid_ocr_api.py`，对**39-52行**进行修改，如下图： 
    ![image](https://user-images.githubusercontent.com/28639377/227765049-357c6670-56cb-44a4-a32c-f2dde479838e.png)
3. `nuitka`打包
   - 打开终端，进入到rapidocr_web目录下，输入打包命令，回车进行打包。
   - 打包命令：
      ```bash
      nuitka --mingw64 --standalone --show-memory --show-progress --nofollow-import-to=tkinter --output-dir=out ocrweb.py
      ```
   - 如下图所示：
    ![image](https://user-images.githubusercontent.com/28639377/227765149-4ba15340-6199-49df-be85-6ef3263f5d2c.png)
