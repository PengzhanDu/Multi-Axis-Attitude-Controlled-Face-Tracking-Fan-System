<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

<p align="center">
  <img src="./assets/readme/hero-zh.svg" width="100%" alt="FPGA 人脸跟随风扇 · 二值图定位和双轴 PWM 控制示意图">
</p>

<p align="center">
  <strong>基于 FPGA 的多轴姿态控制与人脸跟随风扇系统</strong><br>
  2025 年全国大学生嵌入式芯片与系统设计竞赛 · FPGA 赛道全国一等奖
</p>

<p align="center">
  <a href="#硬件接线"><img src="./assets/readme/device.svg" alt="GOWIN GW5AT-60B"></a>
  <a href="./cam2dvi.gprj"><img src="./assets/readme/hdl.svg" alt="Verilog RTL"></a>
  <a href="#视觉与控制算法"><img src="./assets/readme/video.svg" alt="DVI 720p60"></a>
  <a href="#控制模式"><img src="./assets/readme/pwm.svg" alt="PWM · 3 × 50 Hz"></a>
</p>

<p align="center">
  <a href="https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System/raw/refs/heads/main/assets/demo/fan-demo.mp4"><img src="./assets/readme/demo-zh.svg" alt="下载演示视频 · 1080p MP4"></a>
  &nbsp;
  <a href="https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System/archive/refs/heads/main.zip"><img src="./assets/readme/download-zh.svg" alt="下载 main 分支源码 ZIP"></a>
  &nbsp;
  <a href="./src/top.v"><img src="./assets/readme/source-zh.svg" alt="查看顶层源码 top.v"></a>
</p>

<p align="center">
  <a href="#实机演示">实机演示</a> &nbsp;·&nbsp; <a href="#快速上板">快速上板</a> &nbsp;·&nbsp; <a href="#控制模式">控制模式</a> &nbsp;·&nbsp; <a href="#串口指令">串口指令</a> &nbsp;·&nbsp; <a href="#硬件接线">硬件接线</a> &nbsp;·&nbsp; <a href="#调试与已知限制">调试排查</a>
</p>

<details>
<summary><strong>完整目录</strong></summary>

