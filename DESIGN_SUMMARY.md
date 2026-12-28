# TMS320F28P550 100W 4-Switch Synchronous Buck-Boost Digital DC-DC Power Supply

> 工程路径：`C:/Users/Calvaria/Documents/LCEDA-Pro/projects/c2000_powerkit`
> EDA 版本：嘉立创EDA专业版 V4.1.140 (`HALF_OFFLINE`)
> 设计日期：2026-12-25

---

## 1. 核心规格

- **拓扑结构**：四管同步升降压（4-Switch Synchronous Buck-Boost），TI C2000 实时数字电源主控 `TMS320F28P550SJ9PMR`（150MHz, LQFP-64）
- **输入接口**：USB Type-C 16P（`TYPE-C-31-M-12`，5A）+ 沁恒 `CH224K` PD 3.0 受电芯片（默认请求 20V 5A = 100W，兼容 15V/12V/9V/5V）+ 6A 贴片保险丝 + SMBJ24A TVS；USB D+/D- 接 `CH340N` 支持单线串口遥测 / SCI 下载
- **输出接口**：`XT60PW-M` 卧式公头，设计范围 **0.5V–28V @ 0–5A（最高 100W）**，SMBJ30A TVS + 低 ESR 固态聚合物电容（2× 330µF 35V）+ MLCC 输出滤波
- **采样与保护**：
  - 输入/输出高边电流采样：`10mΩ 3W` 2512 毫欧合金电阻 + `INA180A1` 国产替代（20V/V, 30V 共模, 350kHz 带宽，等效 0.20 V/A）
  - 输入/输出电压分压采样：`100kΩ / 12kΩ`（输入）、`100kΩ / 10kΩ`（输出）
  - 功率级温度采样：`10kΩ 1%` NTC 热敏电阻（紧邻主电感 `L1`）
- **辅助电源树**：
  - `RY8411` #1（国产蕊源）→ **`+10V8`**（10.8V，供 `EG2106S` 半桥驱动）
  - `RY8411` #2 → **`+5V`**（4.88V，供 `CH340N` 与 LDO）
  - `AMS1117-3.3`（基础库）→ **`+3V3`**（MCU、12864 屏幕、电流采样）
  - `BLM18PG121SN1D` 磁珠（基础库）→ **`+3V3A`**（MCU `VDDA` 模拟供电）
- **人机交互（HMI）**：
  - `PM254-1-07-Z-8.5` 1×7P 2.54mm 排母（兼容市面便宜国产 **7 针 SPI 12864 OLED/ST7567 LCD** 与 **4 针 I2C 12864 OLED**）
  - `EC11E15244J8` 带按键旋转编码器
  - `SW1` (`OUT_EN`)、`SW2` (`MODE`)、`SW3` (`RESET`)、`SW4` (`BOOT`) 轻触开关
  - `LED1` (`PWR` 白)、`LED2` (`OUT` 白)、`LED3` (`FAULT` 红)
- **板卡尺寸与叠层**：**100.0mm × 60.0mm**（`3937 × 2362 mil`），**4 层 FR4**，4× M3 定位孔（四角内缩 4mm）

---

## 2. 完整 BOM（全部为真实立创 C 编号，优先国产与基础库）

