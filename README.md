# Practical Whiteboard 实用白板

#### 介绍

一个 Microsoft Whiteboard 的本地免费替代应用。

- **版本号**：1.1.0012
- **最近更新**：2026.12.5
- **更新内容**：
  1. 添加 PDF 插入功能（编辑功能尽请期待）
  2. 修复已知问题，提升用户体验

**许可证**：免费开源，允许二次开发发布，但**禁止用于任何商业用途**。

---

#### 软件架构

软件架构说明适用于 Windows 7 x86 环境。

---

#### 源代码打包教程

##### 一、环境准备

1. 确认系统为 **Windows 7 SP1**
2. 安装必要的系统补丁：
   - KB2533623
   - KB2999226
   
   > 缺少这些补丁会出现 `DLL load failed` 或 `api-ms-win-crt-*.dll` 缺失的错误

3. 安装 VC++ 2015-2019 运行库（x86）：`vcredist_x86.exe`
4. 安装 Python 3.8.10 32位：
   - 下载地址：https://www.python.org/downloads/release/python-3810/
   - 选择 **Windows installer (32-bit)**，文件名 `python-3.8.10.exe`（不要下载 amd64 版本）
   - 安装时勾选 `Add Python 3.8 to PATH`

##### 二、构建步骤

1. 将源码解压到任意目录（建议路径不含空格），例如：`D:\simpleboard-src`
2. 打开 CMD 并进入源码目录：
   ```cmd
   cd /d D:\simpleboard-src
   build.cmd
   ```

`build.cmd` 会自动识别系统环境，也可强制指定或构建目录版：

```cmd
build.cmd win7                 # 强制打包 Win7
build.cmd win7 onedir         # 构建目录版（以 Win7 为例）
```

##### 三、可选设置

在同一个 CMD 窗口先执行以下设置：

```cmd
set PIP_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple
set PYTHON=C:\Python38-32\python.exe
```

---

#### 运行、测试与诊断

```cmd
launch.cmd                      # 启动应用
launch.cmd D:\板书.qboard       # 打开指定文件
run-tests.cmd                   # 运行测试
diagnose.cmd                    # 诊断问题
```

如果打包或运行失败，请运行 `diagnose.cmd` 查看输出信息进行排查。

---

#### 使用说明

1. 安装包请前往发布页面获取
2. 如需 x64 版本，请访问：https://gitee.com/XieShuyi2013/practicalwhiteboard-x64
