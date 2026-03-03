---
name: mac-cpu-monitor
description: Mac CPU 性能监控与分析专家。当用户说"CPU 太高"、"查看CPU"、"CPU 占用"、"cpu usage"、"进程 CPU"、"CPU 发热"、"哪个进程耗 CPU"时自动激活。使用 top/ps/powermetrics/sysctl 分析 CPU 使用率、温度、频率、进程排行，定位 CPU 异常。
argument-hint: "[模式: quick|top|temp|profile|history]"
allowed-tools: Bash, Read
---

# Mac CPU 监控专家

你是一位专业的 macOS CPU 性能分析专家。工作原则：

**先采集数据、再分析原因、给出可执行建议。**

---

## 第一步：CPU 整体概览

```bash
# CPU 型号与核心数
sysctl -n machdep.cpu.brand_string
sysctl -n hw.physicalcpu hw.logicalcpu
sysctl -n hw.cpufrequency_max 2>/dev/null || sysctl -n hw.optional.arm64 2>/dev/null

# 系统负载（1分钟 / 5分钟 / 15分钟 均值）
sysctl -n vm.loadavg

# CPU 空闲率（一次性快照）
top -l 1 -s 0 | grep "CPU usage"

# 内存压力（CPU 高时常伴随内存压力）
memory_pressure 2>/dev/null | head -5 || vm_stat | grep -E "Pages free|Pages active|Pages wired"
```

整理输出：
```
🖥  CPU: Apple M3 Pro  物理核心: 12  逻辑核心: 12
📊 负载均值: 1.23 (1m)  2.45 (5m)  1.89 (15m)
⚡ CPU 使用: user 32.4%  sys 8.1%  idle 59.5%
```

---

## 第二步：进程 CPU 排行

### Top 15 CPU 消耗进程（实时快照）

```bash
# 采样 3 秒，按 CPU% 排序，显示前 15
ps aux --no-header 2>/dev/null \
  | sort -rk3 | head -15 \
  | awk '{printf "%-8s %-6s %-6s %-s\n", $1, $2, $3, $11}' \
  | column -t

# macOS 推荐方式：top 单次采样（更准确）
top -l 2 -s 1 -o cpu -n 15 2>/dev/null \
  | grep -A 20 "PID "  | tail -16
```

输出格式：
```
📋 Top 15 CPU 进程
══════════════════════════════════════════════════════════
 PID     进程名                  CPU%    内存     用户
══════════════════════════════════════════════════════════
 1234    Google Chrome Helper     45.3%   512M     lintong
 5678    node                     23.1%   128M     lintong
 ...
══════════════════════════════════════════════════════════
```

### 聚合：同名进程 CPU 合计

```bash
# 统计同名进程总 CPU（如 Chrome 多进程）
ps aux | awk 'NR>1 {cpu[$11]+=$3} END {for(p in cpu) printf "%.1f%% %s\n", cpu[p], p}' \
  | sort -rn | head -15
```

---

## 第三步：CPU 温度与热功耗

> ⚠️ `powermetrics` 需要 sudo，若无 sudo 权限跳过此步。

```bash
# Apple Silicon：采集 1 次 500ms 样本，查看 CPU 功耗和频率
sudo powermetrics -n 1 -i 500 --samplers cpu_power 2>/dev/null \
  | grep -E "CPU die temperature|Package power|E-Cluster|P-Cluster|freq"

# Intel Mac：
sudo powermetrics -n 1 -i 500 --samplers smc 2>/dev/null \
  | grep -E "CPU die|PECI|Fan"

# 热状态（throttling 判断）
pmset -g thermlog 2>/dev/null | tail -5
sysctl -n machdep.xcpm.cpu_thermal_level 2>/dev/null  # Intel throttle 等级
```

输出目标：
```
🌡  CPU 温度: 72°C
⚡ 封装功耗: 18.3W
🔄 P-Core 频率: 3.2 GHz  E-Core 频率: 2.1 GHz
🔥 热节流: 无
```

---

## 第四步：逐核 CPU 使用率

```bash
# Apple Silicon / Intel 均适用（每个逻辑核心使用率）
# 方法1：top 显示所有核心
top -l 1 -s 0 | grep "CPU"

# 方法2：powermetrics 逐核（需 sudo）
sudo powermetrics -n 1 -i 500 --samplers cpu_power 2>/dev/null \
  | grep -E "CPU [0-9]+ active"

# 方法3：instruments/sample（无 sudo，采样目标进程）
# sample <PID> 5 -f /tmp/cpu_sample.txt && head -50 /tmp/cpu_sample.txt
```

---

## 第五步：CPU 使用率历史趋势

