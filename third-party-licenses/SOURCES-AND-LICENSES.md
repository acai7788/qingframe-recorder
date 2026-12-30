# 第三方组件来源与许可

轻帧录屏的主程序与界面代码为本项目独立编写；“哔哩哔哩直播姬”仅作为界面/工作流参考，未复制其源代码、美术资源或图标。以下组件随软件一起分发，请保留本目录全部文件。

| 组件 | 版本 | 用途 | 许可 | 来源 |
|---|---|---|---|---|
| FFmpeg（ffmpeg.exe） | 9.0.2 essentials build（www.gyan.dev） | H.264/AAC 编码、缩放/补边、MP4 封装 | GPL v3（`ffmpeg -L` 输出确认） | 由 `imageio-ffmpeg` 0.8.2 的 Windows wheel 提取；对应源码：<https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz>，构建信息：<https://www.gyan.dev/ffmpeg/builds/> |
| NAudio | 2.2.1 | WASAPI 录制/回环、系统与麦克风音频 | MIT | <https://github.com/naudio/NAudio> |
| windows-capture | 2.0.1（native Python 扩展） | Windows Graphics Capture / DXGI 抓帧 | MIT | <https://github.com/NiiightmareXD/windows-capture> |
| NumPy | 2.6.0 | 捕获帧缓冲拷贝 | BSD-3-Clause | <https://numpy.org/> |
| Python | 3.12.14（精简嵌入运行时） | 运行捕获 helper | PSF License Agreement | <https://www.python.org/> |
| imageio-ffmpeg | 0.8.2 | 仅用于开发时取得 FFmpeg 可执行文件，不随程序运行 | BSD-2-Clause | <https://github.com/imageio/imageio-ffmpeg> |
| 小猫电视图标 | 依据作者提供的图片裁切重制 | 软件图标、主界面/托盘标识 | 作者提供素材 | 作者提供的原始图片；已去除白边、圆角白底、右下角标和水印，裁到角色周围留少量蓝底并做透明圆角。原图未被修改。 |

许可全文（同目录）：

- `FFmpeg-GPLv3.txt`：FFmpeg 所采用的 GNU GPL v3。
- `NAudio-MIT.txt`：NAudio 的 MIT 许可。
- `windows-capture-MIT.txt`：windows-capture 的 MIT 许可。
- `numpy-BSD.txt`：NumPy 的 BSD 许可（含其内嵌组件声明）。
- `Python-PSF.txt`：Python PSF 许可。
- `imageio-ffmpeg-BSD.txt`：imageio-ffmpeg 的 BSD 许可（仅取得编码器的工具，未随运行时分发其 Python 包）。

FFmpeg 是单独的可执行文件，由本软件通过标准输入/命名管道调用，未修改其二进制；若再分发本软件或修改后的 FFmpeg，请遵守 GPL v3 的源码提供要求。上述链接仅供溯源与获取对应源码；成品程序运行时不需要访问这些网站。NAudio、windows-capture、NumPy 和 Python 的许可均允许在本软件中随附分发，条件是保留版权和许可声明。
