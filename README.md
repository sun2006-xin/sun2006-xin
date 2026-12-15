<table>
<tr>
<td width="42%" align="center" valign="middle">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-portrait-dark.webp">
  <img src="./profile-portrait-light.webp" width="350" alt="用字符绘制的 smile.sun 本人头像">
</picture>
</td>
<td valign="middle">

## smile.sun

<img align="right" src="./saber.jpg" width="76" alt="Saber，小小的主页插画">

<img src="./profile-stack.svg" width="208" alt="嵌入式系统 · 边缘 AI">

我是一名在学嵌入式和电路设计的学生。喜欢从传感器接线开始，把固件、通信和上位机串起来，最后上板测一遍。

- **嵌入式与电路**：用 C/C++ 做 STM32、ESP32 项目，接过 I²C 传感器、SPI 屏和 UART 模块。现在在补模电和数电，想把选器件、画原理图和上电调试这几步也自己做起来。
- **设备通信与调试**：做过 RS-485 节点发现、地址分配和掉电恢复，也用 MQTT 接设备数据。做上位机时，我更关心怎么从一条异常曲线追到对应的原始帧。
- **边缘 AI 与视觉**：用过 OpenCV 和 YOLO，也在 ESP32-CAM 项目里探索过 MobileNetV2 量化模型的板端推理。我想弄明白同一个视觉任务，哪些适合在设备上跑，哪些留给电脑做更合适。

</td>
</tr>
</table>

### 一些项目是怎么来的

- **[AutoLink](https://github.com/sun2006-xin/autoLink) / [GrainSilo](https://github.com/sun2006-xin/Grainsilo-SmartProbe)**：做多节点粮仓探杆时，想减少手动配地址和重启后的配置问题，就把这部分拆成了 RS-485 协议。
- **[智慧大棚](https://github.com/sun2006-xin/smart-greenhouse) / [AgriVision](https://github.com/sun2006-xin/AgriVision)**：一个把传感器、设备联动和板端视觉放在同一套原型里；另一个在电脑上用 OpenCV 和 YOLO 做病虫害监测。
- **[波特工匠 BaudCraft](https://github.com/sun2006-xin/BaudCraft)**：做硬件时想同时看到设备发来的字节和对应的曲线，于是做了串口调试、实时波形和回放工具。
