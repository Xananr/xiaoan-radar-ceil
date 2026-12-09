# xiaoan-radar-ceil

Yeelight 吸顶灯（`yeelink.light.ceil65`，ESP32-C3-WROOM-02，4MB flash）的 ESPHome 替换固件。

## 设备身份与命名

- **设备名固定**：`xiaoan-radar-ceil`（所有同型号灯共用同一个 API/mDNS 名，不写死 device_id，不用 MAC 后缀）。
- **配网热点名唯一**：`xiaoan-radar-ceil-<4位hex>`，由完整 6 字节 MAC 折叠成 16bit 得到，例如本机 `34:FA:1C:AA:16:77` → `xiaoan-radar-ceil-273E`。多台灯同时配网不会重名。热点免密，配网走 captive portal。
- WiFi 运行时可配，固件不编译任何 SSID/密码；API/OTA 明文、Web 免密（建议放在隔离的 IoT VLAN）。

## 功能

- **灯**：标准 HA 色温灯实体「灯」，亮度 + 色温 2700K~6500K，冷光 GPIO4 / 暖光 GPIO5，`gamma_correct: 1.0` 保持原厂 10bit 线性手感；GPIO3 补光跟随亮度不单独暴露。上电默认状态可选 关灯 / 开灯 / 保持上次状态，**默认关灯**（调试期禁止默认开灯）。
- **雷达 presence**：独立实体「人体存在」（GPIO6 电平，1=有人/0=无人；UART 不传状态），光敏 `pt=1` 固化以保证触发。
- **米家语义参数**：感应范围 1~5m（默认 4.5m）→ `#set rg <cm>`；延时 5~300s（默认 10s）→ `#set dl <s>`；感应灵敏度 低/中/高 → 切 mt[0..9]/ps[0..9] 阈值数组（高=原厂默认精确复刻，中/低为工程近似）。配置以固件为准，开机全量下发。
- **IP 地址**：text_sensor「IP 地址」上报 STA 拿到的 IP。
- **实体清单（13）**：在线、人体存在、灯、市电检测电压、运行时长、WiFi 信号、IP 地址、重启设备、感应范围、延时、感应灵敏度、上电默认状态、固件更新。注：ESPhome 这版把同平台纯中文名 sanitize 成下划线（字数相同会冲突），故「在线状态」取名「在线」、「无人延时」取名「延时」以规避，其余实体均为纯净中文名无字母后缀。

## OTA 更新源

固件内置更新源：`https://fastly.jsdelivr.net/gh/Xananr/xiaoan-radar-ceil@latest/manifest.json`

根目录 `manifest.json` + `firmware.ota.bin` 是当前版本；HA 里的「固件更新」实体每 6 小时检查一次。

## 版本与归档

- 每次发版把固件按版本归档到 `archive/<版本>/`（含 `firmware.ota.bin`、`firmware.factory.bin`），根目录始终只放当前版本供 OTA。
- `archive/1`、`1.0.5`、`1.0.6`、`1.0.8`、`1.0.9`、`1.0.10` 是从已弃用仓库 `Xananr/ceil65-ha` 迁移来的历史固件；`archive/2.0.0`、`2.0.1` 为本仓库版本。
- 历史 release 也打 tag：`esphome-xiaoan-radar-ceil-v<版本>`。

## 适用硬件 / 复制

同型号 Yeelight ceil65 直接烧 `firmware.factory.bin`（首次）或 OTA 刷 `firmware.ota.bin`。**复制固件到其他灯无需改任何配置**：设备名固定，热点名按各自 MAC 自动生成唯一后缀。

编译配置见 `ceil65.yaml`。首次编译可能因本机文件读拦截报 `httplib.h`，用 `ditto` 从 esphome site-packages 复制到 build 目录后重编即可。