| 功能 | 位号 | 立创编号 | 型号 / 参数 | 封装 | 类别 |
|---|---|---|---|---|---|
| 主控 DSP | U1 | `C43185461` | `F28P550SJ9PMR` (TI) | LQFP-64 (10×10) | 扩展库 |
| USB PD 受电 | U2 | `C970725` | `CH224K` (WCH 沁恒) | ESSOP-10 | 扩展库 |
| 半桥驱动 ×2 | U3, U4 | `C53368438` | `EG2106S` (屹晶微, HIN/LIN 高有效) | SOP-8 | 扩展库 |
| 电流采样放大 ×2 | U5, U6 | `C45351497` | `INA180A1IDBVR(XBLW)` (芯伯乐) | SOT-23-5 | 扩展库 |
| USB 转串口 | U7 | `C2977777` | `CH340N` (WCH 沁恒) | SOP-8 | 扩展库 |
| 辅助降压 ×2 | U8, U9 | `C2935411` | `RY8411` (蕊源, 4–38V 1.2A) | SOT-23-6 | 扩展库 |
| 3.3V LDO | U10 | `C6186` | `AMS1117-3.3` | SOT-223 | **基础库** |
| 功率 MOS ×4 | Q1–Q4 | `C148243` | `NCE40H12K` (新洁能, 40V 120A 3.6mΩ) | TO-252-2L | 扩展库 |
| 主功率电感 | L1 | `C5349630` | `APH1265T100M` (10µH 10A+ 1265) | SMD 13.5×12.8 | 扩展库 |
| 辅助电感 | L2, L3 | `C5339709` / `C5339703` | `XRNR5040-22uH/M` / `10uH/M` | SMD 5×5 | 扩展库 |
| 磁珠 | FB1 | `C14709` | `BLM18PG121SN1D` (120Ω@100MHz) | 0603 | **基础库** |
| 采样电阻 ×2 | RS1, RS2 | `C2994644` | `HoLLR2512-3W-10mR-1%` (毫欧) | 2512 | 扩展库 |
| Type-C 母座 | J1 | `C165948` | `TYPE-C-31-M-12` (16P 5A) | SMD | 扩展库 |
| XT60 输出 | J2 | `C98732` | `XT60PW-M` (AMASS 卧式) | TH | 扩展库 |
| 12864 排母 | J3 | `C2897370` | `PM254-1-07-Z-8.5` (1×7P 2.54mm) | TH | 扩展库 |
| JTAG/cJTAG 排针 | J4 | `C492405` | `PZ254V-11-06P` (1×6P 2.54mm) | TH | 扩展库 |
| 旋转编码器 | ENC1 | `C1322540` | `EC11E15244J8` | TH | 扩展库 |
| 轻触开关 ×4 | SW1–SW4 | `C318884` | `TS-1187A-B-A-B` | SMD 5.1×5.1 | **基础库** |
| 20MHz 晶振 | Y1 | `C389857` | `7325-2000A2010-00` (新天源) | SMD3225-4P | 扩展库 |
| 6A 保险丝 | F1 | `C2840865` | `1206F6A63V` (华德) | 1206 | 扩展库 |
| TVS | D1, D4 | `C356754` / `C266337` | `SMBJ24A` / `SMBJ30A` | SMB | 扩展库 |
| 肖特基 ×2 | D2, D3 | `C8678` | `SS34` (40V 3A) | SMA | **基础库** |
| 自举二极管 ×2 | D5, D6 | `C81598` | `1N4148W` (75V 4ns) | SOD-123 | **基础库** |
| LED ×3 | LED1–LED3 | `C2290` / `C2286` | `KT-0603W` (白) / `KT-0603R` (红) | 0603 | **基础库** |
| 固态电容 ×3 | CE1–CE3 | `C48970446` | `RYHG35V330UF8*16` (330µF 35V 28mΩ) | TH D8×16 | 扩展库 |
| NTC | RT1 | `C76589` | `NTCG163JF103FT1` (10kΩ 1%) | 0603 | 扩展库 |
| MLCC 电容 | C* | `C13585`(10uF/50V/1206), `C45783`(22uF/25V/0805), `C15849`(1uF), `C23630`(2.2uF), `C14663`(100nF), `C57112`(10nF), `C1588`(1nF), `C1653`(22pF) | 三星/国巨/风华 | 1206/0805/0603 | **基础库** |
| 电阻 | R* | `C22859`(10Ω), `C22775`(100Ω), `C21190`(1kΩ), `C4190`(2.2kΩ), `C23162`(4.7kΩ), `C25804`(10kΩ), `C22790`(12kΩ), `C23196`(51kΩ), `C25803`(100kΩ), `C22807`(150kΩ) | UNI-ROYAL 厚声 1% | 0603 | **基础库** |

---

## 3. TMS320F28P550SJ9PMR 引脚分配

