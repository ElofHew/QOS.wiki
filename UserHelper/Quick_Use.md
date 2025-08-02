# Quarter OS 快速使用指南

## 下载安装

下载QOS Release：[GitHub Release](https://github.com/ElofHew/QOS/releases)

如果你想参与开发，可以直接下载源代码：[GitHub Repository](https://github.com/ElofHew/QOS)

 （注意，可能遇到bug或不稳定的功能，请不要在生产环境中使用）

终端运行：`git clone https://github.com/ElofHew/QOS.git`

## 配置并启动QOS

### ① 安装Python 3.10及以上版本

请详阅 [Python3 安装帮助](../SetEnvHelper/Install_Python3.md)

### ② 配置一个Python虚拟环境

请详阅 [Python虚拟环境帮助](../SetEnvHelper/Set_PythonVenv.md)

### ③ 激活虚拟环境

``` powershell
# Windows
# 例如虚拟环境名为 qosvenv
.\qosvenv\Scripts\Activate.ps1
```

``` bash
# Linux/macOS
# 例如虚拟环境名为 qosvenv
source qosvenv/bin/activate
```

### ④ 在虚拟环境中安装依赖

找到本存储库根目录的 `requirements.txt` 文件，使用 pip 安装依赖：

``` bash
pip install -r requirements.txt
```

> [!TIP]
> 如果你所在地区访问pypi官方源的速度较慢，可以尝试换源，详阅 [pip换源帮助](../SetEnvHelper/Change_pip_Mirror.md)

### ⑤ 在虚拟环境中运行Quarter OS

**注意，对于Windows系统，请在PowerShell中运行，而非cmd或其他命令行。** Linux/macOS用户请在系统自带的终端中运行。

进入Quarter OS文件夹，并在此处打开终端，输入以下命令：

``` powershell
# Windows
python Quarter OS.py
```

``` bash
# Linux/macOS
python3 Quarter OS.py
```

然后 Quarter OS 就会启动。

## 内置账户密码

通常情况下，当你第一次启动Quarter OS时，它会进入OOBE（Out-of-Box Experience，即开箱即用）阶段，会让你创建一个用户名和密码。所以不需要用到内置的 `root`、`admin`、`guest` 等账户。但在这里也列出这些账户的密码以备用：

- root：`123456`
- admin：`123456`
- guest：`无密码`

------

<div align="center">

Written by [ElofHew](https://github.com/ElofHew)

&copy; 2025 [Oak Studio](https://os.drevan.xyz/). All rights reserved.

</div>
