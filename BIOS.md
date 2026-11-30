# BIOS settings · Gigabyte Z370n Wifi

**BIOS version F14**

Start with **Save & Exit > Load Optimized Defaults**, then change the rows where the **Used** value is in bold. Every other setting keeps its default.

- ✅ = Dortania recommendation, from the OpenCore Install Guide, [Coffee Lake: Intel BIOS settings](https://dortania.github.io/OpenCore-Install-Guide/config.plist/coffee-lake.html#intel-bios-settings), plus the iGPU and dGPU settings.
- 🟠 = Personal preference: my own choice for this build, not needed to boot macOS.
- **Bold** = Used value changed from the default.
- Info-only lines (versions, temperatures, voltages, clock) are left out or summarized in one line per page. Device names (drives, USB sticks) are the ones in this build.

## Contents
- [M.I.T.](#mit)
- [System](#system)
- [BIOS](#bios)
- [Peripherals](#peripherals)
- [Chipset](#chipset)
- [Power](#power)
- [Save & Exit](#save--exit)
- [Not in the menu](#not-in-the-menu)
- [F14 quirks](#f14-quirks)

## M.I.T.
Submenus: Advanced Frequency Settings, Advanced Memory Settings, Advanced Voltage Settings, PC Health Status, Miscellaneous Settings and Smart Fan 5 Settings (its own full-screen page).

### Advanced Frequency Settings
_Info: rows with two values show the setting and the value in use: CPU Base Clock 100.00MHz, Host Clock Value 100.00MHz, Graphics Slice/UnSlice Ratio 30.00, CPU Clock Ratio 37, CPU Frequency 3.70GHz, System Memory Multiplier 21.33, Memory Frequency 2133MHz._

| Setting                               | Default  | Used     | Why | Comment                                     |
| ------------------------------------- | -------- | -------- | :-: | ------------------------------------------- |
| CPU Base Clock                        | Auto     | Auto     |     |                                             |
| Graphics Slice Ratio                  | Auto     | Auto     |     |                                             |
| Graphics UnSlice Ratio                | Auto     | Auto     |     |                                             |
| CPU Upgrade                           | Auto     | Auto     |     |                                             |
| Enhanced Multi-Core Performance       | Auto     | Auto     |     |                                             |
| CPU Clock Ratio                       | Auto     | Auto     |     |                                             |
| FCLK Frequency for Early Power On     | 1GHz     | 1GHz     |     |                                             |
| Extreme Memory Profile(X.M.P.)        | Disabled | Disabled |     | Same setting as in Advanced Memory Settings |
| System Memory Multiplier              | Auto     | Auto     |     |                                             |
| Memory Ref Clock                      | Auto     | Auto     |     |                                             |
| Memory Odd Ratio (100/133 or 200/266) | Auto     | Auto     |     |                                             |

The submenu Advanced CPU Core Settings sits between FCLK Frequency for Early Power On and Extreme Memory Profile(X.M.P.).

#### Advanced CPU Core Settings
_Info: values in use: CPU Clock Ratio 37 (3.70GHz), Uncore Ratio 43 (4.30GHz), Turbo Ratio 47/46/45/44/44/43 (1 to 6 cores active), Package Power Limit1 95 W (time 10), Package Power Limit2 118 W (time 33), Platform Power Limit1/2 and Power Limit3 95 W, DRAM Power Limit1/2 95 W (time 10), Core Current Limit 160 A, 6 CPU cores._

| Setting                                       | Default  | Used     | Why | Comment                                              |
| --------------------------------------------- | -------- | -------- | :-: | ---------------------------------------------------- |
| CPU Clock Ratio                               | Auto     | Auto     |     | Same setting as in Advanced Frequency Settings       |
| FCLK Frequency for Early Power On             | 1GHz     | 1GHz     |     | Same setting as in Advanced Frequency Settings       |
| AVX Offset                                    | Auto     | Auto     |     |                                                      |
| Uncore Ratio                                  | Auto     | Auto     |     |                                                      |
| CPU Flex Ratio Override                       | Disabled | Disabled |     |                                                      |
| CPU Flex Ratio Settings                       | 37       | 37       |     | Greyed out while CPU Flex Ratio Override is Disabled |
| Intel(R) Turbo Boost Technology               | Auto     | Auto     |     |                                                      |
| Turbo Ratio (1-Core Active) … (6-Core Active) | Auto     | Auto     |     | 6 settings, 1-Core to 6-Core                         |
| Package Power Limit1 - TDP (Watts)            | Auto     | Auto     |     |                                                      |
| Package Power Limit1 Time                     | Auto     | Auto     |     |                                                      |
| Package Power Limit2 (Watts)                  | Auto     | Auto     |     |                                                      |
| Package Power Limit2 Time                     | Auto     | Auto     |     |                                                      |
| Platform Power Limit1 (Watts)                 | Auto     | Auto     |     |                                                      |
| Platform Power Limit1 Time                    | Auto     | Auto     |     |                                                      |
| Platform Power Limit2 (Watts)                 | Auto     | Auto     |     |                                                      |
| Platform Power Limit2 Time                    | Auto     | Auto     |     |                                                      |
| Power Limit3 (Watts)                          | Auto     | Auto     |     |                                                      |
| Power Limit3 Time                             | Auto     | Auto     |     |                                                      |
| DRAM Power Limit1 (Watts)                     | Auto     | Auto     |     |                                                      |
| DRAM Power Limit1 Time                        | Auto     | Auto     |     |                                                      |
| DRAM Power Limit2 (Watts)                     | Auto     | Auto     |     |                                                      |
| DRAM Power Limit2 Time                        | Auto     | Auto     |     |                                                      |
| Core Current Limit(Amps)                      | Auto     | Auto     |     |                                                      |
| Turbo Per Core Limit Control                  | Auto     | Auto     |     |                                                      |
| No. of CPU Cores Enabled                      | Auto     | Auto     |     |                                                      |
| Hyper-Threading Technology                    | Auto     | Auto     | ✅  | Auto keeps it on                                     |
| Intel(R) Speed Shift Technology               | Auto     | Auto     |     |                                                      |
| CPU Enhanced Halt(C1E)                        | Auto     | Auto     |     |                                                      |
| C3 State Support                              | Auto     | Auto     |     |                                                      |
| C6/C7 State Support                           | Auto     | Auto     |     |                                                      |
| C8 State Support                              | Auto     | Auto     |     |                                                      |
| C10 State Support                             | Auto     | Auto     |     |                                                      |
| Package C State limit                         | Auto     | Auto     |     |                                                      |
| CPU Thermal Monitor                           | Auto     | Auto     |     |                                                      |
| Ring to Core offset (Down Bin)                | Auto     | Auto     |     |                                                      |
| CPU EIST Function                             | Auto     | Auto     |     |                                                      |
| Race To Halt (RTH)                            | Auto     | Auto     |     |                                                      |
| Energy Efficient Turbo                        | Auto     | Auto     |     |                                                      |
| Voltage Optimization                          | Auto     | Auto     |     |                                                      |
| Hardware Prefetcher                           | Auto     | Auto     |     |                                                      |
| Adjacent Cache Line Prefetch                  | Auto     | Auto     |     |                                                      |

There is no Intel Virtualization Technology (VT-x) option anywhere in F14; VMX is on anyway (see [F14 quirks](#f14-quirks)).

### Advanced Memory Settings
_Info: System Memory Multiplier 21.33, Memory Frequency 2133MHz, Profile DDR Voltage 1.20V. Memory: Corsair Vengeance LPX 2 × 16 GB, a 2133 kit._

| Setting                               | Default  | Used     | Why | Comment                                                                                            |
| ------------------------------------- | -------- | -------- | :-: | -------------------------------------------------------------------------------------------------- |
| Extreme Memory Profile(X.M.P.)        | Disabled | Disabled | 🟠  | Same 2133 MHz on this kit. Options: Disabled, Profile1 (also 2133MHz, 1.20V; no other rows change) |
| System Memory Multiplier              | Auto     | Auto     |     |                                                                                                    |
| Memory Ref Clock                      | Auto     | Auto     |     |                                                                                                    |
| Memory Odd Ratio (100/133 or 200/266) | Auto     | Auto     |     |                                                                                                    |
| Memory Boot Mode                      | Auto     | Auto     |     |                                                                                                    |
| Realtime Memory Timing                | Auto     | Auto     |     |                                                                                                    |
| Memory Enhancement Settings           | Normal   | Normal   |     |                                                                                                    |
| Memory Timing Mode                    | Auto     | Auto     |     |                                                                                                    |
| Memory Multiplier Tweaker             | Auto     | Auto     |     | Greyed out                                                                                         |
| Channel Interleaving                  | Auto     | Auto     |     | Greyed out                                                                                         |
| Rank Interleaving                     | Auto     | Auto     |     | Greyed out                                                                                         |

Submenus at the end: Channel A Memory Sub Timings and Channel B Memory Sub Timings.

#### Channel A Memory Sub Timings
_Info: every timing row is greyed out while Memory Timing Mode is Auto; the second column shows the timing in use (CL 15-15-15-36, tRC 50, tRFC 374, Command Rate 2, Round Trip Latency 50)._

| Setting                               | Default | Used | Why | Comment                                     |
| ------------------------------------- | ------- | ---- | :-: | ------------------------------------------- |
| Memory Timing Mode                    | Auto    | Auto |     | Same setting as in Advanced Memory Settings |
| Memory Boot Mode                      | Auto    | Auto |     | Same setting as in Advanced Memory Settings |
| **Channel A Standard Timing Control** |         |      |     |                                             |
| CAS Latency                           | Auto    | Auto |     |                                             |
| tRCD                                  | Auto    | Auto |     |                                             |
| tRP                                   | Auto    | Auto |     |                                             |
| tRAS                                  | Auto    | Auto |     |                                             |
| **Channel A Advanced Timing Control** |         |      |     |                                             |
| tRC                                   | Auto    | Auto |     |                                             |
| tWR                                   | Auto    | Auto |     |                                             |
| tCWL                                  | Auto    | Auto |     |                                             |
| tRRD_S                                | Auto    | Auto |     |                                             |
| tRRD_L                                | Auto    | Auto |     |                                             |
| tWTR_S                                | Auto    | Auto |     |                                             |
| tWTR_L                                | Auto    | Auto |     |                                             |
| tCCD_S                                | Auto    | Auto |     |                                             |
| tCCD_L                                | Auto    | Auto |     |                                             |
| tRFC                                  | Auto    | Auto |     |                                             |
| tRTP                                  | Auto    | Auto |     |                                             |
| tFAW                                  | Auto    | Auto |     |                                             |
| Command Rate(tCMD)                    | Auto    | Auto |     |                                             |
| **Channel A Misc Timing Control**     |         |      |     |                                             |
| tREFI                                 | Auto    | Auto |     |                                             |
| tREFIx9                               | Auto    | Auto |     |                                             |
| tXP                                   | Auto    | Auto |     |                                             |
| tXPDLL                                | Auto    | Auto |     |                                             |
| tPRPDEN                               | Auto    | Auto |     |                                             |
| tRDPDEN                               | Auto    | Auto |     |                                             |
| tWRPDEN                               | Auto    | Auto |     |                                             |
| tCPDED                                | Auto    | Auto |     |                                             |
| tAONPD                                | Auto    | Auto |     |                                             |
| tCKE                                  | Auto    | Auto |     |                                             |
| RFR Delay                             | Auto    | Auto |     |                                             |
| tXSDLL                                | Auto    | Auto |     |                                             |
| tXS Offset                            | Auto    | Auto |     |                                             |
| tZQOper                               | Auto    | Auto |     |                                             |
| tMOD                                  | Auto    | Auto |     |                                             |
| tRDRD_sg                              | Auto    | Auto |     |                                             |
| tRDRD_dg                              | Auto    | Auto |     |                                             |
| tRDRD_dr                              | Auto    | Auto |     |                                             |
| tRDRD_dd                              | Auto    | Auto |     |                                             |
| tRDWR_sg                              | Auto    | Auto |     |                                             |
| tRDWR_dg                              | Auto    | Auto |     |                                             |
| tRDWR_dr                              | Auto    | Auto |     |                                             |
| tRDWR_dd                              | Auto    | Auto |     |                                             |
| tWRWR_sg                              | Auto    | Auto |     |                                             |
| tWRWR_dg                              | Auto    | Auto |     |                                             |
| tWRWR_dr                              | Auto    | Auto |     |                                             |
| tWRWR_dd                              | Auto    | Auto |     |                                             |
| tWRRD_sg                              | Auto    | Auto |     |                                             |
| tWRRD_dg                              | Auto    | Auto |     |                                             |
| tWRRD_dr                              | Auto    | Auto |     |                                             |
| tWRRD_dd                              | Auto    | Auto |     |                                             |
| Round Trip Latency(DIMM0/Rank0)       | Auto    | Auto |     |                                             |
| Round Trip Latency(DIMM0/Rank1)       | Auto    | Auto |     |                                             |
| Round Trip Latency(DIMM1/Rank0)       | Auto    | Auto |     |                                             |
| Round Trip Latency(DIMM1/Rank1)       | Auto    | Auto |     |                                             |
| IoLatR0D0                             | Auto    | Auto |     |                                             |
| IoLatR1D0                             | Auto    | Auto |     |                                             |
| IoLatR0D1                             | Auto    | Auto |     |                                             |
| IoLatR1D1                             | Auto    | Auto |     |                                             |
| RttNom(Dimm0)                         | Auto    | Auto |     |                                             |
| RttNom(Dimm1)                         | Auto    | Auto |     |                                             |
| RttPark(Dimm0)                        | Auto    | Auto |     |                                             |
| RttPark(Dimm1)                        | Auto    | Auto |     |                                             |
| RttWr(Dimm0)                          | Auto    | Auto |     |                                             |
| RttWr(Dimm1)                          | Auto    | Auto |     |                                             |

#### Channel B Memory Sub Timings
The same settings as Channel A, with "Channel B" in the group names, all Auto by default and in use. The only difference in the timings in use: Round Trip Latency 51 (Channel A: 50).

### Advanced Voltage Settings
Submenus: Advanced Power Settings, CPU Core Voltage Control, Chipset Voltage Control, DRAM Voltage Control, Internal VR Control.

#### Advanced Power Settings

| Setting                        | Default | Used | Why | Comment |
| ------------------------------ | ------- | ---- | :-: | ------- |
| CPU Internal AC/DC Load line   | Auto    | Auto |     |         |
| CPU Vcore Loadline Calibration | Auto    | Auto |     |         |
| VAXG Loadline Calibration      | Auto    | Auto |     |         |

#### CPU Core Voltage Control
_Info: voltages in use: CPU Vcore 1.150V, CPU Graphics Voltage 1.150V, CPU VCCIO 0.960V, CPU System Agent Voltage 1.060V, VCC Substained 1.020V._

| Setting                        | Default | Used | Why | Comment    |
| ------------------------------ | ------- | ---- | :-: | ---------- |
| CPU Vcore                      | Auto    | Auto |     |            |
| Dynamic Vcore(DVID)            | Auto    | Auto |     | Greyed out |
| BCLK Adaptive Voltage          | Auto    | Auto |     |            |
| CPU Graphics Voltage (VAXG)    | Auto    | Auto |     |            |
| CPU VCCIO                      | Auto    | Auto |     |            |
| CPU System Agent Voltage       | Auto    | Auto |     |            |
| VCC Substained                 | Auto    | Auto |     |            |
| CPU Core PLL Overvoltage (+mV) | Auto    | Auto |     |            |
| RING PLL Overvoltage (+mV)     | Auto    | Auto |     |            |
| GT PLL Overvoltage (+mV)       | Auto    | Auto |     |            |
| SA PLL Overvoltage (+mV)       | Auto    | Auto |     |            |
| MC PLL Overvoltage (+mV)       | Auto    | Auto |     |            |

#### Chipset Voltage Control
_Info: PCH Core in use 1.000V._

| Setting  | Default | Used | Why | Comment |
| -------- | ------- | ---- | :-: | ------- |
| PCH Core | Auto    | Auto |     |         |

#### DRAM Voltage Control
_Info: voltages in use: DRAM Voltage 1.200V, DDRVPP Voltage 2.500V, DRAM Termination 0.600V._

| Setting                        | Default | Used | Why | Comment |
| ------------------------------ | ------- | ---- | :-: | ------- |
| DRAM Voltage (CH A/B)          | Auto    | Auto |     |         |
| DRAM Training Voltage (CH A/B) | Auto    | Auto |     |         |
| DDRVPP Voltage (CH A/B)        | Auto    | Auto |     |         |
| DRAM Termination (CH A/B)      | Auto    | Auto |     |         |

#### Internal VR Control
The same 16 settings repeat for four domains, in this order: SA, IA, RING and GT UNSLICE (for example SA VR Config Enable, IA VR Config Enable, RING VR Config Enable, GT UNSLICE VR Config Enable).

| Setting                 | Default  | Used     | Why | Comment                              |
| ----------------------- | -------- | -------- | :-: | ------------------------------------ |
| … VR Config Enable      | Enabled  | Enabled  |     | 4 settings: SA, IA, RING, GT UNSLICE |
| … AC Loadline           | 0        | 0        |     | 4 settings                           |
| … DC Loadline           | 0        | 0        |     | 4 settings                           |
| … PS Current Threshold1 | 80       | 80       |     | 4 settings                           |
| … PS Current Threshold2 | 20       | 20       |     | 4 settings                           |
| … PS Current Threshold3 | 4        | 4        |     | 4 settings                           |
| … PS3 Enable            | Enabled  | Enabled  |     | 4 settings                           |
| … PS4 Enable            | Enabled  | Enabled  |     | 4 settings                           |
| … IMON Slope            | 0        | 0        |     | 4 settings                           |
| … IMON Offset           | 0        | 0        |     | 4 settings                           |
| … VR Current Limit      | 0        | 0        |     | 4 settings                           |
| … VR Voltage Limit      | 0        | 0        |     | 4 settings                           |
| … TDC Enable            | Enabled  | Enabled  |     | 4 settings                           |
| … TDC Current Limit     | 0        | 0        |     | 4 settings                           |
| … TDC Time Window       | 1 ms     | 1 ms     |     | 4 settings (IA shows just 1)         |
| … TDC Lock              | Disabled | Disabled |     | 4 settings                           |

### PC Health Status
_Info: Case Open YES, CPU Vcore, CPU VCCSA, DRAM Channel A/B Voltage, +3.3V, +5V, +12V and CPU VAXG voltages._

| Setting                | Default  | Used     | Why | Comment |
| ---------------------- | -------- | -------- | :-: | ------- |
| Reset Case Open Status | Disabled | Disabled |     |         |

### Miscellaneous Settings

| Setting              | Default  | Used     | Why | Comment |
| -------------------- | -------- | -------- | :-: | ------- |
| Max Link Speed       | Auto     | Auto     |     |         |
| 3DMark01 Enhancement | Disabled | Disabled |     |         |

### Smart Fan 5 Settings
_Info: a fan curve graph (PWM against temperature, points 0 to 5, Apply to … button), the temperature and fan speed of the monitored fan, and CPU, System, PCH and VRM MOS temperatures._

| Setting                                      | Default                           | Used                              | Why | Comment                                                            |
| -------------------------------------------- | --------------------------------- | --------------------------------- | :-: | ------------------------------------------------------------------ |
| Monitor                                      | CPU                               | CPU                               |     | Picks the fan the page shows: CPU, System 1, System 2              |
| Temperature Warning Control                  | CPU Temperature Warning, Disabled | CPU Temperature Warning, Disabled |     | Source: CPU, System, PCH or VRM MOS. Limit: Disabled, 60°C to 90°C |
| CPU Fan Fail Warning                         | Disabled                          | Disabled                          |     |                                                                    |
| CPU Fan Speed Control                        | Normal                            | Normal                            |     | Options: Normal, Silent, Manual, Full Speed                        |
| Fan Control Use Temperature Input            | CPU                               | CPU                               |     |                                                                    |
| Temperature Interval                         | 1                                 | 1                                 |     | Options: 0 to 3                                                    |
| CPU Fan Control mode                         | Auto                              | Auto                              |     | Options: Auto, Voltage, PWM                                        |
| CPU FAN Stop                                 | Disabled                          | Disabled                          |     |                                                                    |
| System 1 Fan Fail Warning                    | Disabled                          | Disabled                          |     | Shown when Monitor is System 1                                     |
| System 1 Fan Speed Control                   | Normal                            | Normal                            |     | Shown when Monitor is System 1                                     |
| Fan Control Use Temperature Input (System 1) | System                            | System                            |     | Shown when Monitor is System 1                                     |
| Temperature Interval (System 1)              | 1                                 | 1                                 |     | Shown when Monitor is System 1                                     |
| System 1 Fan Control Mode                    | Auto                              | Auto                              |     | Shown when Monitor is System 1                                     |
| System FAN 1 Stop                            | Disabled                          | Disabled                          |     | Shown when Monitor is System 1                                     |
| System 2 Fan Fail Warning                    | Disabled                          | Disabled                          |     | Shown when Monitor is System 2                                     |
| System 2 Fan Speed Control                   | Normal                            | Normal                            |     | Shown when Monitor is System 2                                     |
| Fan Control Use Temperature Input (System 2) | System                            | System                            |     | Shown when Monitor is System 2                                     |
| Temperature Interval (System 2)              | 1                                 | 1                                 |     | Shown when Monitor is System 2                                     |
| System 2 Fan Control Mode                    | Auto                              | Auto                              |     | Shown when Monitor is System 2                                     |
| System FAN 2 Stop                            | Disabled                          | Disabled                          |     | Shown when Monitor is System 2                                     |

## System
_Info: Model Name Z370N WIFI, BIOS Version F14, BIOS Date 11/13/2021, BIOS ID 8A0DAG0E, Access Level Administrator._

| Setting         | Default        | Used           | Why | Comment |
| --------------- | -------------- | -------------- | :-: | ------- |
| System Language | English        | English        |     |         |
| System Date     | (current date) | (current date) |     |         |
| System Time     | (current time) | (current time) |     |         |

## BIOS

| Setting                     | Default                                              | Used                                                 | Why | Comment                                            |
| --------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | :-: | -------------------------------------------------- |
| **Boot Configuration**      |                                                      |                                                      |     |                                                    |
| Bootup NumLock State        | On                                                   | On                                                   |     |                                                    |
| Security Option             | System                                               | System                                               |     |                                                    |
| Full Screen LOGO Show       | Enabled                                              | Enabled                                              |     |                                                    |
| **Boot Option Priorities**  |                                                      |                                                      |     |                                                    |
| Boot Option #1              | OpenCore                                             | OpenCore                                             |     |                                                    |
| Boot Option #2              | Fedora (P2: Samsung SSD 840 EVO 250GB)               | Fedora (P2: Samsung SSD 840 EVO 250GB)               |     |                                                    |
| Boot Option #3              | Windows Boot Manager (P3: Samsung SSD 850 EVO 250GB) | Windows Boot Manager (P3: Samsung SSD 850 EVO 250GB) |     |                                                    |
| Boot Option #4              | UEFI OS (Samsung SSD 970 EVO 500GB)                  | UEFI OS (Samsung SSD 970 EVO 500GB)                  |     |                                                    |
| Boot Option #5              | UEFI: Samsung Flash Drive FIT 1100, Partition 1      | UEFI: Samsung Flash Drive FIT 1100, Partition 1      |     | USB stick, only while plugged in                   |
| Boot Option #6              | P2: Samsung SSD 840 EVO 250GB                        | (none)                                               |     | Legacy entries disappear with CSM Support Disabled |
| Boot Option #7              | P3: Samsung SSD 850 EVO 250GB                        | (none)                                               |     |                                                    |
| Boot Option #8              | P4: WDC WD20EARS-00MVWB0                             | (none)                                               |     |                                                    |
| Boot Option #9              | P5: WDC WD30EZRX-00MMMB0                             | (none)                                               |     |                                                    |
| Boot Option #10             | Samsung SSD 970 EVO 500GB                            | (none)                                               |     |                                                    |
| Boot Option #11             | Samsung SSD 970 EVO 500GB                            | (none)                                               |     |                                                    |
| Boot Option #12             | Samsung Flash Drive FIT 1100                         | (none)                                               |     |                                                    |
| Fast Boot                   | Disabled                                             | Disabled                                             | ✅  |                                                    |
| Mouse Speed                 | 1 X                                                  | 1 X                                                  |     |                                                    |
| Windows 8/10 Features       | Windows 8/10                                         | Windows 8/10                                         | ✅  |                                                    |
| CSM Support                 | Enabled                                              | **Disabled**                                         | ✅  |                                                    |
| LAN PXE Boot Option ROM     | Disabled                                             | (hidden)                                             |     | Hidden when CSM Support is Disabled                |
| Storage Boot Option Control | UEFI                                                 | (hidden)                                             |     | Hidden when CSM Support is Disabled                |
| Other PCI devices           | UEFI                                                 | (hidden)                                             |     | Hidden when CSM Support is Disabled                |

Administrator Password and User Password open password dialogs; they are actions, not settings (no password set). The Secure Boot submenu follows them, shown only when CSM Support is Disabled.

### Secure Boot
Shown only when CSM Support is Disabled. _Info: System Mode Setup, Vendor Keys Not Modified, Secure Boot Not Active._

| Setting                   | Default  | Used     | Why | Comment |
| ------------------------- | -------- | -------- | :-: | ------- |
| Secure Boot               | Disabled | Disabled | ✅  |         |
| Secure Boot Customization | Custom   | Custom   |     |         |

Restore Factory Keys, Reset To Setup Mode (greyed out) and Key Management are actions, not settings. Leave the keys as they are.

## Peripherals

| Setting                                         | Default             | Used         | Why | Comment                                                                                                                   |
| ----------------------------------------------- | ------------------- | ------------ | :-: | ------------------------------------------------------------------------------------------------------------------------- |
| PCIE Bifurcation Support                        | 1x16                | 1x16         |     |                                                                                                                           |
| Initial Display Output                          | PCIe 1 Slot         | PCIe 1 Slot  | ✅  | This build has a dGPU                                                                                                     |
| OnBoard LAN Controller                          | Enabled             | Enabled      |     | The I211 (top Ethernet port)                                                                                              |
| Above 4G Decoding                               | Disabled            | **Enabled**  | ✅  |                                                                                                                           |
| Re-Size BAR Support                             | Disabled            | Disabled     | 🟠  | No use in macOS; if Enabled, `ResizeAppleGpuBars` must be `0`. Shown only when Above 4G Decoding is Enabled               |
| RGB Fusion                                      | Static Mode (blue)  | **Off**      | 🟠  | Submenu: Off, Pulse Mode, Color Cycle, Static Mode, Flash Mode, Double Flash, plus a color picker (default R:0 G:0 B:255) |
| LEDs in Sleep, Hibernation, and Soft Off States | Off                 | Off          |     |                                                                                                                           |
| Intel Platform Trust Technology (PTT)           | Enabled             | **Disabled** | ✅  |                                                                                                                           |
| SW Guard Extensions (SGX)                       | Software Controlled | **Disabled** | ✅  |                                                                                                                           |

EZ RAID (between OnBoard LAN Controller and Above 4G Decoding) is an action: with SATA Mode Selection AHCI it only says "RAID must be enabled first". The submenus follow SW Guard Extensions (SGX), in this order: AMD Graphic Driver Health, the two network adapters, OffBoard SATA Controller Configuration, Trusted Computing, AMI Graphic Output Protocol Policy, USB Configuration, Network Stack Configuration, NVMe Configuration, SATA And RST Configuration.

### AMD Graphic Driver Health
Shown only when Above 4G Decoding is Enabled. It lists Driver Health Configuration Utility and has no settings.

### Intel(R) I211 Gigabit Network Connection
_Info: UEFI Driver Intel(R) PRO/1000 6.6.04 PCI-E, Chip Type Intel i211, PCI Device ID 1539, Link Status, MAC Address. The submenu name ends with the MAC address._

| Setting    | Default | Used | Why | Comment |
| ---------- | ------- | ---- | :-: | ------- |
| Blink LEDs | 0       | 0    |     |         |

#### NIC Configuration

| Setting     | Default         | Used            | Why | Comment |
| ----------- | --------------- | --------------- | :-: | ------- |
| Link Speed  | Auto Negotiated | Auto Negotiated |     |         |
| Wake On LAN | Enabled         | Enabled         |     |         |

### Intel(R) Ethernet Connection (2) I219-V
_Info: UEFI Driver Intel(R) Gigabit 0.0.18, Chip Type Intel PCH SPT, PCI Device ID 15B8, Link Status, MAC Address. The submenu name ends with the MAC address._

| Setting    | Default | Used | Why | Comment |
| ---------- | ------- | ---- | :-: | ------- |
| Blink LEDs | 0       | 0    |     |         |

#### NIC Configuration

| Setting     | Default         | Used            | Why | Comment |
| ----------- | --------------- | --------------- | :-: | ------- |
| Link Speed  | Auto Negotiated | Auto Negotiated |     |         |
| Wake On LAN | Enabled         | Enabled         |     |         |

### OffBoard SATA Controller Configuration
No settings: "No PCIe SATA Controllers / PCIe SSDs are Present".

### Trusted Computing
_Info: NO Security Device Found._

| Setting                 | Default | Used    | Why | Comment       |
| ----------------------- | ------- | ------- | :-: | ------------- |
| Security Device Support | Disable | Disable | ✅  | Keeps TPM off |

### AMI Graphic Output Protocol Policy
Shown only when Above 4G Decoding is Enabled. _Info: NAVI23, AMD GOP X64 Release Driver Rev.3.1.0._

| Setting       | Default | Used    | Why | Comment                            |
| ------------- | ------- | ------- | :-: | ---------------------------------- |
| Output Select | DFP1_DP | DFP1_DP |     | Options: DFP1_DP, DFP2_DP, DFP3_DP |

### USB Configuration

| Setting                         | Default  | Used        | Why | Comment                          |
| ------------------------------- | -------- | ----------- | :-: | -------------------------------- |
| Legacy USB Support              | Enabled  | Enabled     |     |                                  |
| XHCI Hand-off                   | Disabled | **Enabled** | ✅  |                                  |
| USB Mass Storage Driver Support | Enabled  | Enabled     |     |                                  |
| Port 60/64 Emulation            | Enabled  | Enabled     |     |                                  |
| **Mass Storage Devices:**       |          |             |     |                                  |
| Samsung Flash Drive FIT 1100    | Auto     | Auto        |     | One row per USB drive plugged in |

### Network Stack Configuration

| Setting       | Default  | Used     | Why | Comment |
| ------------- | -------- | -------- | :-: | ------- |
| Network Stack | Disabled | Disabled |     |         |

### NVMe Configuration
One submenu per NVMe drive (here two Samsung SSD 970 EVO 500GB), with drive information only: Seg:Bus:Dev:Func, Model Number, Total Size, Vendor ID, Device ID, Namespace. No settings.

### SATA And RST Configuration
_Info: the drive on each port, Software Preserve SUPPORTED, Configured as eSATA Hot Plug supported. Only ports with a drive are listed (here SATA2 to SATA5)._

| Setting                | Default  | Used     | Why | Comment                          |
| ---------------------- | -------- | -------- | :-: | -------------------------------- |
| SATA Controller(s)     | Enabled  | Enabled  |     |                                  |
| SATA Mode Selection    | AHCI     | AHCI     | ✅  |                                  |
| Aggressive LPM Support | Disabled | Disabled |     |                                  |
| Port 2                 | Enabled  | Enabled  |     | SATA2: Samsung SSD 840 EVO 250GB |
| Hot Plug               | Disabled | Disabled |     |                                  |
| Port 3                 | Enabled  | Enabled  |     | SATA3: Samsung SSD 850 EVO 250GB |
| Hot Plug               | Disabled | Disabled |     |                                  |
| Port 4                 | Enabled  | Enabled  |     | SATA4: WDC WD20EARS (2 TB)       |
| Hot Plug               | Disabled | Disabled |     |                                  |
| Port 5                 | Enabled  | Enabled  |     | SATA5: WDC WD30EZRX (3 TB)       |
| Hot Plug               | Disabled | Disabled |     |                                  |

## Chipset

| Setting               | Default | Used         | Why | Comment                                        |
| --------------------- | ------- | ------------ | :-: | ---------------------------------------------- |
| VT-d                  | Enabled | **Disabled** | ✅  |                                                |
| Internal Graphics     | Auto    | **Enabled**  | ✅  | Keeps the iGPU on, headless, for compute only  |
| DVMT Pre-Allocated    | 64M     | 64M          | ✅  | Shown after Internal Graphics Enabled is saved |
| DVMT Total Gfx Mem    | 256M    | 256M         |     | Shown after Internal Graphics Enabled is saved |
| Audio Controller      | Enabled | Enabled      |     |                                                |
| PCH LAN Controller    | Enabled | Enabled      |     | The I219-V (bottom Ethernet port)              |
| Wake on LAN Enable    | Enabled | Enabled      | 🟠  | Wake on LAN                                    |
| IOAPIC 24-119 Entries | Enabled | Enabled      |     |                                                |

## Power

| Setting                   | Default     | Used        | Why | Comment                                                  |
| ------------------------- | ----------- | ----------- | :-: | -------------------------------------------------------- |
| Platform Power Management | Disabled    | Disabled    |     |                                                          |
| AC BACK                   | Always Off  | Always Off  |     |                                                          |
| ErP                       | Disabled    | **Enabled** | 🟠  | Keeps USB devices dark when off; Wake on LAN still works |
| Soft-Off by PWR-BTTN      | Instant-Off | Instant-Off |     |                                                          |
| Resume by Alarm           | Disabled    | Disabled    |     |                                                          |
| Wake up day               | 0           | 0           |     | Greyed out while Resume by Alarm is Disabled             |
| Wake up hour              | 0           | 0           |     | Greyed out while Resume by Alarm is Disabled             |
| Wake up minute            | 0           | 0           |     | Greyed out while Resume by Alarm is Disabled             |
| Wake up second            | 0           | 0           |     | Greyed out while Resume by Alarm is Disabled             |
| Power Loading             | Auto        | Auto        |     |                                                          |
| CEC 2019 Ready            | Disabled    | Disabled    |     |                                                          |
| RC6(Render Standby)       | Enabled     | Enabled     |     |                                                          |

## Save & Exit

| Action                  | Used | Why | Comment                                 |
| ----------------------- | ---- | :-: | --------------------------------------- |
| Load Optimized Defaults | Yes  |     | First: begin with the default settings  |
| Save & Exit Setup       | Yes  |     | Last: save the settings above and reset |
| Exit Without Saving     |      |     |                                         |

Boot Override lists every boot entry for a one-time boot, and Save Profiles / Load Profiles store BIOS profiles; they are actions, not settings.

## Not in the menu

| Setting  | Default          | Used         | Why | Comment                                                                                             |
| -------- | ---------------- | ------------ | :-: | --------------------------------------------------------------------------------------------------- |
| CFG Lock | Enabled (locked) | **Disabled** | ✅  | Unlocked with setup_var, see [CFG Lock](README.md#cfg-lock). Locks again on Load Optimized Defaults |

## F14 quirks
- **No VT-x option.** Intel Virtualization Technology is not in any menu, but VMX is on anyway.
- **No CFG Lock option.** It's unlocked through a hidden BIOS variable instead, and Load Optimized Defaults or a CMOS clear locks it again. See [CFG Lock](README.md#cfg-lock).
- **No serial or parallel port options.**
- **Secure Boot** (the submenu) is only shown when CSM Support is Disabled. CSM Support Disabled also hides LAN PXE Boot Option ROM, Storage Boot Option Control and Other PCI devices, and removes the legacy boot entries.
- **Re-Size BAR Support**, AMD Graphic Driver Health and AMI Graphic Output Protocol Policy are only shown when Above 4G Decoding is Enabled.
- **DVMT Pre-Allocated** and DVMT Total Gfx Mem only appear after Internal Graphics is set to Enabled and saved; enter the BIOS again to see them. With Internal Graphics Enabled, the BIOS picture may move to the motherboard's display output.
- **The Save & reset popup** only asks "Save configuration and reset?"; it doesn't list the changed settings.
