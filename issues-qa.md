# MoneyPrinterTurbo Windows 常见报错问答：整合包部署排错速查

> 与 README 配套的 3 组高频问答。内容为独立整理，非 MoneyPrinterTurbo 官方支持渠道；相关名称及商标归其权利人所有。

## Q1：生成时提示 CUDA out of memory，是不是电脑不能运行？

**常见报错**

```text
RuntimeError: CUDA out of memory. Tried to allocate 512.00 MiB. GPU 0 has a total capacity of 4.00 GiB of which 302.50 MiB is free.
```

**报错原因：** 显卡可用显存不足。常见诱因包括显存仅 4 GB、后台游戏或浏览器占用显卡、一次生成较长文案、分辨率或码率过高，以及同时启动多个任务。这表示当前资源不够用，不等于软件永久无法启动。

**简短解决思路：** 先关闭占用显卡的程序并单独重试；再缩短文案、降低分辨率或码率，必要时选择整合包提供的 CPU／轻量模式。不要盲目安装所谓“显存扩容”工具。

**统一下载入口：** 【替换为你的Cloudflare中转页网址】

## Q2：系统能启动，但合成视频时报 `ffmpeg not found` 或 `No ffmpeg exe could be found`？

**常见报错**

```text
RuntimeError: No ffmpeg exe could be found. Install ffmpeg on your system, or set the IMAGEIO_FFMPEG_EXE environment variable.
```

**报错原因：** FFmpeg 不在 `PATH` 中，或程序自带的 FFmpeg 文件解压不完整、被杀毒软件隔离；手动部署时也可能只安装了 Python 包，却没有可执行的 FFmpeg 主程序。

**简短解决思路：** 使用内置 FFmpeg 的 Windows 整合包，解压后按说明启动；若被杀毒软件误拦截，先核对来源再恢复。手动路线需安装 FFmpeg、把 `bin` 目录加入 `PATH`，或用 `IMAGEIO_FFMPEG_EXE` 指向 `ffmpeg.exe`，然后重开窗口并用 `ffmpeg -version` 验证。

**统一下载入口：** 【替换为你的Cloudflare中转页网址】

## Q3：WebUI 打不开或闪退，命令行里出现 `ModuleNotFoundError: No module named 'torch'`？

**常见报错**

```text
ModuleNotFoundError: No module named 'torch'
```

**报错原因：** 手动安装的 Python 与依赖版本不一致、虚拟环境没有激活，或整合包解压不完整、启动器与运行文件被拆开；安全软件拦截运行文件也可能造成启动闪退。

**简短解决思路：** 手动环境请按项目要求重新创建虚拟环境并安装匹配版本的依赖；想直接使用则选完整 Windows 整合包，先完整解压到普通可写目录再运行，不要单独移动启动器。若仍失败，保留启动窗口的报错文字再排查。

**统一下载入口：** 【替换为你的Cloudflare中转页网址】