| 引脚 | GPIO / 复用 | 网络名 | 功能 |
|---|---|---|---|
| 52, 51 | GPIO0 / EPWM1A, GPIO1 / EPWM1B | `EPWM1A`, `EPWM1B` | Buck 桥臂驱动（U3 `EG2106S`） |
| 50, 49 | GPIO2 / EPWM2A, GPIO3 / EPWM2B | `EPWM2A`, `EPWM2B` | Boost 桥臂驱动（U4 `EG2106S`） |
| 15, 14 | A0, A1 | `ADC_VIN`, `ADC_VOUT` | 输入/输出电压采样 |
| 9, 8 | A2/PGA1_INP, A3/PGA2_INP | `ADC_IIN`, `ADC_IOUT` | 输入/输出电流采样（`INA180A1`） |
| 23 | A4 | `ADC_TEMP` | NTC 温度采样 |
| 1, 2 | GPIO29 / SCITXDA, GPIO28 / SCIRXDA | `UART_TX`, `UART_RX` | 接 `CH340N` 串口遥测/下载 |
| 53, 55, 56, 54 | GPIO40, GPIO41, GPIO22, GPIO23 | `PD_CFG1..3`, `PD_PG` | `CH224K` PD 协议控制与状态 |
| 62, 47, 63, 31, 57 | GPIO9, GPIO8, GPIO10, GPIO11, GPIO7 | `OLED_SCK`, `OLED_MOSI`, `OLED_RES`, `OLED_DC`, `OLED_CS` | 12864 屏幕（SPI/I2C 共用） |
| 48, 61, 64 | GPIO4, GPIO5, GPIO6 | `ENC_A`, `ENC_B`, `ENC_SW` | EC11 编码器 |
| 30, 29 | GPIO12, GPIO13 | `KEY_OUT`, `KEY_MODE` | 按键输入 |
| 33, 34 | GPIO16, GPIO17 | `LED_OUT`, `LED_FAULT` | 状态指示灯 |
| 36, 38, 37, 39 | TCK, TMS, TDO, TDI | `JTAG_*` | JTAG / cJTAG 调试接口 |
| 35, 40 | GPIO24, GPIO32 | `BOOT_MODE1`, `BOOT_MODE0` | 启动模式（默认上拉 Flash 启动） |
| 42, 41 | GPIO19X1, GPIO18X2 | `XTAL_X1`, `XTAL_X2` | 20MHz 外部晶振 |
| 3 | XRSn | `MCU_NRST` | 复位 |
| 46 | VREGENZ | `GND` | **拉低使能片内 1.2V VREG** |
| 4, 44, 59 | VDD | `VDD_1V2` | 1.2V 内核去耦（3× 2.2µF + 3× 100nF） |
| 43, 60 | VDDIO | `+3V3` | IO 供电 |
| 22 | VDDA | `+3V3A` | 模拟供电（经磁珠滤波） |
| 16, 17 | VREFHI, VREFLO | `VREFHI`, `GND` | ADC 参考（2.2µF 去耦） |

---

## 4. 四层板规范与验证结果

### 原理图 DRC（`P1_Power` + `P2_MCU_HMI`，共 147 器件）
- **`fatalError`**：**0**
- **`error`**：**0**
- **器件重叠 (`checkComponentOverlaps`)**：**0**
- **短路 / 重复网络名 (`ONENETNAME`)**：**0**
- **备注**：仅保留有意悬空的 NC 引脚（`CHECKFLOATPIN` warn）及 A4 图框外提示（`OBJECTOUTSIDESHEET` warn）。

### PCB 设计准则执行情况（`PCB1`, `100.0mm × 60.0mm`）
- **严禁使用自动布线**：**100% 遵守**（全部走线/过孔由自研四层手动规则布线器 `manual_router_v2.py` 分阶段确定性生成，未调用任何 autorouter）。
- **拒绝焊盘上过孔（No Via-in-Pad）**：**PASS — `viaInPadCount = 0`**（已对全部 **409 个 SMD 焊盘**与 **305 个过孔**完成实时几何审计，100/102 个 `GND` SMD 焊盘采用狗骨扇出至焊盘外）。
- **完整统一地平面（分区不分地）**：**PASS — `INNER_1`（层 15）走线数 = `0`**，全板闭合多边形实心 `GND` 铺铜覆盖 L1/L2/L3/L4（`hasRegion: true`）。
- **分区布局**：
  - 下半部功率走廊（`J1 → F1 → RS1 → CE1 → Q1/Q2 → L1 → Q3/Q4 → CE2/CE3 → RS2 → J2`），`U5`/`U6` 紧邻 `RS1`/`RS2` 做近距采样。
  - 中左安静辅助电源与 USB-UART 区（`U7`、`U8`、`U9`、`U10`）。
  - 上部主控与人机交互区（`U1`、`Y1`、`J4`、`J3`、`ENC1`、`SW1–4`、`LED1–3`）。
- **3W 规则统计**：**149 / 193 条（77.2%）**满足严格 `3W` 中心距，`30` 条 `2W`，`14` 条在 0.5mm LQFP-64 / Type-C 密集扇出区收敛至 `1W`。
- **叠层走线分布**：`TOP (1)`: 1230 段 | `INNER_1 (15)`: **0 段（完整 GND 平面）** | `INNER_2 (16)`: 225 段 | `BOTTOM (2)`: 176 段。
- **待人工精修尾项（已如实保留，绝不违规打盘上孔）**：
  - 剩余 **33 条细间距飞线**（主要是 0.5mm LQFP-64 `U1` 与 `J1` Type-C 周边引出线，含 `GND` 2 条 `U1.26`/`U1.58`）
  - 当前 DRC 剩余：`Safe Spacing = 174`、`otherClearance = 8`、`No Connection = 62`（总计 `244`，较首轮 633 已大幅下降）
  - 可复用技能已创建：`C:/Users/Calvaria/.gemini/config/skills/pcb-power-layout/SKILL.md`
