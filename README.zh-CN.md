# BleHid 中文增强版（自动重连 / 默认自动捕获 / 鸿蒙实测）

> 本项目基于 [abhishek-raj/windows-ble-hid](https://github.com/abhishek-raj/windows-ble-hid)（MIT 许可）。
> 原作者：Abhishek Raj。本仓库是在其基础上做的中文增强与鸿蒙/华为设备适配验证。

## 这是什么

把 Windows 电脑变成一块**标准蓝牙（BLE HID）键盘 + 鼠标**，让手机/平板把它当普通蓝牙键盘来配对使用。
**接收端无需安装任何软件**，只要设备支持蓝牙键鼠（Android / iOS / HarmonyOS / macOS / Windows 皆可）。

技术栈：Windows 内置 BLE 栈（WinRT `GattServiceProvider`）+ 标准 HOGP（HID over GATT）。

## 本增强版相对上游的改动

| 改动 | 说明 | 涉及文件 |
|---|---|---|
| **自动重连** | 目标设备断开后自动记住；一旦重新连接，自动切回该设备，无需手动按 `Ctrl+Alt+CapsLock` | `src/BleHid.Core/BleHidPeripheral.cs` |
| **默认自动捕获** | 应用启动后自动开始捕获会话（无需手动点「Capture keyboard and mouse」） | `src/BleHid.App/Services/PeripheralService.cs` |
| 鸿蒙实测验证 | 在 华为 MatePad Edge（HarmonyOS 7.0）+ 联想 R9000P（Windows 11）上完整验证键鼠可用 | 文档 |

> 说明：自动重连覆盖「设备主动重连」场景。若宿主系统（如某些 Android/鸿蒙版本）在彻底断开后
> 必须手动点「连接」才能恢复，则电脑端收不到重连事件，仍需在设备端点一下——这是协议/系统限制。

## 实测环境（已验证可用）

- 电脑：联想 Legion R9000P 2021（82JQ），Windows 11
- 平板：华为 MatePad Edge，HarmonyOS 7.0
- 蓝牙：MediaTek MT7921（BLE 外设广播能力实测全 True）

验证结果：键盘打字、鼠标移动/左键/右键/滚轮、`Ctrl+Alt+Q` 紧急切回 全部正常。

## 使用方法

### 方式一：直接运行（推荐给普通用户）

1. 从 Release 下载 `BleHid-App-win-x64.zip`，解压到任意目录；
2. 双击 `BleHid.App.exe`（**不需要**安装 .NET，已自包含）；
3. 应用会自动开始广播 + 自动进入捕获；
4. 在手机/平板蓝牙设置里搜索你的**电脑名**，配对；
5. 首次按 `Ctrl+Alt+CapsLock` 切到目标设备（之后掉线重连会自动切回）。

### 方式二：从源码构建

需要 .NET SDK 8.0：

```powershell
git clone <本仓库地址>
cd windows-ble-hid-test
dotnet build src\BleHid.App\BleHid.App.csproj -c Release
dotnet run --project src\BleHid.App\BleHid.App.csproj -c Release
```

自包含发布（免 .NET 运行时的绿色版）：

```powershell
dotnet publish src\BleHid.App\BleHid.App.csproj -c Release -r win-x64 --self-contained true -o publish\BleHid-App-win-x64
```

## 快捷键

| 快捷键 | 作用 |
|---|---|
| `Ctrl+Alt+Q` | 停止捕获 / 输入回到电脑 |
| `Ctrl+Alt+CapsLock`（或 `Ctrl+D+C`） | 切换目标设备（含切回本机） |

## 已知限制（继承自上游 + 实测补充）

- 电脑/BleHid 重启后，Android/鸿蒙可能需要手动点「连接」；
- 鸿蒙/Android 的 HID 空闲超时可能主动断开连接，导致输入切回电脑（自动重连会尝试恢复）；
- 旧版 Android（约 11）可能绑到 Classic 而非 LE 导致输入无效；
- iPhone 需要开启「辅助触控」才会显示鼠标指针。

更多上游细节见 [README.md](README.md)（英文原版）与 [DEVELOPMENT.md](DEVELOPMENT.md)。

## 许可

本项目沿用上游的 **MIT License**，保留原作者版权声明：

```
MIT License
Copyright (c) 2026 Abhishek Raj
```

本仓库的增量改动同样以 MIT 发布。详见 [LICENSE](LICENSE)。
