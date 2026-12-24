# MoneyPrinterTurbo Windows 整合包：解决显存不足与 FFmpeg 缺失报错

> 面向 Windows 10/11 的独立部署笔记。MoneyPrinterTurbo 名称及商标归其权利人所有，本页不是官方发布页。

想在自己的 Windows 电脑上体验一键生成短视频，却在启动或合成阶段被“显存不足”和“ffmpeg not found”拦住？下面整理 3 类高频报错，并给出无需手动配置 Python、FFmpeg 的整合包使用思路。

## 一、痛点与报错日志

> 以下为常见报错日志示例，显卡型号、显存数值、文件路径和行号会因电脑环境而异。

### 1. 显存不足：CUDA out of memory

文案生成完成，进入语音或视频处理阶段时突然退出：

```text
RuntimeError: CUDA out of memory. Tried to allocate 512.00 MiB. GPU 0 has a total capacity of 4.00 GiB of which 302.50 MiB is free. Including non-PyTorch memory, this process has 3.46 GiB memory in use. Of the allocated memory 3.22 GiB is allocated by PyTorch, and 113.60 MiB is reserved by PyTorch but unallocated. If reserved but unallocated memory is large try setting PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True to avoid fragmentation.
```

**常见原因：** 4 GB 等小显存显卡还要同时承担桌面显示、浏览器硬件加速和游戏；或者一次生成了过长文案、采用较高分辨率或加载了额外模型，可用显存被耗尽。

### 2. 命令找不到 FFmpeg：无法将“ffmpeg”项识别为 cmdlet

在 PowerShell 中检查 FFmpeg 时直接报错，随后视频拼接、字幕烧录或音视频合并失败：

```text
PS C:\Users\me\MoneyPrinterTurbo> ffmpeg -version
ffmpeg : 无法将“ffmpeg”项识别为 cmdlet、函数、脚本文件或可运行程序的名称。请检查名称的拼写，如果包括路径，请确保路径正确，然后再试一次。
所在位置 行:1 字符: 1
+ ffmpeg -version
+ ~~~~~~
    + CategoryInfo          : ObjectNotFound: (ffmpeg:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
```

**常见原因：** FFmpeg 没安装、安装目录没有加入 `PATH`，或者只在旧命令行窗口配置了环境变量。即使 Python 能启动，找不到 FFmpeg 也会让后续合成流程中断。

### 3. Python 合成阶段：No ffmpeg exe could be found

有的环境能打开 WebUI，但真正生成视频时才在底层库中抛错：

```text
Traceback (most recent call last):
  File "C:\Users\me\MoneyPrinterTurbo\webui\Main.py", line 33, in <module>
    from moviepy.editor import VideoFileClip
...
RuntimeError: No ffmpeg exe could be found. Install ffmpeg on your system, or set the IMAGEIO_FFMPEG_EXE environment variable.
```

**常见原因：** `imageio-ffmpeg` 自带的程序没有下载完整、被安全软件隔离，或系统 PATH 中的 FFmpeg 路径无效。重装 Python 包不一定能解决。

## 二、解决方案：Windows 整合包，免环境一键运行

Windows 整合包将 Python 运行时、FFmpeg 和常用依赖预先放在同一目录，不需要逐项配置环境变量，也不用手动执行 `pip install`。典型使用流程如下：

1. **先给显卡减负**：关闭游戏、剪辑软件、直播工具以及不必要的浏览器窗口，确认显卡驱动为较新的稳定版。若只有 4 GB 显存，先用短文案、较低分辨率或整合包提供的 CPU／轻量模式试跑。
2. **下载并完整解压**：从下方统一下载入口获取整合包，放到可写目录，例如 `D:\Apps\MoneyPrinterTurbo-Win`。不要直接在压缩包内运行，也不要把启动器单独复制出来。
3. **双击一键启动**：运行包内的启动脚本或启动器，首次启动多等片刻；若系统弹出防火墙提示，按实际需要允许专用网络访问，并保持启动窗口开启。
4. **打开本地 WebUI**：按启动窗口提示的本地地址进入网页界面，通常会自动打开浏览器。若 8501 等本地端口已被占用，以窗口给出的实际端口为准。
5. **配置必要参数**：按界面提示填写大模型、素材库等所需服务的 API Key，选择音色、画幅与输出目录，先生成一个短任务验证流程。整合包免的是本地环境配置，并不会免除第三方服务的账号或接口配置。
6. **需要时调整资源**：再次遇到显存不足，先缩短文案、降低分辨率或码率、关闭占用显卡的后台程序，再考虑切换 CPU 或更轻量的模型。不要同时运行多个生成任务。

### 使用前需要知道

- 显存不足不是“随便加个环境变量”就能解决，关键在于降低同时占用的显存；是否支持特定显卡加速、可用哪些模型，以整合包和驱动实际支持情况为准。
- FFmpeg 缺失、被杀毒软件误隔离、解压不完整都可能导致合成失败。请从可信入口重新获取完整包并核对校验信息，不建议关闭全部安全防护。
- 整合包为独立整理，不是官方安装器。生成和发布内容前，请自行确认素材、字体、配音、API 以及平台规则方面的授权与合规要求。
- 想继续使用手动部署的用户，需要安装与项目匹配的 Python，并将 FFmpeg 的 `bin` 目录加入 `PATH` 或正确配置相关环境变量，再重新打开终端验证。

更多同类问题可查看配套的 [issues-qa.md](./issues-qa.md)。

## 三、统一下载入口

**MoneyPrinterTurbo Windows 整合包：** 【替换为你的Cloudflare中转页网址】

> 入口为 Cloudflare 中转页，文件版本与使用说明以页面展示为准。