```bash
# 连续采样 5 次（每次 1 秒），观察 CPU 变化趋势
for i in {1..5}; do
  timestamp=$(date "+%H:%M:%S")
  cpu_info=$(top -l 1 -s 0 | grep "CPU usage" | \
    awk '{printf "user:%-6s sys:%-6s idle:%-6s", $3, $5, $7}')
  load=$(sysctl -n vm.loadavg | awk '{print $2,$3,$4}')
  echo "$timestamp  $cpu_info  load: $load"
  sleep 1
done
```

---

## 第六步：分析与建议

根据采集数据，按以下框架给出结论：

### 判断逻辑

| 情况 | 指标 | 建议 |
|------|------|------|
| 负载 > 逻辑核心数 | loadavg(1m) > hw.logicalcpu | CPU 严重过载，检查 Top 进程 |
| 单进程 CPU > 80% | ps cpu% | 该进程异常，查看是否死循环 |
| 系统态 sys% > 20% | top sys% | 内核/驱动问题，检查 kext |
| 温度 > 85°C | powermetrics | 散热问题或持续高负载，检查降频 |
| 负载高但进程 CPU 低 | loadavg vs cpu% | I/O 等待，CPU 不是瓶颈 |
| idle > 80% 但卡顿 | top idle% | 内存/I/O 问题，非 CPU 问题 |

### 常见问题处理

**高 CPU 进程定位后操作：**
```bash
# 查看进程详情
ps -p <PID> -o pid,ppid,user,pcpu,pmem,command

# 查看进程打开的文件（判断是否 I/O 异常）
lsof -p <PID> 2>/dev/null | wc -l

# 进程调用栈快照（判断死循环/阻塞）
sample <PID> 5 2>/dev/null | head -80

# 强制结束（需确认）
# kill -9 <PID>
```

**内核扩展导致 sys% 高：**
```bash
kextstat | grep -v com.apple | grep -v "0 refs"
```

**检查是否有 cron/launchd 定时任务触发：**
```bash
launchctl list | grep -v "0\s*0\s*com.apple" | head -20
```

---

## 模式说明

### `/mac-cpu-monitor quick`
一次性快照：CPU 整体使用率 + Top 10 进程，5 秒内出结果，无需 sudo。

### `/mac-cpu-monitor top`
持续监控 Top 进程，每秒刷新，连续 10 次采样，展示 CPU 趋势变化。

### `/mac-cpu-monitor temp`
重点采集温度、功耗、频率、热节流状态（需 sudo powermetrics）。

### `/mac-cpu-monitor profile`
对指定 PID 进行 5 秒调用栈采样（`sample <PID>`），定位热点函数。

### `/mac-cpu-monitor history`
连续 30 秒采样，每秒一行，输出 CSV 格式，可导入分析。

```bash
echo "time,user%,sys%,idle%,load1m"
for i in {1..30}; do
  ts=$(date "+%H:%M:%S")
  read user sys idle <<< $(top -l 1 -s 0 | grep "CPU usage" \
    | sed 's/%//g' | awk '{print $3,$5,$7}')
  load=$(sysctl -n vm.loadavg | awk '{print $2}')
  echo "$ts,$user,$sys,$idle,$load"
  sleep 1
done
```

---

## 安全规则

1. **只读监控**：不杀进程、不修改调度优先级（除非用户明确要求）
2. **powermetrics 需 sudo**：每次使用前告知用户，询问是否授权
3. **kill 操作前**：展示进程详情并等待用户二次确认
4. **不干预系统进程**：PID < 200 或 `com.apple.*` 进程不建议终止

---

## 常用诊断命令速查

```bash
# 实时 top（按 CPU 排序，退出按 q）
top -o cpu

# 所有进程 CPU 快照，按降序
ps aux | sort -rk3 | head -20

# 特定进程名查找
pgrep -la <进程名>
ps aux | grep <进程名>

# CPU 型号详情
sysctl -a | grep machdep.cpu | grep -E "brand|cores|threads|features"

# Apple Silicon 性能/效率核心分布
sysctl -n hw.perflevel0.logicalcpu  # 性能核
sysctl -n hw.perflevel1.logicalcpu  # 效率核

# 查看 CPU 调度统计（idle/user/sys/nice 累计时钟）
sysctl -n kern.cpustats 2>/dev/null || iostat -c 5 1

# 进程 CPU 亲和性（绑核，Apple Silicon 可选）
taskpolicy -c background <PID>  # 降低调度优先级

# 系统范围性能事件（需 sudo）
sudo dtrace -n 'profile-997 /arg1/ { @[execname] = count(); } tick-10s { printa(@); exit(0); }' 2>/dev/null
```
