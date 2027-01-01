# Black Cat 2.1 exp · 八重洲 FT-991A

[English](README.md) · [Русский](README.ru.md) · **简体中文** · [日本語](README.ja.md)　|　[瀑布图](#waterfall) · [下载与安装](#installation) · [显示系统](docs/interface.md) · [研究记录](docs/research.md) · [测试记录](docs/validation.md)

我是 R3NB，**Black Cat** 的开发者。使用这款固件，FT-991A 的瀑布图最多能显示 **151 行**历史记录。转动 MULTI 旋钮就能让微弱信号的轨迹更清晰，还可以用实验性的 CW 解码器直接在电台屏幕上读出莫尔斯电码。

**[驻波比（SWR）测量指南、错误代码和保护机制（英文）](docs/swr.md)**

> [!WARNING]
> **安装和使用本固件的风险由您自行承担。** Black Cat 是非官方固件，由我独立开发，未经八重洲认可。我在自己的 FT-991A 上测试时也承担了同样的风险。2.1 exp 会同时修改 **MAIN 和 TFT**。更新失败可能导致屏幕无法显示或整机无法开机。无法保证能通过 USB 恢复，维修时可能需要拆机。

[![在 YouTube 上观看 Black Cat 2.0 exp 演示](screens/exp-video-en.png)](https://www.youtube.com/watch?v=xSyH_vOo4ho)

**[观看 Black Cat 2.0 exp 演示](https://www.youtube.com/watch?v=xSyH_vOo4ho)** · **[观看 2.1 版驻波比曲线短片](https://www.youtube.com/shorts/liO1eeOwb5c)**

<a id="installation"></a>
## 下载与安装

**[下载 Black Cat 2.1 exp 压缩包（MAIN、TFT 和 SHA-256 校验值）](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/releases/download/v2.1-exp/Black-Cat-2.1-exp.zip)**

我在自己的 FT-991A 上测试了采用 **21 个采样点绘制驻波比曲线的 Black Cat 2.1 exp**，也测试了此前交给我试用的所有版本。即使开机画面已经显示 2.1 exp，也请使用同一压缩包内配套的两个文件。早期的 18 点版本使用不同的通信协议。

**仅适用于 FT-991A。** 升级到 2.1 exp 时，即使原来使用的是 2.0 exp，也需要更新[同一版本的 MAIN 和 TFT](firmware/2.1-exp/)。请保持 DSP 和 C4FM 固件不变。

| 更新顺序 | Black Cat 文件 | 八重洲升级工具 |
|---|---|---|
| 1. MAIN V02-07 | [AH067_V0207.SFL](firmware/2.1-exp/AH067_V0207.SFL) | YFSW024.exe |
| 2. TFT V02-00 | [Black-Cat-v2.1-exp-TFT-V0200.bin](firmware/2.1-exp/Black-Cat-v2.1-exp-TFT-V0200.bin) | TFW.exe |

1. 备份设置和存储信道，记下当前各部分的固件版本。更新 MAIN 后执行的复位会清除存储信道。从[八重洲官网](https://www.yaesu.com/product-detail.aspx?CatName=HF+Transceivers%2FAmplifiers&Model=FT-991A)下载 FT-991A 驱动程序、升级工具和升级手册。另存一份原厂固件包。
2. 如果从 GitHub 的单个文件页面下载，请选择 **Download raw file**。对照 [SHA-256 校验值](firmware/2.1-exp/SHA256SUMS.txt)核对两个文件。原厂与 Black Cat 的 SFL 文件同名，请分别存放。仅凭电台显示的 V02-07 无法判断是否已安装 Black Cat 的 MAIN。
3. 确保供电稳定，禁用电脑自动睡眠，关闭 CAT 软件。选择 **Enhanced COM Port**。两次更新请分别按各自升级工具随附的手册操作。八重洲手册以原厂固件为例，这里要选择 Black Cat 文件。
4. **先更新 MAIN。** 按[手册第 3 至 4 页](https://www.yaesu.com/Files/4CB893D7-1018-01AF-FA97E9E9AD48B50C/FT-991A_Firmware_Ver_Up_Manual_ENG_1612-B.pdf#page=3)准备电源，用 TXW + SPLIT 进入升级模式。在 YFSW024 的 Configure 中核对端口，用 Browse 选择 SFL 文件，再次确认路径后点击 WRITE。若工具未确认成功，请停止后续操作。写入成功后按手册复位。
5. **再更新 TFT。** 完成 MAIN 的全部步骤后，按照[手册第 7 至 8 页](https://www.yaesu.com/Files/4CB893D7-1018-01AF-FA97E9E9AD48B50C/FT-991A_Firmware_Ver_Up_Manual_ENG_1612-B.pdf#page=7)操作。按住 F (M-LIST) + BAND + MODE 开机。确认 VFO-A 右侧指示条亮红灯，主屏幕熄灭。在 TFW 中选择端口，点击 FileSelect 选择 BIN 文件。只点击一次 Update，等待成功提示，再按手册要求关机。

> 在任一固件写入期间，请勿断电、拔出 USB 线、关闭升级工具或按电台上的按键。正常开机时，YAESU 启动画面右上角会短暂显示 **Black Cat 2.1 exp** 和 **by R3NB**。这表示 TFT 已启动。请在接收状态下另行检查 MULTI 和 FREE/FIX 的功能。

如需保留原厂 MAIN，请参阅 [R5.3 及其安装指南（英文）](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/blob/d5fde1bd406dbbb923b41382e5b351229a392703/README.md)。另有 [R4 存档](firmware/Black-Cat-v1.0-R4-TFT-V0200.bin)。

<a id="waterfall"></a>
## 瀑布图

1. 在 **MENU → 115 SCP DISPLAY MODE** 中选择 **WATER FALL**。轻触第 115 行右侧的设置值即可切换到 **F.WATER FALL**，让瀑布图占满原来显示频谱和瀑布图的整个区域。再次轻触即可恢复频谱。单独显示 **SPECTRUM** 时无法使用下面的瀑布图手势。
2. 轻触瀑布图或其上方的频谱。第一次隐藏底部按键，第二次再隐藏 S 表，第三次恢复两者。
3. 长按同一区域约 0.6 秒，打开设置面板。选中 **WF REF** 或 **WF GRID** 后转动 **MULTI** 旋钮进行调整。长按已选中的按键即可恢复默认值。轻触 **WF MODE** 或 **SPEED** 可切换相应设置。
4. 长按主频率数字可直接切换到 VFO 面板，长按瀑布图可切回瀑布图面板。再次长按相同区域可关闭当前面板。轻触按键以外的区域也可以关闭面板，瀑布图高度保持不变。退出瀑布图设置后，MULTI 恢复原来的功能。

| 使用场景 | 操作方法 |
|---|---|
| 打开前置放大器后，瀑布图背景过亮 | 将 **WF GRID** 保持在 8，调低 **WF REF**。范围为 −20 至 +20，步长为 0.5，默认值为 0。这些数值只用于显示，接收增益和 AGC 保持不变。 |
| 想看清微弱信号的轨迹 | 从 8 开始逐步调低 **WF GRID**，最低为 1，边调边观察新出现的各行。默认值为 8。 |
| 想在固定的频率范围内调谐 | **FIX** 固定频率刻度，光标随 VFO 移动。如需调到显示范围以外的频率，请切回 **FREE**。 |
| 想让瀑布图更快地显示新数据 | 选择 **FAST**。选择 **NORMAL** 可恢复正常更新速度。 |

关机前请关闭设置面板，让电台保持接收状态几秒钟。电台会保存 REF、GRID、瀑布图高度和显示方式。重新开机后，如需使用 FIX 和 FAST，请再次选择。

| 同时显示频谱 | 仅显示瀑布图 |
|---|---|
| ![WATER FALL](screens/combined-keys.png) | ![F.WATER FALL](screens/full-keys.png) |

## 屏幕可以显示多少行历史记录

原厂瀑布图显示 **29 行**。将瀑布图放到最大时，S 表会暂时隐藏。

| 显示方式 | 隐藏的部分 | 瀑布图行数 | 比原厂增加 | 相当于原厂的倍数 |
|---|---|---:|---:|---:|
| 原厂 WATER FALL | 无 | 29 | 0 | 1.00 倍 |
| WATER FALL | 无 | 39 | +10 | **1.34 倍** |
| WATER FALL | 底部按键 | 74 | +45 | **2.55 倍** |
| WATER FALL | 底部按键和 S 表 | 122 | +93 | **4.21 倍** |
| F.WATER FALL | 无 | 68 | +39 | **2.34 倍** |
| F.WATER FALL | 底部按键 | 103 | +74 | **3.55 倍** |
| F.WATER FALL | 底部按键和 S 表 | 151 | +122 | **5.21 倍** |

表格只统计可见的瀑布图行数，频谱曲线不计入其中。显示高度和更新速度可以分别设置。

## 频率显示与标记

长按主 VFO 的大号频率数字。**V FONT** 可在 710 和 991 两种字体之间切换。轻触 **MARKER** 可依次切换四种显示方式。

- **LINE** 显示频率指示线。
- **TOP** 只显示顶部标签。
- **SCOPE** 在频谱上用色带标出通带。
- **FULL** 将通带色带延伸到瀑布图底部。

单独显示 SPECTRUM 时，FULL 与 TOP 的效果相同。收发标记重叠时，优先显示绿色 RX 标记。红色 TX 标记只显示未被遮挡的部分。色带宽度取决于调制方式和可用的滤波器数据。

[![在模拟器中转动 VFO 时，光标沿驻波比曲线移动](media/SWR-GR-SEMI-VFO-full.gif)](docs/swr.md)

<a id="cw-dcd"></a>
## CW DCD · 实验性莫尔斯电码解码器

在接收状态下，长按主 VFO 频率，轻触 **CW DCD**。电台会自动切换到 **FREE**、**±25 kHz** 扫描范围和 **CW-L**（反向 CW，屏幕显示 C-L）。**按 EXIT 退出后，这些设置仍然有效。** 请在恢复操作前检查当前模式。

![使用模拟测试信号的 CW 解码器](screens/exp-cw.png)

绿色 **SCP** 曲线代表信号电平，红色 **THR** 虚线表示判决门限，青色 **KEY** 线段表示解码器判定为按键闭合的时段。解码文字显示在图形下方。**CLEAR** 清除文字，曲线继续滚动。**EXIT** 返回瀑布图。

我用信号发生器测试 R7.9 原型时，在最高 **40 WPM** 的速度下仍能读出文字。实际通联中的解码效果取决于信号强度、发报节奏和干扰情况。噪声也可能被误判为字符。

**欢迎大家协助测试实际接收效果。** 我尤其希望了解弱信号、衰落和邻频干扰对解码的影响。请[提交反馈](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/new)，注明发报速度、滤波器带宽、AGC 设置、大致信号强度、原文和解码结果。如果能附上一段同时拍到 SCP、THR 和 KEY 的短视频就更好了。也请告诉我，CLEAR 和 EXIT 能否一次触发。

## 修复情况与已知问题

| 问题 | 2.1 exp 中的状态 |
|---|---|
| [#2](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/2) 在显示范围边缘按下 PTT 会退出 FIX | 已在 MAIN 中修复。回归测试覆盖了 FM 模式下的左右两个边界。 |
| [#3](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/3) 通带色带与实际信号错位 | 已与原厂标记对齐。 |
| [#4](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/4) 高速 CW 解码出错 | 尚未解决，欢迎提供实例。 |
| [#5](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/5) 关机后丢失标记样式 | 已实现保存与恢复。欢迎在完全断电后重新开机验证。 |
| VFO 与瀑布图设置面板互相干扰 | 已修复。在模拟器中验证了面板直接切换和 MULTI 恢复原有功能。 |
| 切换显示方式后残留一条频谱曲线 | 已知问题。残影会随瀑布图滚动，直至离开屏幕。 |

改变扫描范围或通过 CAT 调谐可能会退出 FIX。使用 CLAR 时请考虑接收频偏。以上状态描述的是 2.1 exp 版本的表现，GitHub 上的问题跟踪状态可能有所不同。

## 开发理念

Black Cat 出现分支项目后，一些朋友问我，做这个项目最看重什么。我用了很多年 FT-991A，没想过要做出世界上最好的固件。我想解决自己在使用中遇到的问题，也想解决大家向我反映的问题。

决定下一步做什么时，我会先想想其他 FT-991A 用户有多常遇到同样的麻烦。比如打开前置放大器后，既想看清弱信号，又想保留屏幕上的有用信息。这些实际需求比花哨的功能更值得花时间。

我把 Black Cat 当作一款完整的产品来打磨。每个功能在界面上都要有合适的位置。熟悉原厂面板的用户应该一看就知道怎么用，所以我尽量沿用八重洲的按键名称、配色、手势和旋钮操作习惯，让屏幕少一些干扰。

## 后续计划

CW 解码器的下一步有两个目标。

- **把 CW 解码移到电台的 DSP 上**，直接处理接收信号，改善弱信号和衰落条件下的识别效果。
- **增加手动调节解码门限的功能**，方便用户根据背景噪声和邻台干扰调整参数。

目前我对 Black Cat 的满意度大约是 **80%**。我会继续开发，直到自己完全满意或达到硬件极限。**我计划将 3.0 作为 FT-991A 的最终版本。** 此后，我会转向一款便携式电台。

## 许可与再利用

[R3NB 原创部分的使用条款](LICENSE.md)规定，如果您发布的项目复用了 Black Cat 原创实现中**超过 70% 的部分**，或完整复用了**任一功能的实现**，请在 README 或发布说明中注明项目源自 Black Cat，并附上本仓库链接。

> 本项目衍生自 R3NB 开发的 [Black Cat for the Yaesu FT-991A](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware)。

如果只是独立实现了类似的想法，无需添加上述声明。这些条款不授予任何与八重洲固件、图形资源或商标有关的权利。

## 首次写入前做过哪些检查

- **重新写入原厂固件之前**，我们核对了电台的版本和八重洲原厂文件，保留了原厂固件包，备份了能读取的设置。还测试了进入 TFT 升级模式、恢复 CAT 通信以及数据采集的可靠性。
- **首次写入修改版之前**，我们重新安装了原厂固件，确认能正常启动，对比了设置，并将传输的数据与源文件进行核对。还测试了构建的可重复性、修改范围、滚动显示和调色板。
- **发布 Black Cat 之前**，我们测试了模式切换、触摸瀑布图边缘、连续点击、字体切换，以及开机画面结束后版本标签能否正常消失。

**R5.3 已在我自己的 FT-991A 上运行。** 最终版的升级工具显示写入成功，传输的数据与所选文件一致。测试只使用了一台电台。我们没有独立回读整片闪存，也没有测试在固件损坏后恢复电台。

## 技术文档 · R4（英文）

| 文档 | 内容 |
|---|---|
| [显示系统](docs/interface.md) | 绘制过程、内存布局、历史记录、字体、触摸处理和开机画面 |
| [研究历程](docs/research.md) | 独立逆向工程、测试平台、MAIN 和 CAT、原型及放弃的方案 |
| [测试记录](docs/validation.md) | 首次写入前的检查、结果、回归测试和恢复能力的限制 |

**项目由来。** 我是 R3NB。逆向工程和研究用模拟器均由我独立完成，没有使用其他电台固件或模拟器仓库中的实现。研究依据包括原厂固件镜像、实机测量结果、Ghidra 以及八重洲和瑞萨的技术资料。新版频率数字取自 FT-710 的显示资源。

## 支持 Black Cat

我在自己的 FT-991A 上开发和测试 Black Cat。如果这个项目让您使用电台时更得心应手，欢迎自愿赞助，用于购置测试设备和继续研究显示系统与瀑布图。

**Black Cat 可免费下载和使用。** 分享您的使用体验同样能帮助项目改进。

**[通过 Hipolink 支持 Black Cat](https://hipolink.net/r3nb/tips)**

73, R3NB
