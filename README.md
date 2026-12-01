# 用电脑的键盘鼠标，直接控制鸿蒙 / iPhone / 安卓平板和手机
# Turn your Windows keyboard & mouse into a standard Bluetooth keyboard/mouse for HarmonyOS, iPhone, iPad and Android

**把 Windows 电脑变成一块标准蓝牙键盘 + 鼠标**，让手机 / 平板把它当成普通蓝牙键盘来连接——
**直接用电脑的实体键鼠操作平板和手机**。接收端 **不需要安装任何 App**，不需要 ADB、不需要 root、不改系统、不装华为电脑管家。

> Turn your Windows PC into a standard Bluetooth LE keyboard & mouse. Pair your phone/tablet with it like any ordinary Bluetooth keyboard and drive it with your real keyboard and mouse.
> **No app on the receiving device. No ADB, no root, no system changes, no vendor utilities.**

---

## 为什么用它 / Why

| 你能做到的 | What you get |
|---|---|
| 用电脑键盘在华为平板（HarmonyOS 鸿蒙）上打字 | Type on a HarmonyOS tablet with your PC keyboard |
| 用电脑鼠标操作 iPad / iPhone | Control iPad/iPhone with your PC mouse |
| 用电脑键鼠操作安卓手机、平板 | Drive Android phones and tablets |
| 一套键鼠，一键在多台设备之间切换 | One keyboard & mouse, switch between devices with a hotkey |

**实测可用 / Verified on real hardware**

| 设备 Device | 键盘 Keyboard | 鼠标 Mouse | 说明 Notes |
|---|---|---|---|
| **HarmonyOS 7.0**（华为 MatePad Edge） | ✅ | ✅ | 本文实测 / tested here |
| **Android 12–16** | ✅ | ✅ | Android 11 及更早可能不兼容 |
| **iPhone / iPad (iOS/iPadOS)** | ✅ | ✅ | 鼠标需开启「辅助触控 AssistiveTouch」 |
| **macOS** | ✅ | ✅ | |
| **Windows 11** | ✅ | ✅ | 配对时选标有 PC 的那条 |

---

## 特色 / Features

- **即插即用**：电脑充当蓝牙键盘，平板/手机零安装 / zero install on the receiving device
- **自动重连（本版增强）**：设备断开后重新连上，会自动切回该设备，不用手动切换
  *Auto-reconnect (added in this fork): returns to the device automatically once it reconnects.*
- **启动即捕获（本版增强）**：打开程序就直接开始转发键鼠，不用再点按钮
  *Auto-capture on launch (added in this fork).*
- **多设备一键切换**：`Ctrl+Alt+CapsLock` 在本机与各设备之间轮换
- **紧急切回**：`Ctrl+Alt+Q` 立刻把键鼠还给电脑

---

## 下载与安装 / Download & Install

1. 打开本仓库右侧 **Releases**，下载 `BleHid-App-win-x64.zip`
2. 解压到任意目录（**整个文件夹一起解压**，不要只拿出 exe）
3. 双击 **`BleHid.App.exe`** —— 免安装 .NET，直接运行
4. 在平板/手机的 **蓝牙设置** 里搜索你的**电脑名**，配对连接
5. 首次按一次 `Ctrl+Alt+CapsLock` 切到该设备；之后掉线重连会**自动切回**

> 英文：Download `BleHid-App-win-x64.zip` from **Releases**, extract the whole folder, run `BleHid.App.exe`. Pair from your phone/tablet's Bluetooth settings using your PC's name. Press `Ctrl+Alt+CapsLock` once to target the device; afterwards reconnects are automatic.

---

## 快捷键 / Hotkeys

| 快捷键 Hotkey | 作用 Action |
|---|---|
| `Ctrl+Alt+Q` | 停止转发，键鼠回到电脑 / return input to this PC |
| `Ctrl+Alt+CapsLock`（或 `Ctrl+D+C`） | 切换目标设备 / switch target device |

---

## 从源码构建 / Build from source

需要 .NET SDK 8.0 / requires .NET SDK 8.0:

```powershell
git clone <this repo>
dotnet build src\BleHid.App\BleHid.App.csproj -c Release
dotnet run   --project src\BleHid.App\BleHid.App.csproj -c Release
```

打包绿色版 / self-contained package:

```powershell
dotnet publish src\BleHid.App\BleHid.App.csproj -c Release -r win-x64 --self-contained true -o publish\BleHid-App-win-x64
```

---

## 已知限制 / Known limitations

- 电脑或程序重启后，部分设备（尤其安卓/鸿蒙）需要在蓝牙设置里手动点一次「连接」；
- 鸿蒙/安卓 的蓝牙空闲超时可能主动断开连接（本版的自动重连会尝试恢复）；
- iPhone 的鼠标指针需要开启「设置 → 辅助触控」；
- 旧版 Android（约 11 及更早）可能绑定到经典蓝牙而非 BLE，导致无输入。

---

## 本仓库相对上游的改动 / What this fork adds

- 自动重连 `src/BleHid.Core/BleHidPeripheral.cs`
- 默认自动捕获 `src/BleHid.App/Services/PeripheralService.cs`
- 中英文说明文档

详见 [CHANGES.md](CHANGES.md)。上游原始英文文档保留在 [README.upstream.md](README.upstream.md)，开发笔记见 [DEVELOPMENT.md](DEVELOPMENT.md)。

---

## 许可与致谢 / License & Credits

本项目基于 **[abhishek-raj/windows-ble-hid](https://github.com/abhishek-raj/windows-ble-hid)**（作者 Abhishek Raj，MIT 许可）改造，
保留上游 LICENSE 与版权声明；本仓库增量同样以 **MIT** 发布。

*Based on [abhishek-raj/windows-ble-hid](https://github.com/abhishek-raj/windows-ble-hid) by Abhishek Raj (MIT). Upstream LICENSE and copyright retained; this fork's changes are also MIT.*
