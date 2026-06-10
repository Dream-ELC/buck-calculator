# ⚡ Buck 降压变换器 — 参数计算器

> 功率级设计 · 器件选型 · 损耗估算 · 补偿网络 · 一键计算

在线使用：**[https://Dream-ELC.github.io/buck-calculator](https://Dream-ELC.github.io/buck-calculator)**

---

## 功能

输入 `Vin / Vout / Iout / fsw`，自动计算全套 Buck 电路设计参数：

- **功率级** — 占空比 D（含损耗修正）、电感量、纹波电流、CCM/DCM 临界点
- **电感选型** — 峰值/RMS/谷值电流、储能、铜损、饱和/温升电流建议
- **输出电容** — 最小容值、ESR 上限、预估纹波电压
- **功率器件** — MOSFET 耐压/导通损耗/开关损耗、二极管选型建议
- **环路补偿** — LC 双极点、ESR 零点、Type III 补偿网络初值
- **效率分布** — 各部件损耗分解、总效率估算
- **设计核查** — 自动参数检查与告警提示

## 快速开始

### 在线使用（推荐）

打开 [https://Dream-ELC.github.io/buck-calculator](https://Dream-ELC.github.io/buck-calculator)，直接输入参数即可。

支持 **4 组预设规格** 一键切换：

| 预设 | Vin | Vout | Iout | 典型场景 |
|------|-----|------|------|---------|
| 12V→5V/2A | 12V | 5V | 2A | 车载电子 |
| 24V→12V/3A | 24V | 12V | 3A | 工业控制 |
| 48V→5V/5A | 48V | 5V | 5A | 通信电源 |
| 28V→3.3V/1A | 28V | 3.3V | 1A | 嵌入式系统 |

### 本地使用

```bash
git clone https://github.com/Dream-ELC/buck-calculator.git
cd buck-calculator
# 用浏览器打开 index.html
```

或者直接下载 `index.html`，双击打开即可。

## 技术说明

- 占空比计算包含 **MOSFET Rds(on) 压降** 和 **二极管 Vf** 的损耗修正
- 电感电流峰值/RMS/谷值均基于纹波率精确计算
- 输出电容容值基于容性纹波分配，ESR 基于阻性纹波分配
- Type III 补偿网络为简化初值，**实机务必用环路分析仪实测验证**
- 效率估算覆盖 MOSFET（导通 + 开关）、二极管、电感（铜损 + 磁芯）

## 免责声明

计算结果仅供设计参考。实际电路性能受 PCB 布局、元件寄生参数、温度等因素影响，请以实测数据为准。

## License

MIT — 自由使用、修改、分发。

---

如有问题或建议，欢迎提 [Issue](https://github.com/Dream-ELC/buck-calculator/issues)。
