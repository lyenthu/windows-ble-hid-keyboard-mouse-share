# 变更记录（相对上游 abhishek-raj/windows-ble-hid v0.7.0）

本仓库基于上游 `v0.7.0`（commit 7553b74），以下为本增强版的改动。

## 新增功能

### 1. 自动重连（Auto-reconnect）

**文件**：`src/BleHid.Core/BleHidPeripheral.cs`

- 目标设备断开时，记录"断开前正在驱动的设备 ID"，并切回本机（保留原安全行为）；
- 该设备重新连接（`ConnectionStatus == Connected`）时，自动切回它并恢复输入转发，
  无需用户手动按 `Ctrl+Alt+CapsLock`；
- 用户手动选择「本机」或其它设备时，取消待执行的自动重连，不干扰手动操作。

**原理**：在 `OnConnectionStatusChanged` 中增加对 `Connected` 状态的处理，并新增
`_reconnectTargetId` 字段记录重连目标。

**限制**：仅覆盖"设备主动重连"场景。若宿主系统在彻底断开后必须手动点「连接」，
电脑端收不到 `Connected` 事件，仍需在设备端手动连接。

### 2. 默认自动捕获（Auto-capture on start）

**文件**：`src/BleHid.App/Services/PeripheralService.cs`

- 应用 `StartAsync` 成功后自动调用 `StartCaptureAsync(armEarly: true)`；
- 启动即进入捕获会话（输入默认留在本机，等目标设备订阅/重连后自动转向），
  无需用户手动点击「Capture keyboard and mouse」。

## 未改动

- HID 协议实现、GATT 服务、输入钩子、CLI、本地化等均与上游一致；
- 上游英文 README、DEVELOPMENT.md 等文档原样保留。

## 许可

沿用上游 MIT License，保留原作者版权声明（见 LICENSE）。
本仓库增量改动同样以 MIT 发布。
