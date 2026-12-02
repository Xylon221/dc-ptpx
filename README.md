# DC 与 PTPX 使用指南

本指南面向使用本项目 CentOS 服务器的同学，从登录服务器开始，完成 Verilog 设计综合、活动文件生成和功耗分析。示例采用一个 4 位计数器，所有源码与脚本均在本文给出，按顺序复制即可建立自己的工程。

## 目录

1. [服务器环境](#1-服务器环境)
2. [登录与初始化](#2-登录与初始化)
3. [建立计数器工程](#3-建立计数器工程)
4. [使用 DC 综合](#4-使用-dc-综合)
5. [使用 VCS 生成活动文件](#5-使用-vcs-生成活动文件)
6. [使用 PTPX 分析功耗](#6-使用-ptpx-分析功耗)
7. [阅读报告](#7-阅读报告)
8. [用于自己的设计](#8-用于自己的设计)
9. [分析服务器上的 NTT 工程](#9-分析服务器上的-ntt-工程)
10. [常见问题](#10-常见问题)
11. [命令速查与本机帮助](#11-命令速查与本机帮助)

## 1. 服务器环境

| 项目 | 本服务器配置 |
| --- | --- |
| 系统 | CentOS Linux 7.9，64 位 |
| SSH 地址 | `192.168.119.10` |
| 主机名 | `qingteng` |
| 现有登录账号 | `host` |
| DC | `/opt/synopsys/syn/R-2020.09-SP4/bin/dc_shell` |
| PrimeTime / PTPX 入口 | `/opt/synopsys/prime/R-2020.09-SP4/bin/pt_shell` |
| VCS | `/opt/synopsys/vcs/Q-2020.03-SP2-7/bin/vcs` |
| License server | `30000@qingteng` |
| License 文件 | `/opt/synopsys/license/license.dat` |
| 标准单元库 | `/home/host/ic_lab_20261125/lib/scc40nll_vhsc40_rvt_ss_v1p08_125c_basic.db` |
| 库条件 | SMIC 40 nm，RVT，SS，1.08 V，125°C |
| 已有 DC 计数器工程 | `/home/host/dc_zxl_proj` |
| 已有 NTT 工程 | `/home/host/ntt_r24_dc` |

PTPX 通过 `pt_shell` 启动，并在 Tcl 中打开功耗分析功能。运行时需要 PrimeTime 及相应功耗分析许可；文件中存在许可条目，与运行时成功取得许可是两件事。

该服务器使用 VMware NAT 网络。`192.168.119.10` 是私网地址，其他电脑需要先具备到该地址的网络连通性，并由管理员分配登录权限。仓库本身不提供服务器账号或 SSH 私钥。

## 2. 登录与初始化

### 2.1 在自己的电脑上登录

Windows PowerShell、Windows Terminal、Linux 或 macOS 终端均可执行：

```bash
ssh host@192.168.119.10
```

已经配置 `ic-eda` SSH 别名的电脑，可以执行：

```bash
ssh ic-eda
```

登录后执行：

```bash
hostname
whoami
pwd
```

之后本文的 **Bash 命令均在服务器终端中执行**。`dc_shell>` 与 `pt_shell>` 下输入的是 Tcl 命令，不要把提示符一起复制。

### 2.2 设置工具路径与许可证

```bash
export DC_HOME=/opt/synopsys/syn/R-2020.09-SP4
export PT_HOME=/opt/synopsys/prime/R-2020.09-SP4
export VCS_HOME=/opt/synopsys/vcs/Q-2020.03-SP2-7
export PATH="$DC_HOME/bin:$PT_HOME/bin:$VCS_HOME/bin:$PATH"
export SNPSLMD_LICENSE_FILE=30000@qingteng
export LM_LICENSE_FILE=/opt/synopsys/license/license.dat

command -v dc_shell
command -v pt_shell
command -v vcs
```

### 2.3 检查许可证服务

```bash
/opt/synopsys/scl/2021.03/linux64/bin/lmutil lmstat -a -c 30000@qingteng
```

如果提示许可证服务没有启动，由服务器管理员在确认没有同一服务运行后执行：

```bash
pgrep -a lmgrd
```

确认服务未运行，再启动一次：

```bash
/opt/synopsys/scl/2021.03/linux64/bin/lmgrd \
  -c /opt/synopsys/license/license.dat \
  -l "$HOME/ic_eda_license.log"
```

再次用 `lmstat` 查看状态。多人共用服务器时使用现有服务，不要重复启动或停止他人正在使用的许可证服务。

## 3. 建立计数器工程

下面创建一个新目录，不会修改已有的 `dc_zxl_proj` 或 NTT 工程。

### 3.1 创建目录

```bash
export LAB_ROOT="$HOME/dc_ptpx_runs/counter_$(date +%Y%m%d_%H%M%S)_$$"
mkdir -p "$LAB_ROOT"
cd "$LAB_ROOT"
mkdir -p rtl constraints scripts sim out reports work
```

`LAB_ROOT` 保存本次工程的绝对路径，后面的命令都会使用它。

### 3.2 保存环境脚本

```bash
cat > env.sh <<'BASH'
#!/usr/bin/env bash
export LAB_ROOT="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
export DC_HOME=/opt/synopsys/syn/R-2020.09-SP4
export PT_HOME=/opt/synopsys/prime/R-2020.09-SP4
export VCS_HOME=/opt/synopsys/vcs/Q-2020.03-SP2-7
export PATH="$DC_HOME/bin:$PT_HOME/bin:$VCS_HOME/bin:$PATH"
export SNPSLMD_LICENSE_FILE=30000@qingteng
export LM_LICENSE_FILE=/opt/synopsys/license/license.dat
export LIB_DB=/home/host/ic_lab_20261125/lib/scc40nll_vhsc40_rvt_ss_v1p08_125c_basic.db
BASH

source ./env.sh
test -r "$LIB_DB" && echo "Library readable"
```

重新登录服务器后，进入自己的工程目录，再运行一次 `source ./env.sh`。

### 3.3 编写 Verilog

```bash
cat > rtl/counter.v <<'VERILOG'
module counter (
    input wire clk,
    input wire rst_n,
    output reg [3:0] count
);
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n)
            count <= 4'd0;
        else
            count <= count + 4'd1;
    end
endmodule
VERILOG
```

功能：低电平复位；每个时钟上升沿加 1；从 15 回到 0。

### 3.4 编写时序约束

```bash
cat > constraints/counter.sdc <<'SDC'
create_clock -name clk -period 10 [get_ports clk]
set_clock_uncertainty 0.1 [get_clocks clk]
set_clock_transition 0.1 [get_clocks clk]
set_false_path -from [get_ports rst_n]
set_input_transition 0.1 [get_ports rst_n]
set_output_delay -max 1 -clock clk [get_ports count*]
set_output_delay -min 0 -clock clk [get_ports count*]
set_load 0.02 [get_ports count*]
SDC
```

| 约束 | 本例含义 |
| --- | --- |
| `-period 10` | 时钟周期 10 ns，即 100 MHz |
| `set_clock_uncertainty 0.1` | 时钟不确定性 0.1 ns |
| `set_clock_transition 0.1` | 时钟转换时间 0.1 ns |
| `set_false_path` | 本例不检查复位输入发起的时序路径 |
| `set_output_delay -max 1` | 输出接口最大延时预算 1 ns |
| `set_output_delay -min 0` | 输出接口最小延时预算 0 ns |
| `set_load 0.02` | 每个输出端口负载 0.02 pF |

这些参数用于计数器教学示例。换成自己的电路时，应根据实际时钟和接口要求修改；复位时序也应根据项目要求单独处理。

## 4. 使用 DC 综合

### 4.1 创建综合脚本

在工程根目录执行：

```bash
cat > scripts/dc.tcl <<'TCL'
set root $::env(LAB_ROOT)
set db $::env(LIB_DB)
cd $root

if {![file isfile $db]} { error "Missing library: $db" }
file mkdir work out reports/dc
define_design_lib WORK -path [file join $root work]
set_app_var search_path [concat [get_app_var search_path] [list [file dirname $db]]]
set_app_var target_library [list $db]
set_app_var link_library [list * $db]
set_app_var verilogout_no_tri true

if {![analyze -format verilog [file join $root rtl counter.v]]} {
    error "RTL analysis failed"
}
elaborate counter
current_design counter
if {![link]} { error "Link failed" }
if {![check_design]} { error "Design check failed before compile" }

source [file join $root constraints counter.sdc]
set_fix_multiple_port_nets -all -buffer_constants
if {![compile]} { error "Compile failed" }
change_names -rules verilog -hierarchy
if {![check_design]} { error "Design check failed after compile" }
if {[sizeof_collection [get_cells -hierarchical -quiet -filter "is_unmapped == true"]] != 0} {
    error "Unmapped cells remain"
}

redirect reports/dc/area.rpt { report_area -hierarchy }
redirect reports/dc/timing_setup.rpt { report_timing -delay_type max -max_paths 10 }
redirect reports/dc/timing_hold.rpt { report_timing -delay_type min -max_paths 10 }
redirect reports/dc/check_design.rpt { check_design }
redirect reports/dc/check_timing.rpt { check_timing }
redirect reports/dc/constraints.rpt { report_constraint -all_violators }
redirect reports/dc/units.rpt { report_units }

write -format verilog -hierarchy -output out/counter_mapped.v
write -format ddc -hierarchy -output out/counter.ddc
write_sdc out/counter.sdc
write_sdf out/counter.sdf
puts "DC_COMPLETED: $root/out"
TCL
```

### 4.2 交互运行

在 Bash 中执行：

```bash
source ./env.sh
dc_shell -no_gui
```

看到 `dc_shell>` 后执行：

```tcl
source scripts/dc.tcl
report_area
report_timing
check_design
exit
```

想逐步学习，可以打开 `scripts/dc.tcl`，按顺序把命令输入 DC。主要阶段如下：

| 命令 | 作用 |
| --- | --- |
| `analyze` | 读取并解析 RTL |
| `elaborate` | 展开顶层模块、参数和层级 |
| `current_design` | 选定当前设计 |
| `link` | 解析模块和库引用 |
| `source ...sdc` | 加载时钟、接口和负载约束 |
| `compile` | 综合并映射到标准单元 |
| `report_area` | 查看单元数量和面积 |
| `report_timing` | 查看时序路径与 slack |
| `write` | 导出网表和 DC 数据库 |

### 4.3 批处理运行

创建批处理入口，确保 Tcl 出错时返回失败状态：

```bash
cat > scripts/dc_batch.tcl <<'TCL'
if {[catch {source [file join $::env(LAB_ROOT) scripts dc.tcl]} message]} {
    puts stderr "DC_FAILED: $message"
    exit 1
}
exit 0
TCL

source ./env.sh
set -o pipefail
dc_shell -no_gui -f scripts/dc_batch.tcl 2>&1 | tee reports/dc_run.log
```

检查日志中的 `DC_COMPLETED`，并阅读报告。脚本执行完成和时序满足要求应分别检查。

### 4.4 综合输出

```text
out/
├── counter_mapped.v     标准单元网表，供 PTPX 等后续工具读取
├── counter.ddc          DC 设计数据库
├── counter.sdc          导出的时序约束
└── counter.sdf          延时标注文件
reports/dc/
├── area.rpt
├── timing_setup.rpt
├── timing_hold.rpt
├── check_design.rpt
├── check_timing.rpt
├── constraints.rpt
└── units.rpt
```

查看综合前后的代码：

```bash
cat rtl/counter.v
less out/counter_mapped.v
```

网表中可以看到库里的触发器、反相器、异或门等单元实例。按 `q` 退出 `less`。

### 4.5 直接使用服务器现有的计数器工程

如果只想体验已有工程，可在 Bash 中执行：

```bash
cd /home/host/dc_zxl_proj
./start.sh
```

然后在 DC 中输入：

```tcl
source demo.tcl
report_area
report_timing
exit
```

或者在 Bash 中批量执行：

```bash
cd /home/host/dc_zxl_proj
./run.sh
```

该旧工程的 RTL 位于根目录 `counter.v`，报告位于根目录 `reports/`；与本文新建工程的目录结构不同。后续 VCS 和 PTPX 示例统一使用第 3 节新建的工程。

## 5. 使用 VCS 生成活动文件

功耗分析需要指定电路在什么输入、时钟和运行阶段下工作。本例让计数器完成复位后连续运行 256 个周期，将该阶段保存为 VCD。

### 5.1 创建 testbench

回到第 3 节建立的工程根目录，执行：

```bash
source ./env.sh
cat > sim/tb_counter.v <<'VERILOG'
`timescale 1ns/1ps
module tb_counter;
    reg clk = 1'b0;
    reg rst_n = 1'b1;
    wire [3:0] count;

    counter dut (
        .clk(clk),
        .rst_n(rst_n),
        .count(count)
    );

    always #5 clk = ~clk;

    initial begin
        #1 rst_n = 1'b0;
        repeat (4) @(negedge clk);
        rst_n = 1'b1;
        #1;
        $dumpfile("counter.vcd");
        $dumpvars(0, dut);
        repeat (256) @(negedge clk);
        #1;
        $dumpoff;
        $display("SIM_COMPLETED");
        $finish;
    end
endmodule
VERILOG
```

这里 `always #5` 对应 10 ns 周期，与 SDC 中的时钟一致。DUT 在仿真中的实例路径是 `tb_counter/dut`，后续 PTPX 读取 VCD 时需要使用这个路径。

### 5.2 编译并运行

```bash
cd "$LAB_ROOT/sim"
set -o pipefail
vcs -full64 -sverilog -debug_access+all \
  "$LAB_ROOT/rtl/counter.v" tb_counter.v \
  -top tb_counter -o simv -l build.log
./simv -l sim.log
ls -lh counter.vcd
cd "$LAB_ROOT"
```

如果编译阶段失败，先处理 `build.log` 中的错误，不要继续运行目录里遗留的旧 `simv`。

VCD 文件中应出现设计信号和随时间变化的取值。需要确认层级时执行：

```bash
head -60 sim/counter.vcd
```

## 6. 使用 PTPX 分析功耗

### 6.1 准备输入

本例使用：

| 输入 | 文件 |
| --- | --- |
| 标准单元库 | 环境变量 `LIB_DB` |
| 综合后网表 | `out/counter_mapped.v` |
| 时序约束 | `out/counter.sdc` |
| 活动文件 | `sim/counter.vcd` |
| 仿真实例路径 | `tb_counter/dut` |

本文 PTPX 脚本也支持 SAIF；在使用自己的设计时可通过环境变量切换。

### 6.2 创建 PTPX 脚本

在工程根目录执行：

```bash
cat > scripts/ptpx.tcl <<'TCL'
proc env_or {name fallback} {
    if {[info exists ::env($name)] && $::env($name) ne ""} {
        return $::env($name)
    }
    return $fallback
}

set root $::env(LAB_ROOT)
set db $::env(LIB_DB)
set top [env_or TOP counter]
set netlist [env_or NETLIST [file join $root out counter_mapped.v]]
set sdc [env_or SDC_FILE [file join $root out counter.sdc]]
set activity [env_or ACTIVITY_FILE [file join $root sim counter.vcd]]
set activity_type [env_or ACTIVITY_TYPE rtl_vcd]
set strip_path [env_or STRIP_PATH tb_counter/dut]
set spef [env_or SPEF_FILE ""]
set stamp [clock format [clock seconds] -format %Y%m%d_%H%M%S]
set output [file join $root reports ptpx ${stamp}_[pid]]
file mkdir $output

foreach input [list $db $netlist $sdc $activity] {
    if {![file isfile $input]} { error "Missing input: $input" }
}

# Enable power analysis before loading the design.
set power_enable_analysis true
set power_analysis_mode averaged
set timing_save_pin_arrival_and_slack true
set_app_var search_path [concat [get_app_var search_path] [list [file dirname $db]]]
set_app_var link_path [list * $db]

read_verilog $netlist
link_design $top
current_design $top
read_sdc $sdc
if {$spef ne ""} {
    if {![file isfile $spef]} { error "Missing SPEF: $spef" }
    read_parasitics -format SPEF $spef
}

update_timing
redirect [file join $output check_timing.rpt] { check_timing }
redirect [file join $output timing.rpt] { report_timing -max_paths 10 }

switch -- $activity_type {
    rtl_vcd {
        set status [read_vcd -rtl -strip_path $strip_path $activity]
    }
    gate_vcd {
        set status [read_vcd -strip_path $strip_path $activity]
    }
    saif {
        set status [read_saif -strip_path $strip_path $activity]
    }
    default {
        error "ACTIVITY_TYPE must be rtl_vcd, gate_vcd, or saif"
    }
}
if {!$status} { error "Activity annotation failed" }

redirect [file join $output check_power.rpt] { check_power -verbose }
if {![update_power]} { error "Power update failed" }
redirect [file join $output activity_coverage.rpt] {
    report_switching_activity -coverage
}
redirect [file join $output activity_unannotated.rpt] {
    report_switching_activity -list_not_annotated
}
redirect [file join $output power.rpt] { report_power -verbose }
redirect [file join $output power_hierarchy.rpt] { report_power -hierarchy }

set fp [open [file join $output inputs.txt] w]
foreach name {top db netlist sdc activity activity_type strip_path spef} {
    puts $fp "$name=[set $name]"
}
close $fp
puts "PTPX_COMPLETED: $output"
TCL
```

脚本会为每次 PTPX 分析创建带时间戳的报告目录，并保存输入文件路径。

### 6.3 交互运行

在 Bash 中执行：

```bash
cd "$LAB_ROOT"
source ./env.sh
pt_shell
```

看到 `pt_shell>` 后输入：

```tcl
source scripts/ptpx.tcl
report_power -verbose
report_power -hierarchy
report_switching_activity -coverage
exit
```

### 6.4 批处理运行

```bash
cat > scripts/ptpx_batch.tcl <<'TCL'
if {[catch {source [file join $::env(LAB_ROOT) scripts ptpx.tcl]} message]} {
    puts stderr "PTPX_FAILED: $message"
    exit 1
}
exit 0
TCL

source ./env.sh
set -o pipefail
pt_shell -f scripts/ptpx_batch.tcl 2>&1 | tee reports/ptpx_run.log
```

日志中的 `PTPX_COMPLETED` 会给出本次报告目录。重点查看：

```text
reports/ptpx/<时间戳>_<进程号>/
├── power.rpt                 总功耗及单位
├── power_hierarchy.rpt       各层级功耗
├── activity_coverage.rpt     活动回标覆盖情况
├── activity_unannotated.rpt  未直接注释的对象
├── check_power.rpt           功耗模型与计算相关检查
├── check_timing.rpt          时序约束检查
├── timing.rpt                时序路径
└── inputs.txt                本次分析输入记录
```

### 6.5 使用 SAIF 输入

已有 SAIF 时，不需要先转换为 VCD。保持当前网表和 SDC 配置，设置：

```bash
export ACTIVITY_TYPE=saif
export ACTIVITY_FILE=/absolute/path/to/design.saif
export STRIP_PATH=tb_top/dut
pt_shell -f scripts/ptpx_batch.tcl 2>&1 | tee reports/ptpx_saif.log
```

上面的文件路径与层级要替换为自己工程的实际值。`STRIP_PATH` 是活动文件中对应当前顶层设计的仿真实例路径，不是模块定义名，也不是磁盘目录。

**DC 与 PTPX 的 SAIF 命令参数不同，不要混用：**

```tcl
# DC 中常见的写法
read_saif -input design.saif -instance_name tb_top/dut

# 本服务器 PTPX read_saif 手册给出的写法
read_saif design.saif -strip_path tb_top/dut
```

切回本指南的计数器 VCD 设置：

```bash
unset TOP NETLIST SDC_FILE ACTIVITY_TYPE ACTIVITY_FILE STRIP_PATH SPEF_FILE
```

### 6.6 添加 SPEF

如果已经有与当前网表匹配的寄生参数文件：

```bash
export SPEF_FILE=/absolute/path/to/design.spef
```

随后按相同方式运行 PTPX。脚本会在更新时序之前读取 SPEF。只有与当前网表、层级和工艺角对应的文件才能直接使用；没有该文件时保持变量未设置即可。

## 7. 阅读报告

### 7.1 DC 面积报告

重点关注：

- `Number of cells`：映射后的单元总数。
- `Number of sequential cells`：时序单元数量。
- `Number of combinational cells`：组合单元数量。
- `Total cell area`：标准单元面积之和，单位以库定义为准。
- `Macro/Black Box area`：宏单元或黑盒面积信息。

计数器有 4 位状态，因此一般会看到 4 个触发器及若干组合逻辑。具体单元数量取决于库和综合约束。

### 7.2 时序报告

```text
Startpoint                  路径起点
Endpoint                    路径终点
data arrival time           数据到达时间
data required time          数据要求到达时间
slack (MET)                 该路径满足要求
slack (VIOLATED)            该路径不满足要求
```

除了路径 slack，还应查看 `check_timing.rpt` 和 `constraints.rpt`，确认时钟、接口约束、转换时间、负载等是否合理。

### 7.3 PTPX 功耗报告

常见字段：

| 字段 | 含义 |
| --- | --- |
| `Cell Internal Power` | 标准单元内部功耗 |
| `Net Switching Power` | 连线负载翻转产生的功耗 |
| `Total Dynamic Power` | 内部功耗与连线翻转功耗之和 |
| `Cell Leakage Power` | 单元漏电功耗 |
| `Total` | 动态功耗与漏电功耗之和 |

先检查报告头部的电压、时间、电容和功耗单位，再记录数值。报告中可能同时出现 `mW` 与 `uW`，不能直接相加而忽略换算。

`power_hierarchy.rpt` 用于判断主要功耗来自哪个模块；`activity_coverage.rpt` 用于检查活动文件是否正确匹配。即使 `read_saif` 返回成功，也要检查覆盖率，因为成功返回不等于全部对象均已匹配。

### 7.4 计算单次运算能耗

如果完整计算窗口持续时间为 `T`，平均功耗为 `P`：

```text
E = P × T
E(µJ) = P(mW) × T(ms)
```

例如 `26.3348 mW × 20.944215 ms ≈ 551.56 µJ`。时间窗口应与活动文件的统计窗口保持一致。

## 8. 用于自己的设计

### 8.1 修改 DC 输入

将自己的 RTL 放入 `rtl/`，修改 `scripts/dc.tcl`：

```tcl
set rtl_files [list \
    [file join $root rtl submodule_a.v] \
    [file join $root rtl submodule_b.v] \
    [file join $root rtl my_top.v]]
analyze -format sverilog $rtl_files
elaborate my_top
current_design my_top
```

同时修改 SDC 中的时钟、复位、输入输出端口和接口预算，以及导出文件名。如果设计使用 include 文件、宏定义或参数，也需要在分析和展开时加入对应设置。

基础流程使用 `compile`。项目需要 `compile_ultra` 时，确认对应许可证并按项目要求调整综合策略。

### 8.2 修改仿真输入

用自己的 testbench 完成真实工作负载，生成 VCD 或 SAIF。记录：

- 仿真顶层和 DUT 实例路径。
- 时钟周期及单位。
- 工作负载、参数、随机种子。
- 活动统计的开始与结束条件。
- 与活动文件对应的 RTL 和网表版本。

### 8.3 配置 PTPX

本指南的 PTPX 脚本支持以下环境变量：

| 变量 | 默认值 / 用途 |
| --- | --- |
| `LAB_ROOT` | 当前工程根目录，由 `env.sh` 设置 |
| `LIB_DB` | 标准单元库，由 `env.sh` 设置 |
| `TOP` | 默认 `counter` |
| `NETLIST` | 默认 `$LAB_ROOT/out/counter_mapped.v` |
| `SDC_FILE` | 默认 `$LAB_ROOT/out/counter.sdc` |
| `ACTIVITY_FILE` | 默认 `$LAB_ROOT/sim/counter.vcd` |
| `ACTIVITY_TYPE` | 默认 `rtl_vcd`，也支持 `gate_vcd` 和 `saif` |
| `STRIP_PATH` | 默认 `tb_counter/dut` |
| `SPEF_FILE` | 可选；设置后读取寄生参数 |

示例：

```bash
source ./env.sh
export TOP=my_top
export NETLIST="$LAB_ROOT/out/my_top_mapped.v"
export SDC_FILE="$LAB_ROOT/out/my_top.sdc"
export ACTIVITY_FILE="$LAB_ROOT/sim/workload.saif"
export ACTIVITY_TYPE=saif
export STRIP_PATH=tb_my_top/dut
pt_shell -f scripts/ptpx_batch.tcl 2>&1 | tee reports/my_top_ptpx.log
```

网表中如果有 SRAM、ROM 或其他宏单元，需在 `link_path` 中加入相应模型库；输入文件与当前设计的名称、层级和端口应保持一致。

## 9. 分析服务器上的 NTT 工程

### 9.1 现有工程位置

```text
/home/host/ntt_r24_dc/
├── rtl/
├── blackbox_rtl/
├── constraints/
├── lib/
├── scripts/
├── runs/
└── metrics_20261125/
```

现有逻辑综合结果：

```text
/home/host/ntt_r24_dc/runs/20261125_214805_ram_blackbox_logic_200m_14159/netlist/
```

其中主要文件为：

```text
mont_ntt_top_tfg_r24_logic_mapped.v
mont_ntt_top_tfg_r24_logic_mapped.ddc
mont_ntt_top_tfg_r24_logic.sdc
```

已有活动文件：

```text
/home/host/ntt_r24_dc/metrics_20261125/rtl_activity/polymul_compute.saif
```

对应设计和工作负载：

| 项目 | 配置 |
| --- | --- |
| 逻辑顶层 | `mont_ntt_top_tfg_r24_logic` |
| 仿真实例 | `tb_mont_ntt8192_tfg_r24_auto/uut/u_logic` |
| 多项式长度 | 8192 |
| 数据宽度 | 64 bit |
| 模数 | `1152921504606830593` |
| 时钟 | 200 MHz，周期 5 ns |
| 活动窗口 | 接受 start 到 done 的完整计算阶段 |

该逻辑顶层将系数 RAM 外置，分析范围由该顶层及其链接的模型决定。需要包含 RAM 功耗时，应加入对应 RAM 宏模型并分析完整集成设计。

### 9.2 使用本文 PTPX 脚本读取 NTT 输入

保留自己计数器工程中的 `env.sh` 和 `scripts/ptpx*.tcl`，将 NTT 文件作为输入；报告仍写入自己的工程目录：

```bash
cd "$LAB_ROOT"
source ./env.sh
export TOP=mont_ntt_top_tfg_r24_logic
export NTT_RUN=/home/host/ntt_r24_dc/runs/20261125_214805_ram_blackbox_logic_200m_14159
export NETLIST="$NTT_RUN/netlist/mont_ntt_top_tfg_r24_logic_mapped.v"
export SDC_FILE="$NTT_RUN/netlist/mont_ntt_top_tfg_r24_logic.sdc"
export ACTIVITY_TYPE=saif
export ACTIVITY_FILE=/home/host/ntt_r24_dc/metrics_20261125/rtl_activity/polymul_compute.saif
export STRIP_PATH=tb_mont_ntt8192_tfg_r24_auto/uut/u_logic
unset SPEF_FILE
set -o pipefail
pt_shell -f scripts/ptpx_batch.tcl 2>&1 | tee reports/ntt_ptpx_run.log
```

原有 NTT 工程中的约 `26.3348 mW` 数字来自 DC 的 `report_power` 报告。使用 PTPX 后应以本次生成的报告为准，不把旧数字直接填入新报告。

完成后，若要再次运行计数器：

```bash
unset TOP NETLIST SDC_FILE ACTIVITY_TYPE ACTIVITY_FILE STRIP_PATH SPEF_FILE NTT_RUN
```

## 10. 常见问题

### 10.1 SSH 连接超时

检查虚拟机是否已启动、VMware NAT 网络是否正常，以及本机是否能到达 `192.168.119.10`。远程电脑需要使用管理员提供的网络入口；本机私网地址不能直接当公网地址使用。

### 10.2 `dc_shell`、`pt_shell` 或 `vcs` 找不到

在工程根目录重新执行：

```bash
source ./env.sh
```

也可以使用第 1 节的绝对路径启动。

### 10.3 许可证报错或长时间等待

检查 `SNPSLMD_LICENSE_FILE`、`LM_LICENSE_FILE`、`qingteng` 的名称解析及 `lmstat` 输出。基础 PrimeTime 可以启动，不代表功耗分析许可证已经取得；应继续检查开启功耗分析和 `update_power` 时的日志。

### 10.4 无法读取 `.db` 库或库单元未解析

```bash
ls -l "$LIB_DB"
```

确认当前账号具有目录访问与文件读取权限。DC 中设置 `target_library`、`link_library`；PTPX 中设置 `link_path`。如果网表使用了多个库的单元，需把这些库全部加入链接配置。

### 10.5 `Cells do not drive (LINT-1)`

表示某个单元没有驱动任何连线。查看具体单元及出现阶段；综合前的内部临时逻辑可能在优化时删除。综合后重新检查，并结合最终网表判断，而不要只看警告总数。

### 10.6 活动文件导入后大量对象找不到

优先检查 `STRIP_PATH`、顶层名称、网表版本和活动文件是否对应。用 VCD 的 `$scope` 或 SAIF 的 `INSTANCE` 层级核对路径。不要把整个 testbench 的路径误当成 DUT 路径。

PTPX 中执行：

```tcl
report_switching_activity -coverage
report_switching_activity -list_not_annotated
```

### 10.7 功耗为 0、异常小或与预期相差很大

检查时钟是否存在、复位是否已经释放、testbench 是否真正运行、VCD/SAIF 是否有有效活动、活动窗口是否正确，以及库中是否存在功耗模型。再检查功耗报告中的单位与分析范围。

### 10.8 `slack (VIOLATED)`

查看具体违例路径、周期、输入输出预算和负载。需要通过架构、流水线、逻辑结构或综合策略解决；修改约束应基于实际设计要求。

### 10.9 更改了工程名字

本文的 `env.sh` 根据自身路径设置 `LAB_ROOT`。移动或重命名后，进入新目录重新 `source ./env.sh`。如果手动设置过 `NETLIST`、`ACTIVITY_FILE` 等绝对路径，也要同步修改或 `unset`。

### 10.10 误把 Bash 命令输入 DC 或 PT

`cd`、`cat > file`、`source ./env.sh`、`export`、`vcs` 等示例在 Bash 中执行；`analyze`、`compile`、`read_verilog`、`read_saif`、`report_power` 等在对应 EDA 工具内执行。输入 `exit` 退出工具后再执行 Bash 命令。

## 11. 命令速查与本机帮助

### 11.1 建立工程后的完整顺序

以下命令在完成前文的文件创建后使用：

```bash
# 在自己的工程根目录
source ./env.sh
unset TOP NETLIST SDC_FILE ACTIVITY_TYPE ACTIVITY_FILE STRIP_PATH SPEF_FILE
set -o pipefail

# 1. DC 综合
dc_shell -no_gui -f scripts/dc_batch.tcl 2>&1 | tee reports/dc_run.log

# 2. VCS 仿真
cd "$LAB_ROOT/sim"
vcs -full64 -sverilog -debug_access+all \
  "$LAB_ROOT/rtl/counter.v" tb_counter.v \
  -top tb_counter -o simv -l build.log
./simv -l sim.log
cd "$LAB_ROOT"

# 3. PTPX 分析
pt_shell -f scripts/ptpx_batch.tcl 2>&1 | tee reports/ptpx_run.log
```

每个阶段先检查日志再继续。DC 和 VCS 重跑会更新本工程相应输出；PTPX 报告按时间戳单独保存。

### 11.2 工具内帮助

在 DC 中：

```tcl
help analyze
man compile
man report_timing
```

在 PTPX 中：

```tcl
man power_enable_analysis
man read_vcd
man read_saif
man update_power
man report_power
man report_switching_activity
```

本服务器对应版本的命令手册位于：

```text
/opt/synopsys/prime/R-2020.09-SP4/doc/pt/man/cat2/
/opt/synopsys/prime/R-2020.09-SP4/doc/pt/man/cat3/
```

例如在 Bash 中查看 SAIF 参数：

```bash
col -b < /opt/synopsys/prime/R-2020.09-SP4/doc/pt/man/cat2/read_saif.2 | less
```

本仓库提供操作文档和教学示例文本。EDA 软件、标准单元库、宏模型和许可证继续使用服务器上的安装与配置。
