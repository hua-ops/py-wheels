自建 Python wheel 包仓库，用于存放自行编译、无法从 PyPI 直接获取 或 需要指定平台/依赖版本 的 `.whl` 文件。 



## 已收录的包
|    File    |    版本    |    Interpreter    |    ABI    |    Platform    |
|   ----    |   ----     |    ----      |     ----     |   ----     |
| [onnxruntime-1.16.0-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl](https://github.com/hua-ops/py-wheels/releases/download/onnxruntime-1.16.0-cp312-glibc2.17/onnxruntime-1.16.0-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl) | 1.16.0 | CPython3.12 | CPython3.12 | Linux glibc 2.17+ x86-64 |
| [onnxruntime-1.20.2-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl](https://github.com/hua-ops/py-wheels/releases/download/onnxruntime-1.20.2-cp312-glibc2.17/onnxruntime-1.20.2-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl) | 1.20.2 | CPython3.12 | CPython3.12 | Linux glibc 2.17+ x86-64 |

## 安装方式
编译产物以 Release 附件形式长期分发，无需克隆整个仓库，下载对应文件安装即可：
```shell
wget https://github.com/hua-ops/py-wheels/releases/download/<release-tag>/<whl文件名>

pip install <whl文件名>
```

## 校验文件完整性
每个 Release 的 .whl 都会附带 SHA256 文件，下载后可核对：
```shell
cat <whl文件名>.sha256 | sha256sum -c
```
