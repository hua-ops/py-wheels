## onnxruntime 1.20.2 构建说明（cp312 / glibc 2.17）

### 0. 目录说明

```text
onnxruntime-1.20.2/
├── BUILD.md  			# 编译环境、上游 commit、编译验证说明
├── Dockfile  			# 镜像构建文件
└── onnxruntime/ 		# 对应库版本源码（固定在指定 commit 或 tag）
```

### 1. 上游出处

|   项目   |                              值                              |
| :------: | :----------------------------------------------------------: |
| 上游仓库 | [microsoft/onnxruntime at v1.20.2](https://github.com/microsoft/onnxruntime/tree/v1.20.2) |
| 基于 tag |                           v1.20.2                            |
|  commit  |           8608bf02f21774be0388d2aa3a9f886d009d0b4c           |
| 源码改动 |                              无                              |

### 2. 编译环境

| 组件 | 版本 | 说明 |
| :--: | :--: | :------: |
|      镜像     | quay.io/pypa/manylinux2014_x86_64 | 基于该镜像构建编译的镜像环境 |
|      glibc      |               2.17                |                       \                       |
|    gcc / g++    |             11.2.1             | \ |
|      cmake      |          4.5.1       |  \  |
|     Python      |            3.12             |       /opt/python/cp312-cp312/bin/python        |
| numpy |              2.2.3              |                      onnxruntime 1.20.2 官方建议构建时 NumPy >= 2.0.0，生成的产物可兼容 NumPy 1.x 和 2.x 版本                      |

### 3. 构建流程

1. 构建镜像并启动容器

   ```shell
   # 构建命令
   docker build --no-cache -t manylinux2014-gcc11-py312:latest -f Dockerfile .
   ```

2. 下载源码并解压

   源码下载地址:  https://github.com/microsoft/onnxruntime/archive/refs/tags/v1.20.2.zip

3. 启动容器并编译

   ```shell
   docker run --rm -i -v /path/to/onnxruntime-1.20.2:/io/onnxruntime-1.20.2 manylinux2014-gcc11-py312:latest /bin/bash
   
   cd /io/onnxruntime-1.20.2
   
   ./build.sh --config Release --build_shared_lib --build_wheel --parallel 2 --skip_submodule_sync --allow_running_as_root --cmake_extra_defines CMAKE_POLICY_VERSION_MINIMUM=3.5 Python_EXECUTABLE=/opt/python/cp312-cp312/bin/python3.12 CMAKE_BUILD_TYPE=Release
   ```

   产物：

   * 未自动修复时：`/io/onnxruntime-1.20.2/build/Linux/Release/dist/onnxruntime-1.20.2-cp312-cp312-linux_x86_64.whl`
   * 自动修复时：`/io/onnxruntime-1.20.2/build/Linux/Release/dist/onnxruntime-1.20.2-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl`

4. 手动修复（如果没有自动修复）

   ```shell
   auditwheel repair /io/onnxruntime-1.20.2/build/Linux/Release/dist/onnxruntime-1.20.2-cp312-cp312-linux_x86_64.whl -w /io/wheels_fixed --plat manylinux2014_x86_64
   ```

   产物：`/io/onnxruntime-1.20.2/build/Linux/Release/dist/onnxruntime-1.20.2-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl`

### 4. 验证测试

```shell
pip install /path/to/onnxruntime-1.20.2-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl
```

```python
import onnxruntime as ort

print("version:", ort.version)  # 输出: 1.20.2
print("providers:", ort.get_available_providers())  # 输出: ['CPUExecutionProvider']
```

### 5. 产物与发布

|     项目      |                           值                          |
| :-----------: | :--------------------------------------------------: |
|    文件名   | onnxruntime-1.20.2-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl |
| SHA256 |                   6f22e77ad882aabe0722755e98ef54b49e7becb5f4b125fe0168b166cdf615a5                   |
|  Release tag  |               onnxruntime-1.20.2-cp312-glibc2.17               |