- [实机演示](#实机演示)
- [系统导览](#系统导览)
- [快速上板](#快速上板)
- [控制模式](#控制模式)
- [串口指令](#串口指令)
- [硬件接线](#硬件接线)
- [视觉与控制算法](#视觉与控制算法)
- [资源与时序](#资源与时序)
- [调试与已知限制](#调试与已知限制)
- [源码索引](#源码索引)
- [维护与致谢](#维护与致谢)

</details>

## 实机演示

人站起或蹲下时，风扇会调整俯仰角。也可以用手机控制风向和转速，或转动腕带，让风扇跟随手腕的朝向。

<p align="center">
  <a href="https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System/raw/refs/heads/main/assets/demo/fan-demo.mp4"><img src="./assets/demo/preview.webp" width="800" alt="人脸跟随、手机蓝牙遥控和腕带姿态跟随的实机片段"></a><br>
  <a href="https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System/raw/refs/heads/main/assets/demo/fan-demo.mp4"><strong>下载完整演示</strong></a> · 02:00 · 1080p · MP4 · 29 MB
</p>

前 64 秒介绍系统和硬件。下表按视频顺序列出三段实测，点击截图可放大。

| 实机画面 | 观察重点 | 在开发板上复现 |
| :---: | --- | --- |
| [![人脸跟随与显示器上的定位十字](./assets/demo/tracking.jpg)](./assets/demo/tracking.jpg) | **01:04 · 人脸跟随**<br>左侧看人和风扇的相对位置，右侧看红色十字如何随人移动。黄色框标出控制死区。 | 拨到 `11`，通过[蓝牙串口](#蓝牙遥控)发送 `j`。对照 [img_box.v](./src/img_box.v) 查看定位逻辑。 |
| [![手机方向键和风扇双轴机构](./assets/demo/bluetooth.jpg)](./assets/demo/bluetooth.jpg) | **01:24 · 蓝牙遥控**<br>对照左侧手机按键和右侧风扇，观察水平转向、俯仰和归位。 | 保持 `11`，发送 `k` 切换到手动控制。`a` 至 `d` 调整方向，`e` 归位。见 [blue.v](./src/cam_ctrl/blue.v)。 |
| [![腕带、风扇与上位机姿态显示](./assets/demo/attitude.jpg)](./assets/demo/attitude.jpg) | **01:42 · 姿态跟随**<br>转动腕带，比较风扇朝向和电脑上飞机模型的姿态变化。 | 拨到 `01`，以 115200 baud 持续发送[姿态帧](#姿态数据帧)。[ATK.v](./src/ATK.v) 解析角度，Pitch 控制俯仰，Yaw 控制水平。 |

视频展示整机。仓库提供 Tang Mega 60K 的 FPGA 工程，手机控制界面、腕带固件和电脑端姿态显示程序需另行准备。调试时也可以用串口工具发送下文的指令和测试帧。

## 系统导览

OV5640 采集画面，Tang Mega 60K 在 FPGA 上提取肤色区域、估计目标位置，再将坐标转换为水平和俯仰两路舵机 PWM。第三路 PWM 独立控制风扇电调。

**视觉跟随适合单人、光照稳定的场景。** 算法只估计目标位置，不判断身份。手掌和接近肤色的背景也可能被选为目标。

```mermaid
flowchart TD
    CAM["OV5640 · RGB565"] --> BUF["DDR3 帧缓存"]
    BUF --> MASK["肤色分割、中值滤波与腐蚀"]
    MASK --> POS["行列投影定位"]
    POS --> DVI["DVI · 二值图与定位标记"]
    POS --> MAP["坐标映射与步进"]
    MAP --> SEL["舵机模式选择"]
    IMU["姿态串口 · 115200"] --> SEL
    BT["蓝牙串口 · 9600"] --> SEL
    SEL --> AXES["俯仰与水平舵机"]
    BT --> ESC["风扇电调"]
```

| 观察点 | 正常情况下能看到什么 |
| --- | --- |
| DVI 显示器 | 黑白二值图上，红色十字标出估计位置，黄色框表示防抖范围。 |
| 蓝牙串口 | 发送一个小写字符，FPGA 回显收到的字节。 |
| 舵机控制线 | 逻辑档位 `00` 下，俯仰和水平两路的标称高电平分别为 1.0 ms 和 1.5 ms。 |

## 快速上板

准备 Tang Mega 60K、与约束匹配的底板、OV5640、DVI 显示器和串口工具。初次调试先断开电机负载，核对[接线与电平](#硬件接线)。

```sh
git clone https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System.git
cd Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System
```

1. **打开工程**。用 GOWIN EDA 打开 [cam2dvi.gprj](./cam2dvi.gprj)，选择 `GW5AT-60B`（`GW5AT-LV60PG484AC1/I0`），确认顶层为 [top](./src/top.v)。历史构建使用 V1.9.12。
2. **检查工程配置**。保留 `USE_TPG="false"` 和 `DDR_BYPASS="false"`。确认 [管脚约束](./src/NEO_DOCK.cst)、[时序约束](./src/TMDS_60HZ.sdc) 和 IP 已加载。只用工程文件中的清单，递归导入所有 Verilog 文件会重复定义 `img_box`。
3. **生成位流**。依次运行 Synthesis 和 Place & Route，检查[时序报告](#资源与时序)。仓库中的 `impl/` 是历史构建结果，请使用本次生成的 `impl/pnr/cam2dvi.fs`。
4. **下载调试**。通过 JTAG 连接开发板，在 Gowin Programmer 中扫描器件，选择本次位流并下载到 SRAM。掉电后配置会丢失，需要上电自启动时参阅[板卡 Flash 下载说明](https://wiki.sipeed.com/hardware/en/tang/tang-mega-60k/mega-60k.html#7-getting-started)。
5. **验证跟随**。先用 `00` 检查居中脉宽，再切到 `11`。串口设为 **9600、8N1**，发送小写 `j`。缓慢移动脸部，观察红色十字和两路 PWM 的变化。发送 `k` 返回手动控制。

## 控制模式

按 `{switch1, switch2}` 的顺序读逻辑电平。拨码开关的 ON/OFF 与电平关系取决于底板接线。

| 开关 | 串口操作 | 舵机控制来源 |
| :---: | --- | --- |
| `00` | 无需发送 | 固定居中，俯仰 500、水平 750 |
| `01` | 姿态串口持续发帧 | Pitch 控制俯仰，Yaw 控制水平 |
| `10` | 无需发送 | 独立摄像头分支已注释，当前默认居中 |
| `11` | 发送 `k`，或沿用上电初值 | 蓝牙手动控制，`a`～`e` 调整舵机 |
| `11` | 发送 `j` | 视觉跟随，按图像坐标更新舵机 |

> [!WARNING]
> **切到 `00` 只会让舵机居中，风扇仍可能运转。** 电调独立接收蓝牙控制值。请按实际电调标定停转点，调试时先断开电机负载。

## 串口指令

### 蓝牙遥控

`rx_blue` / `tx_blue` 使用 **9600 baud、8N1、无流控**。每条指令发送一个小写 ASCII 字节，无需换行。例如 `j` 对应十六进制 `6A`。收到回显表示串口收到字节，舵机是否响应还取决于当前模式。

| 字符 | HEX | 操作 |
| --- | --- | --- |
| `a` / `b` | `61` / `62` | 手动俯仰值 +10 / −10 |
| `c` / `d` | `63` / `64` | 手动水平值 −10 / +10 |
| `e` | `65` | 手动值恢复到俯仰 500、水平 750 |
| `f` / `g` | `66` / `67` | 请求电调值 +10 / −10，注意下方边界行为 |
| `h` / `i` | `68` / `69` | 电调值设为 400 / 560 |
| `j` / `k` | `6A` / `6B` | 在 `11` 档选择视觉跟随 / 手动控制 |

[blue.v](./src/cam_ctrl/blue.v) 用更新前的值判断边界。例如，上电初值为 400 时发送 `g`，控制值会变成 **530**。不要把 `g` 当作急停指令。控制值表示脉宽刻度，实际转速取决于电调。

### 姿态数据帧

`rx_atk` / `tx_atk` 使用 **115200 baud、8N1**。[ATK.v](./src/ATK.v) 解析以下字节，三个角度均为小端有符号 16 位整数。

```text
55 55 01 06  Roll_L Roll_H  Pitch_L Pitch_H  Yaw_L Yaw_H
```

换算公式为 `角度 = 原始值 × 180 / 32768`。接收 `Yaw_H` 后更新，当前不检查校验和。Roll 只解析，不参与双轴控制。调试时可连续发送 `55 55 01 06 00 00 00 00 00 00`，检查两轴是否输出居中脉宽。

## 硬件接线

[NEO_DOCK.cst](./src/NEO_DOCK.cst) 使用 **FPGA 封装管脚名**，接线时需对照底板原理图查找排针。UART 收发交叉连接，控制板与外设共地，舵机和电机单独供电。`rst_n` 和 `cmos_sda` 等信号配置为 1.5 V，接线前逐项核对电平。

| 顶层信号 | FPGA 管脚 | 用途 |
|---|---|---|
| `clk` | V22 | 50 MHz 时钟 |
| `rst_n` | AA13 | 低有效复位 |
| `switch1` / `switch2` | C15 / E14 | 模式选择，逻辑顺序为 `{switch1, switch2}` |
| `rx_blue` / `tx_blue` | F15 / F16 | 蓝牙 / 串口接收、回显发送 |
| `rx_atk` / `tx_atk` | E16 / U15 | 姿态串口接收、回显发送 |
| `pwm_out1` | D19 | 俯仰 / 上舵机控制 |
| `pwm_out2` | C20 | 水平 / 下舵机控制 |
| `pwm_out` | F19 | 风扇电调控制 |
| `cmos_xclk` / `cmos_pclk` | AA21 / AB20 | 摄像头参考时钟、像素时钟 |
| `cmos_scl` / `cmos_sda` | AA14 / Y13 | 摄像头配置接口 |
| `cmos_vsync` / `cmos_href` | Y21 / AB21 | 摄像头同步信号 |
| `cmos_rst_n` / `cmos_pwdn` | Y22 / AB22 | 摄像头复位、掉电控制 |

<details>
<summary><strong>摄像头数据线、时钟与 IP 配置</strong></summary>

- OV5640 使用 8 位 DVP，`cmos_db[7:0]` 依次对应 `AA20、AA19、T20、N15、R14、R16、P15、P14`。参考时钟 24 MHz。
- DDR3 物理数据总线宽度为 16 位。像素时钟 74.25 MHz，TMDS 串行时钟 371.25 MHz。
- PLL、DDR3、FIFO、帧缓存和 DVI 使用 Gowin IP，部分 HDL 已加密。需要相应工具支持及授权。重新生成时使用各目录的 `.ipc`，保持器件、端口和时钟一致。

</details>

## 视觉与控制算法

| 阶段 | 实现 | 调参入口 |
| --- | --- | --- |
| 采集与缓存 | 两次 8 位采样拼成 RGB565 像素，经 DDR3 帧缓存送入显示时钟域。 | [top.v](./src/top.v) |
| 肤色分割 | 只判断 `77 < Cb < 127` 和 `133 < Cr < 173`，满足条件的像素显示为白色。 | [image.v](./src/image.v) |
| 去噪 | 3×3 中值滤波保留至少 5 个白点的邻域，随后腐蚀只保留 9 个点全白的邻域。 | [Median.v](./src/Median.v) · [Erode.v](./src/Erode.v) |
| 定位与防抖 | 逐行统计白点，每隔 31 列采样。用行、列计数峰值确定纵、横坐标，越过防抖阈值才更新。 | [img_box.v](./src/img_box.v) |
| 双轴控制 | X 控制水平，Y 控制俯仰。按 `frame_end` 分步调整，内部步长 `ANGLE_DELTA=5`。 | [cam_ctrl.v](./src/cam_ctrl/cam_ctrl.v) |
| 输出 | 选择控制来源，生成两路舵机 PWM 和一路电调 PWM，均为 50 Hz。 | [servo_control.v](./src/cam_ctrl/servo_control.v) |

显示时序为 `1650 × 750`，有效画面为 `1280 × 720`，标称刷新率为 60 Hz。摄像头帧率和跟随响应速度需要单独测量。

<details>
<summary><strong>像素计算、投影定位与动态防抖</strong></summary>

将 RGB565 的每个通道扩展至 8 位后，按下式计算 YCbCr。

```text
Y  = ( 77R + 150G +  29B        ) >> 8
Cb = (-43R -  85G + 128B + 32768) >> 8
Cr = (128R - 107G -  21B + 32768) >> 8
```

[3×3 窗口](./src/matrix_3x3_16bit.v) 和[比较排序网络](./src/sort.v) 生成中值。顶层只把 `u1_Median` 的输出送入腐蚀模块，`u2_Median`、`Dilate` 和 `face_box_denoise` 未参与当前路径。

横坐标为最大采样列索引乘以 `col_gap`，纵坐标为白点最多的行号。横纵防抖阈值初值分别为 100 和 60，目标值取相应投影峰值的 2/3，偏差超过当前阈值约 1/4 时更新。黄色框表示防抖范围，无法据此测量人脸大小。

</details>

<details>
<summary><strong>坐标映射、姿态限幅与 PWM 脉宽</strong></summary>

```text
angle_x = x × 180 / 1280
angle_y = 180 − y × 180 / 720
duty_x  = 490 + angle_x × 600 / 180
duty_y  = 310 + angle_y × 280 / 180
```

视觉控制先对内部角度刻度做步进，再将映射值限幅并分别增加 X 轴 80、Y 轴 100 的安装补偿。刻度不代表实测机械角度。姿态分支按 `500 − Pitch × 4` 和 `750 + Yaw × 4` 计算，目标限幅区间分别为 310～590、410～1050。

[PWM_Generator.v](./src/cam_ctrl/PWM_Generator.v) 以 50 MHz 计数。50 Hz 对应周期 20 ms，高电平时间为 `20 ms × 控制值 / 10000`。例如 500、750、1000 分别对应 1.0、1.5、2.0 ms。

</details>

## 资源与时序

以下数据来自 **2025-11-28** 的 [GOWIN V1.9.12 布局布线报告](./impl/pnr/cam2dvi.rpt.txt)，仅代表该次构建。

| 资源 | 使用量 / 总量 | 占用率 |
| --- | ---: | ---: |
| Logic | 10,123 / 59,904 | 17% |
| Register | 6,067 / 60,780 | 10% |
| BSRAM | 56 / 118 | 48% |
| I/O Port | 86 / 297 | 29% |

同次[时序报告](./impl/pnr/cam2dvi_tr_content.html#L90-L95)记录了 934 个建立时间违例端点和 3 个保持时间违例端点。复现时请核对时钟约束和跨时钟路径，重新构建并检查时序收敛情况。

## 调试与已知限制

| 现象 | 建议检查 |
| --- | --- |
| 显示器无信号 | 将 `USE_TPG` 和 `DDR_BYPASS` 同时设为 `"true"`，重新编译验证测试图。测试图正常后恢复默认值，排查摄像头和 DDR3 初始化。 |
| 画面只有黑白色 | 默认显示肤色掩膜。若全黑，检查光照、摄像头配置和 Cb/Cr 阈值。 |
| 有十字线但不跟随 | 核对 `11` 档和 `j` 的回显，观察十字线是否随人移动，再测 D19、C20 脉宽。 |
| 串口无回显 | 核对两路波特率、共地、TX/RX、I/O 电平及 ASCII 或 HEX 发送方式。 |
| 舵机反向或抖动 | 断开负载后检查安装方向、坐标翻转、步长、补偿和有效行程。 |
| 目标消失后没有回中 | `img_box` 的 `face_valid` 尚未接入 `cam_ctrl`，控制器内部将其固定为 1。 |

<details>
<summary><strong>修改 RTL 前需要核对的边界条件</strong></summary>

- **采样列边界**。`1280 / 31` 整数截断后只有 41 个元素，索引范围为 0～40。`x=1271` 仍会命中采样条件并访问索引 41。
- **帧同步**。列峰值在帧末之后扫描，坐标也由帧末触发更新。请核对坐标对应的帧、初值和延迟。视觉与 PWM 分属 74.25 MHz、50 MHz 时钟域，当前没有完整握手。
- **步进与限幅**。Y 轴按固定步长调整，目标差小于步长时可能反复越过目标。安装补偿在限幅后叠加，姿态中间量使用无符号寄存器，均需验证实际行程。
- **复位与有效性**。PWM 计数器未使用 `rst`。`img_box` 要求行、列峰值都超过 100 才置位 `face_valid`，当前不能依靠它自动回中。
- **调整分辨率**。同步核对摄像头 LUT、视频时序、帧缓存 IP、3×3 窗口、定位计数和角度映射。

</details>

## 源码索引

| 从哪里开始 | 相关文件 |
| --- | --- |
| 工程与顶层连线 | [cam2dvi.gprj](./cam2dvi.gprj) · [top.v](./src/top.v) |
| 摄像头与显示 | [OV5640 寄存器表](./src/lut_ov5640_rgb565_1280_720.v) · [像素拼接](./src/cmos_8_16bit.v) · [显示时序](./src/vga_timing.v) |
| 分割与定位 | [image.v](./src/image.v) · [Median.v](./src/Median.v) · [Erode.v](./src/Erode.v) · [img_box.v](./src/img_box.v) |
| 串口与姿态 | [blue.v](./src/cam_ctrl/blue.v) · [ATK.v](./src/ATK.v) · [波特率分频](./src/cam_ctrl/integer_divider.v) |
| 双轴控制 | [cam_ctrl.v](./src/cam_ctrl/cam_ctrl.v) · [servo_control.v](./src/cam_ctrl/servo_control.v) · [PWM_Generator.v](./src/cam_ctrl/PWM_Generator.v) |

## 维护与致谢

- 维护者为 [杜鹏展](https://github.com/PengzhanDu)。[反馈问题](https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System/issues)时请附上板卡型号、工具版本、开关状态、串口数据和复现步骤。
- 图像处理相关 RTL 保留了 `xianyu_FPGA` 和 `hanshuo` 的作者信息。工程使用 Gowin 生成的 IP，使用或分发前请核对相应授权。
- [Tang Mega 60K 板卡文档](https://wiki.sipeed.com/hardware/en/tang/tang-mega-60k/mega-60k.html) · [Gowin Programmer 手册](https://cdn.gowinsemi.com.cn/SUG502E.pdf) · [Gowin 开发工具](https://www.gowinsemi.com/en/document/main/database/14/)
