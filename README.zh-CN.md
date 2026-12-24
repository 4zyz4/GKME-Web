<p align="center">
  <img src="assets/icon-192.png" alt="GKME-Web" width="128"/>
</p>

<h1 align="center">GKME-Web</h1>

<p align="center">
  <strong>G</strong>amepad <strong>K</strong>eyboard <strong>M</strong>ouse <strong>E</strong>mulator — 网页手柄<br/>
  GKME 家族中的浏览器控制器端
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-blue.svg" alt="License: GPL v3"/></a>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

用手机浏览器把手柄虚拟出来：打开电脑端 GKME 提供的「网页手柄」地址，即可把浏览器变成一台虚拟游戏手柄，无需安装 App、无需数据线。

- 💬 软件 QQ 群：**639317971**
- 🖥️ 配合电脑端使用：[GKME-Windows](../GKME-Windows)（内嵌 HTTP + WebSocket 服务，负责托管本项目）
- 📱 Android 端与整体项目：[GKME](../GKME)

## 目录

- [功能特性](#功能特性)
- [界面截图](#界面截图)
- [工作原理](#工作原理)
- [快速上手](#快速上手)
- [部署与集成](#部署与集成)
- [系统要求](#系统要求)
- [项目结构](#项目结构)
- [开源协议](#开源协议)

---

## 功能特性

### 🔌 连接

| 功能 | 说明 |
|------|------|
| **网页直连** | 浏览器打开电脑端给出的地址即可连接，无需安装任何 App |
| **WebSocket 传输** | 与电脑端内嵌服务建立 WebSocket（同源 `/ws`），复用与 Android 端一致的 protobuf 协议，仅把 UDP 分帧换成了 WebSocket 二进制帧 |
| **自动重连** | 断线后按指数退避自动重连（上限 5 秒） |
| **设备标识与命名** | 首次访问生成并持久化设备 ID 与设备名（`localStorage`），便于电脑端区分多个浏览器 |
| **电量上报** | 经 Battery API 读取并上报电量与充电状态 |

### 🎮 虚拟手柄

| 功能 | 说明 |
|------|------|
| **完整按键** | ABXY、肩键 LB/RB、线性扳机 LT/RT、选择/菜单/主页/分享、左右摇杆按下 (L3/R3)、麦克风静音 |
| **摇杆** | 左/右摇杆，支持触摸板（速度）模式与死区；绘制摇杆帽并显示 L/R 文本 |
| **十字键** | 一体十字键与四向独立方向键 |
| **触摸板** | 手柄触摸板区域 |
| **鼠标板** | 触摸板式鼠标：单击 / 双指 / 三指点击、双击后拖拽、单指移动光标、双指 / 三指滚动，可配置灵敏度、加速度、滑动阈值、滚动灵敏度与方向反转；可切换「精确触摸板」模式，把 5 点以内原始触点上报给电脑，由电脑识别光标移动、轻点与多指手势 |
| **鼠标键** | 左键、右键、中键、后退、前进五键（与鼠标板手势键位分开保存，互不干扰） |
| **键盘** | 完整键盘布局（字母 / 数字 / 功能键 / 修饰键 / 方向键等），支持 Shift 上档与自动保持修饰键 |
| **自定义按键盘** | 完整的键盘映射（字母/数字/功能键/修饰键等），支持四向 / 八向模式与 Shift 上档字符 |
| **宏** | 全局宏库：在游戏界面录制映射后的最终输出（按键 / 摇杆 / 扳机 / 键盘 / 鼠标 / 触摸板），支持长按触发、循环与独占播放；详情页用曲线和按按键分行的短横线预览整条宏，支持缩放、平移与首尾裁切；单宏 JSON 可导入导出，导出布局时会内嵌该布局引用到的宏并在导入时询问 |
| **实体手柄转发** | 经浏览器的 Gamepad API 读取标准映射手柄的按键 / 摇杆 / 扳机并转发；每个布局可在「全局设置 → 实体手柄」里重映射按键、调整摇杆塑形并映射 4/8 向按钮、左右摇杆或鼠标，以及把实体触摸板改为鼠标手势 |
| **体感（陀螺仪）** | 经 DeviceMotion 读取手机陀螺仪与加速度计，支持与 Android 相同的六种行为：手柄体感、转鼠标、转左右摇杆视角、转左右摇杆方向（加速度计方向盘）；可配置握持方向、激活方式（始终开启 / 按住指定按钮）、基准方向、坐标系、灵敏度与死区 / 反死区。灵敏度曲线暂无编辑器（导入的曲线会保留但不生效） |

#### 鼠标板手势（默认值，可在编辑器中修改）

| 手势 | 默认动作 |
|------|----------|
| 单指轻点 | 左键单击 |
| 双指轻点 | 右键单击 |
| 三指轻点 | 中键单击 |
| 双击后滑动 | 左键拖拽 |
| 单指滑动 | 移动光标 |
| 双指 / 三指滑动 | 滚动 |

鼠标板按「指针速度」计算加速度（与触控采样率、发送间隔无关）；双击判定窗口 200 ms，滑动判定阈值默认 4 px。网页端走 WebSocket，等同于 Android 的 Wi-Fi / USB 连接，滚动量按 120 计数单位下发（蓝牙为 1 计数单位）。

### 🎨 布局与外观

| 功能 | 说明 |
|------|------|
| **布局自定义** | 拖拽调整位置和大小，编辑网格仅在拖拽/缩放时淡入淡出 |
| **全局设置** | 编辑布局时可打开每个布局独立的「全局设置」页：网格开关 / 密度、体感映射（握持方向、激活方式、行为、基准方向、坐标系、灵敏度、死区），以及实体手柄的全部映射（按键、摇杆、4/8 向、鼠标、触摸板手势）；摇杆曲线、陀螺仪灵敏度曲线与音量键映射不在此版本范围内 |
| **布局预设** | 内置「完整控制器 / 键盘 / 鼠标」三套布局，可新建、编辑、复制、重命名、删除、恢复默认，带图形化预览卡片，预设可导出 / 导入 JSON（导出时一并打包布局引用的宏） |
| **按住时阻止** | 自定义按键 / 宏按键可配置「按住时阻止其他按键」：锁定列表中的输出，已按住的先松开；可选择松开后是否恢复被强制松开的按键 |
| **按键样式** | Xbox / PlayStation / Nintendo Switch 三种样式 |
| **描边粗细** | 控件描边使用实际屏幕像素（对齐 Android） |

### ⚡ 触觉与设置

| 功能 | 说明 |
|------|------|
| **按键震动** | 按下 / 松开可分别配置震动，支持自定义时长 |
| **游戏震动** | 可映射到手机马达（[Vibration API](https://developer.mozilla.org/docs/Web/API/Vibration_API)）或实体手柄马达（Gamepad API `dual-rumble`），支持交换左右马达 |
| **设置按钮快捷操作** | 在设置按钮上滑动即可执行快捷操作，可配置 4 / 8 方向：上 / 下一个布局、打开布局选择器、打开设置、打开宏界面、启动 / 停止服务（网页端打开连接页）、编辑当前布局 |
| **轮询率** | 30–1000 Hz 可选 |
| **保持屏幕常亮** | 经 Screen Wake Lock API 让屏幕保持常亮 |
| **息屏模式（近似）** | 用遮罩近似 Android 的息屏模式 |
| **重置** | 一键重置全部设置或当前预设 |
| **关于页** | 与 Android 端一致的关于页：应用信息、连接方式、开源项目链接、GPLv3 协议全文、作者与赞助入口 |

### 📲 作为 PWA

| 功能 | 说明 |
|------|------|
| **添加到主屏幕** | 提供 `manifest.webmanifest`，`display: standalone` |
| **强制横屏** | 清单声明 `orientation: landscape`，iOS 上以 CSS 旋转强制横屏并给出全屏提示 |
| **应用图标** | 192 / 512 图标及 Apple Touch Icon |

---

## 界面截图

<p align="center">
  <a href="assets/screenshots/zh/gamepad.png"><img src="assets/screenshots/zh/gamepad.png" alt="完整控制器布局" width="100%"/></a>
</p>

<p align="center"><strong>完整控制器</strong> — ABXY、肩键与线性扳机、双摇杆、十字键、触控板与设置按钮，横屏一屏收纳</p>

| 键盘 | 鼠标垫 |
|:---:|:---:|
| <a href="assets/screenshots/zh/keyboard.png"><img src="assets/screenshots/zh/keyboard.png" alt="键盘布局"/></a> | <a href="assets/screenshots/zh/mouse.png"><img src="assets/screenshots/zh/mouse.png" alt="鼠标垫布局"/></a> |
| **键盘** — 完整 75% 键盘，支持 Shift 与粘滞修饰键 | **鼠标垫** — 触控板式鼠标，支持手势、精确模式与陀螺仪 |

| 布局编辑器 | 全局设置 |
|:---:|:---:|
| <a href="assets/screenshots/zh/editor.png"><img src="assets/screenshots/zh/editor.png" alt="布局编辑器"/></a> | <a href="assets/screenshots/zh/global-settings.png"><img src="assets/screenshots/zh/global-settings.png" alt="全局设置"/></a> |
| **布局编辑器** — 拖动移动与缩放，编辑网格仅在拖动/缩放时淡入 | **全局设置** — 单布局的网格、体感与完整实体手柄映射 |

| 宏预览 | 布局预设 |
|:---:|:---:|
| <a href="assets/screenshots/zh/macros.png"><img src="assets/screenshots/zh/macros.png" alt="宏预览"/></a> | <a href="assets/screenshots/zh/presets.png"><img src="assets/screenshots/zh/presets.png" alt="布局预设"/></a> |
| **宏预览** — 摇杆/扳机曲线与逐按键刻度行，支持缩放、平移与两端裁剪 | **布局预设** — 内置「完整控制器 / 键盘 / 鼠标」预设与预览卡片 |

---

## 工作原理

浏览器被电脑端当作一个 GKME「控制器设备」：

1. 电脑端 GKME 启动内嵌 HTTP + WebSocket 服务，托管本项目静态文件并给出访问地址（默认端口 `37285`）；
2. 浏览器加载页面后向同源 `/ws?id=…&name=…` 发起 WebSocket 连接；
3. 握手时发送 `Hello`，随后持续上行 `GamepadInput`；
4. 每个二进制帧为 `[1 字节类型][protobuf 负载]`，类型常量与 Android 端 UDP 传输一致；
5. 电脑端把 `Vibration`、`LED`、`TestTone` 等消息下行回浏览器，驱动触觉反馈。

protobuf 定义来自电脑端的 `proto/gamepad_state.proto`，在浏览器侧由 `js/proto.js` 手工编解码。

---

## 快速上手

1. 在电脑上运行 GKME（Windows 端），启动服务；
2. 查看界面中显示的「网页手柄」地址（形如 `http://192.168.x.x:37285/`）；
3. 手机与电脑连入同一局域网，用手机浏览器打开该地址；
4. 点击「连接 / 进入全屏」，即可开始操控。建议横屏使用以获得完整布局。

> 首次连接需手动点击；页面会显示连接状态与字节统计。

> 体感（陀螺仪 / 加速度计）只在**安全上下文**下可用，默认的 `http://192.168.x.x:37285/` 不会开放传感器。需要体感时，请在电脑端网页手柄卡片勾选 **「HTTPS（体感）」**（内置自签名证书，无需域名），改用卡片上的 `https://` 地址访问；手机首次打开时点「高级 → 继续访问 192.168.x.x（不安全）」即可。

---

## 部署与集成

本项目是**纯静态、零构建、零依赖**的前端：直接托管 `index.html`、`css/`、`js/`、`assets/` 与 `manifest.webmanifest` 即可。但它依赖电脑端提供的同源 WebSocket 桥接服务，因此常规用法是与 [GKME-Windows](../GKME-Windows) 一同使用。

- **作为子模块集成**：[GKME](../GKME)（Android）与 [GKME-Windows](../GKME-Windows) 都通过 Git 子模块引用本项目，分别检出在 `android/src/main/assets/web` 与 `GKME-Web/`。克隆这些仓库时请使用 `--recursive`，或执行 `git submodule update --init`；
- **随电脑端打包**：`GKME.csproj` 会把子模块内容打包到输出的 `web\` 目录，由内嵌 `WebServer` 托管；
- **开发调试**：`WebServer` 也会在开发目录下向上查找仓库根部的 `GKME-Web` 子模块目录；
- **本地预览**：可用任意静态服务器打开页面查看界面，但连接功能需电脑端服务。

---

## 系统要求

| 项目 | 要求 |
|------|------|
| 浏览器 | 支持 WebSocket 与 ES Modules 的现代移动浏览器（Chrome / Edge / Safari 等） |
| 手柄 | 支持 WebSocket 的本机电脑，运行 GKME 电脑端 |
| 屏幕方向 | 建议横屏；iOS 全屏需「添加到主屏幕」 |
| 震动 | 手机马达需浏览器支持 Vibration API（多见于移动端）；实体手柄马达需 Gamepad API 暴露 `vibrationActuator` |
| 体感 | 需浏览器支持 DeviceMotion API，且页面处于安全上下文（HTTPS 或 localhost）；iOS 13+ 还需用户手势授权。电脑端网页手柄卡片勾选「HTTPS（体感）」即可（自签名，首次需点「高级 → 继续访问 192.168.x.x（不安全）」） |
| 保持常亮 | 需浏览器支持 Screen Wake Lock API |
| 多指触摸（iOS） | 需关闭 iOS 辅助功能「缩放」（见下方说明） |

> **iOS 辅助功能「缩放」会抢占多指触摸**
>
> 该功能在系统层识别多指手势，不经过网页的触摸处理流程，页面上的 `touch-action`、`preventDefault()` 都无法拦截。开启后，当触摸点数量发生变化（例如已按住一指、再同时按下两指）时，iOS 会对**已经按下**的手指派发 `pointercancel`，表现为「原来的触摸点消失」——按键被松开、鼠标板触点少一个；新按下的手指则不受影响。
>
> 使用网页手柄前请在「设置 → 辅助功能 → 缩放」中关闭它（或关闭「手势」相关子项）。

---

## 项目结构

```
GKME-Web/
├── index.html              # 入口页面（画布、连接遮罩、设置面板、编辑浮窗）
├── manifest.webmanifest    # PWA 清单
├── css/
│   └── style.css           # 全部样式
├── js/
│   ├── app.js              # 应用控制器：串联连接、布局、输入、触觉与设置
│   ├── protocol.js         # WebSocket 传输与设备标识
│   ├── proto.js            # protobuf 手工编解码
│   ├── controls.js         # 控件目录、HID 码与标签映射
│   ├── layout.js           # 布局引擎与渲染（核心）
│   ├── editor.js           # 布局编辑器
│   ├── macro.js            # 宏数据模型、持久化与录制采样
│   ├── macro-page.js       # 宏设置页、详情页（预览 / 裁切）与宏选择器
│   ├── macro-preview.js    # 宏曲线 / 时间轴预览与裁切交互
│   ├── global-settings.js  # 布局级「全局设置」页（网格 / 体感 / 实体手柄映射）
│   ├── physical.js         # 实体手柄映射、摇杆塑形/路由与触摸板设置
│   ├── gyro.js             # 体感映射模型（陀螺仪 / 加速度计 → 鼠标 / 摇杆）与加速度计方向盘
│   ├── sensors.js          # DeviceMotion 传感器读取、权限与握持方向重映射
│   ├── picker.js           # 映射键值选择器（手柄 / 鼠标 / 键盘）
│   ├── presets.js          # 内置布局预设
│   ├── state.js            # 设置与预设持久化
│   ├── settings-pages.js   # 设置页构建
│   ├── haptics.js          # Vibration / Gamepad 触觉
│   ├── dialog.js           # 弹窗
│   ├── license.js          # 内置 GPLv3 协议全文（关于页使用）
│   ├── dom.js              # DOM 辅助
│   ├── icons.js            # 图标
│   └── orientation.js      # 屏幕方向与全屏
└── assets/                 # 图标与图片
```

---

## 开源协议

本项目基于 [GNU General Public License v3.0](LICENSE) 发布。

Copyright (C) 2025 4zyz4

```
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```
