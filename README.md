<div align="center">
  <h1>Yanzhou Chen</h1>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&duration=3000&pause=1800&color=287FD0&center=true&vCenter=true&width=510&height=46&lines=Robotics+%26+Computer+Vision;From+pixels+to+pick-and-place" alt="Robotics and Computer Vision · From pixels to pick-and-place" width="510">
  <p>我在机器人竞赛中做视觉识别和任务控制，平时也画 PCB、写浏览器脚本。</p>
</div>

## 🤖 Robotics

**[睿抗 RAICOM · 机器狗分拣与配送](https://github.com/c2451134117-cyber/ruikang-competition)**

机器狗循迹接近箱体，用激光雷达定位，再从四个角度读取标牌。树莓派 CM5 通过 NCNN 运行 YOLO26，对多帧结果投票，确定红球和蓝球各自的投放位置。

[任务流程](https://github.com/c2451134117-cyber/ruikang-competition/blob/master/docs/architecture.md) · [多帧投票与复核](https://github.com/c2451134117-cyber/ruikang-competition/blob/master/xgo26_ws/xgo26/inspection_runner.py)

**[ISCC · 智慧药房配送机器人](https://github.com/c2451134117-cyber/pharmacy_ISCC)**

我和队友用 ROS 1 协调两辆车轮流送样。车载模型识别检验窗口的忙闲状态和等待时间。两车通过 TCP 交接任务，接收端校验车号和序号，过滤重复或过期的消息。

[双车通信](https://github.com/c2451134117-cyber/pharmacy_ISCC/blob/main/scripts/tcp_link_v2.py) · [单车网页控制台](https://github.com/c2451134117-cyber/pharmacy_ISCC/blob/main/tools/web_console/README.md)

## 🛠️ Hardware & Browser Tools

| 项目 | 实现细节 |
| --- | --- |
| [多波形发生器](https://github.com/c2451134117-cyber/ua741cp-waveform-generator-pcb) | 四片 UA741CP 生成正弦波、方波和三角波，附 PCB 工程与 NGspice 仿真。 |
| [物理实验预习](https://github.com/c2451134117-cyber/physics-lab-preexam) | 按题干和完整选项匹配乱序题目，提交前用 IndexedDB 加锁。[离线测试](https://github.com/c2451134117-cyber/physics-lab-preexam/blob/main/tests/szu.test.cjs) |
| [抖音续火助手](https://github.com/c2451134117-cyber/douyin-fire-helper) | 在[上游脚本](https://github.com/dr-190/ScriptCat-Douyin-Fire-Helper)基础上校验会话标题，重试时跳过当天已发送成功的会话。 |

## 🧰 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ros,opencv,raspberrypi,linux,js,nodejs,git&perline=8" alt="Python、ROS、OpenCV、Raspberry Pi、Linux、JavaScript、Node.js 和 Git" width="400">
</p>

## 🐍 Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/snake-dark.svg">
    <img src="assets/snake-light.svg" alt="贪吃蛇沿着过去一年的 GitHub 贡献日历移动" width="760">
  </picture>
</p>
