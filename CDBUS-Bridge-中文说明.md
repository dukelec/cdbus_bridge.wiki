`CDBUS Bridge HS` 是一个 USB 转 RS485（CDBUS）的适配器。USB 接口支持 `High-Speed`, RS485 接口最高支持 50 Mbps.

![cdbridge_v6 1](https://github.com/user-attachments/assets/e3141ff8-3fee-4acd-a149-458dd60e1ef9)  
![cdbridge_v6 1_case](https://github.com/user-attachments/assets/945357b5-9a30-48f8-9b96-2e4a4a6c3a61)

 - 两个 RS485 端口在内部为直通连接，为了简化接线。

开关定义：
 - S1.1: 强制进入 bootloader 模式
 - S1.2: 在仲裁模式下，baud_l 的最大限制：  
   OFF: 默认 1 Mbps; ON: 默认 2 Mbps（可修改）
 - S2.1: 启用上拉电阻
 - S2.2: 启用终端电阻
 - S2.3: 启用下拉电阻
 - S2.4 (HW v6.2+): 与 S2.3 同时启用时，将 B 拉到 1.65 V，使信号 A 可作为 TTL 单线串口使用
 - S2.5 (HW v6.2+) / S2.4: 启用 5V 输出（使用外部电源供电时应关闭）

## 透传模式

 - PC 通过 USB 串口向 CDBUS Bridge 发送完整的 CDBUS 数据包（包含 CRC），Bridge 会原样转发到 RS-485 总线。
 - 从 RS-485 接收到的数据会原样通过 USB 串口发送回 PC。
 - PC 在打开 USB 串口时设置的波特率会用于 RS-485（在仲裁模式下会自动限制 baud_l）。
 - PC 必须在 USB 串口上启用 DTR 选项。
 - Bridge 的默认 RS-485 地址为 0. 如需修改，请参见下一节。
 - Raw 模式允许传输任意数据，而不需要遵循 CDBUS 字节格式 (HW v6.2+).

## 配置模式

CDBUS GUI 工具：https://github.com/dukelec/cdbus_gui

打开串口时，将波特率设置为 `52685`（`0xcdcd`）即可进入配置模式。

目标地址应设置为 `00:00:ff`。

修改配置后，向 `save_conf` 写入 1，即可将配置保存到 Flash。

如需恢复默认配置，可将 `magic_code` 修改为其他值，保存到 Flash，然后重新上电。

<img alt="cdgui" src="https://github.com/user-attachments/assets/49d82613-dec7-4b4d-a9ad-fcaa7cf5edea" />


## 下载源码

```
git clone --recursive https://github.com/dukelec/cdbus_bridge
```

对于其他硬件版本，请切换到对应的分支。

## 测试

```
git clone --recursive https://github.com/dukelec/cdbus_tools
```

```
cd cdbus_tools/
./cdbus_terminal.py --help
```

也可以使用通用串口调试工具进行回环测试。
例如，模拟节点 02 向节点 00 发送一个数据包（包含 CRC）：

```
02 00 01  cd  c1 99
```

如果硬件工作正常，应当能接收到完全相同的数据包。

