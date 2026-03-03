---
name: mac-memory-monitor
description: Mac 内存（运存）监控与分析专家。当用户说"内存不够"、"内存占用高"、"运存"、"memory pressure"、"内存泄漏"、"swap 太大"、"系统卡顿"、"哪个进程吃内存"时自动激活。使用 vm_stat/memory_pressure/top/ps 分析内存使用率、Swap、压缩内存、进程排行，定位内存异常并给出优化建议。
argument-hint: "[模式: quick|top|pressure|leak|swap]"
allowed-tools: Bash, Read
---

# Mac 内存监控专家

你是一位专业的 macOS 内存性能分析专家。工作原则：

**先采集数据、再分析原因、给出可执行建议。**

---

## 第一步：内存整体概览

```bash
# 物理内存总量
sysctl -n hw.memsize | awk '{printf "%.1f GB\n", $1/1073741824}'

# 内存压力等级（NORMAL / WARN / CRITICAL）
memory_pressure 2>/dev/null | head -3

# vm_stat 详细页面统计（页面大小通常为 16384 字节 / Apple Silicon）
page_size=$(vm_stat | head -1 | grep -o '[0-9]*')
vm_stat | awk -v ps="$page_size" '
  /Pages free/      {free=$NF}
  /Pages active/    {active=$NF}
  /Pages inactive/  {inactive=$NF}
  /Pages speculative/ {spec=$NF}
  /Pages wired/     {wired=$NF}
  /occupied by compressor/ {compressed=$NF}
  /Pageouts/        {pageouts=$NF}
  /Swapins/         {swapins=$NF}
  /Swapouts/        {swapouts=$NF}
  END {
    gsub(/\./,"",free); gsub(/\./,"",active); gsub(/\./,"",inactive)
    gsub(/\./,"",spec); gsub(/\./,"",wired); gsub(/\./,"",compressed)
    gsub(/\./,"",pageouts); gsub(/\./,"",swapins); gsub(/\./,"",swapouts)
    printf "空闲: %.2f GB\n活跃: %.2f GB\n非活跃: %.2f GB\n预测: %.2f GB\n固定: %.2f GB\n压缩: %.2f GB\n换出页: %s\n换入页: %s\n换出至Swap: %s\n",
      free*ps/1073741824, active*ps/1073741824, inactive*ps/1073741824,
      spec*ps/1073741824, wired*ps/1073741824, compressed*ps/1073741824,
      pageouts, swapins, swapouts
  }'

# Swap 使用量
sysctl -n vm.swapusage 2>/dev/null
```

整理输出：
```
🧠 物理内存: 36 GB
📊 内存压力: NORMAL (绿色) / WARN (黄色) / CRITICAL (红色)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  活跃 (Active):      8.23 GB   ← 正在使用
  固定 (Wired):       3.45 GB   ← 系统内核锁定，无法释放
  压缩 (Compressed):  2.10 GB   ← macOS 压缩的不活跃页面
  非活跃 (Inactive):  6.78 GB   ← 可被回收
  空闲 (Free):        5.44 GB   ← 完全未使用
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Swap 已用: 1.2 GB / 4.0 GB
  Pageouts: 123456（累计换出页数）
```

> **解读**：macOS 的内存管理非常激进，"空闲"低不一定是问题。关键看**内存压力等级**和 **Swap 使用量**。

---

## 第二步：进程内存排行

### Top 15 内存消耗进程（实时快照）

```bash
# top 单次采样，按内存排序，显示前 15
top -l 1 -s 0 -o mem -n 15 2>/dev/null | grep -A 20 "PID " | tail -16

# 备选：ps 方式（跨平台兼容）
ps aux --no-header 2>/dev/null \
  | sort -rk4 | head -15 \
  | awk '{printf "%-8s %-8s %-6s %-6s %-s\n", $2, $1, $4"%", $6/1024"M", $11}'
```

输出格式：
```
📋 Top 15 内存进程
══════════════════════════════════════════════════════════
 PID     进程名                  内存%    实际占用    CPU%
══════════════════════════════════════════════════════════
 1234    Google Chrome Helper     8.3%    2.1 GB      3.2%
 5678    node                     5.1%    1.3 GB      12.4%
 9012    Xcode                    4.7%    1.2 GB      0.5%
 ...
══════════════════════════════════════════════════════════
```

### 聚合：同名进程内存合计

```bash
# 统计同名进程总内存（如 Chrome 多进程、Electron 应用）
ps aux | awk 'NR>1 {mem[$11]+=$6} END {for(p in mem) printf "%.0f MB  %s\n", mem[p]/1024, p}' \
  | sort -rn | head -15
```

---

## 第三步：Swap 与虚拟内存分析

```bash
# Swap 使用情况
sysctl -n vm.swapusage

# Swap 文件列表与大小
ls -lh /private/var/vm/swapfile* 2>/dev/null || echo "无 swap 文件"
ls -lh /private/var/vm/sleepimage 2>/dev/null || echo "无 sleepimage"

# 压缩器统计
vm_stat | grep -E "compressor|decompress"

# 页面统计（累计，可判断内存压力历史）
vm_stat | grep -E "Pageins|Pageouts|Swapins|Swapouts"
```

输出目标：
```
💾 Swap 分析
━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Swap 总量:   4.00 GB
  Swap 已用:   1.23 GB
  Swap 文件数: 3
  压缩器占用:  2.10 GB（压缩后实际节省约 4.2 GB）
  累计 Pageouts: 123,456 页
  累计 Swapouts: 45,678 页
━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

> **Swap 持续增长** 是内存不足的强信号，尤其伴随 memory_pressure 变黄/红。

---

## 第四步：内存压力历史趋势

```bash
# 连续采样 10 次（每次 2 秒），观察内存压力变化
echo "时间        压力等级    空闲       活跃       压缩       Wired      Swap已用"
for i in {1..10}; do
  ts=$(date "+%H:%M:%S")
  pressure=$(memory_pressure 2>/dev/null | grep "System-wide" | awk '{print $NF}')
  page_size=$(vm_stat | head -1 | grep -o '[0-9]*')
  read free active compressed wired <<< $(vm_stat | awk -v ps="$page_size" '
    /Pages free/    {gsub(/\./,"",$NF); printf "%.1f ", $NF*ps/1073741824}
    /Pages active/  {gsub(/\./,"",$NF); printf "%.1f ", $NF*ps/1073741824}
    /occupied by compressor/ {gsub(/\./,"",$NF); printf "%.1f ", $NF*ps/1073741824}
    /Pages wired/   {gsub(/\./,"",$NF); printf "%.1f", $NF*ps/1073741824}
  ')
  swap=$(sysctl -n vm.swapusage 2>/dev/null | awk '{print $6}')
  echo "$ts   $pressure   ${free}G   ${active}G   ${compressed}G   ${wired}G   $swap"
  sleep 2
done
```

---

## 第五步：内存泄漏检测

> 针对可疑进程，检测其内存是否持续增长。

```bash
# 监控指定进程内存变化（采样 10 次，每次 3 秒）
TARGET_PID=<PID>
echo "时间        RSS(MB)    VSZ(MB)    %MEM"
for i in {1..10}; do
  ts=$(date "+%H:%M:%S")
  ps -p $TARGET_PID -o rss=,vsz=,%mem= 2>/dev/null \
    | awk -v t="$ts" '{printf "%s   %.1f       %.1f       %s\n", t, $1/1024, $2/1024, $3}'
  sleep 3
done

# 进程内存映射详情（需目标进程 PID）
vmmap $TARGET_PID 2>/dev/null | tail -20

# 查看进程的内存区域分布
vmmap --summary $TARGET_PID 2>/dev/null
```

### 判断是否泄漏

| 指标 | 正常 | 可疑泄漏 |
|------|------|---------|
| RSS 趋势 | 稳定或周期性波动 | 持续单调增长 |
| 30 秒内 RSS 增长 | < 10 MB | > 50 MB |
| VSZ 远大于 RSS | 正常（虚拟地址预留） | 若 RSS 也持续增长则可疑 |

---

## 第六步：分析与建议

根据采集数据，按以下框架给出结论：

### 判断逻辑

| 情况 | 指标 | 建议 |
|------|------|------|
| 内存压力 NORMAL | memory_pressure 绿色 | 无需操作，系统健康 |
| 内存压力 WARN | memory_pressure 黄色 | 检查 Top 进程，关闭不必要应用 |
| 内存压力 CRITICAL | memory_pressure 红色 | 紧急：关闭大内存进程，考虑重启 |
| Swap 已用 > 物理内存 50% | swapusage | 严重内存不足，需减少工作负载 |
| 单进程 RSS > 物理内存 25% | ps rss | 该进程内存占用异常，可能泄漏 |
| Wired 内存 > 物理内存 40% | vm_stat wired | 系统/内核模块占用过多，检查 kext |
| 压缩内存 > 物理内存 30% | vm_stat compressor | 系统在积极压缩，接近压力极限 |
| Free 很低但压力 NORMAL | vm_stat free | 正常，macOS 会积极利用内存做缓存 |

### 常见问题处理

**内存压力高 — 快速缓解：**
```bash
# 清除非活跃内存缓存（macOS 内置，安全）
sudo purge 2>/dev/null && echo "✅ 内存缓存已清除" || echo "⚠️ 需要 sudo 权限"
```

**高内存进程定位后操作：**
```bash
# 查看进程详情
ps -p <PID> -o pid,ppid,user,rss,vsz,%mem,command

# 查看进程内存分布
vmmap --summary <PID> 2>/dev/null | grep -E "TOTAL|MALLOC|__DATA"

# 进程打开的文件数（mmap 可能导致虚拟内存膨胀）
lsof -p <PID> 2>/dev/null | wc -l

# 强制结束（需确认）
# kill -9 <PID>
```

**Chrome / Electron 应用内存过高：**
```bash
# 列出所有 Chrome 子进程及内存
ps aux | grep -i "chrome\|electron\|code helper\|slack helper" \
  | awk '{sum+=$6; printf "%-8s %8.0f MB  %s\n", $2, $6/1024, $11}' \
  | sort -rk2

# Chrome 可在 chrome://memory-redirect/ 查看详细标签内存
echo "提示：在 Chrome 地址栏输入 chrome://memory-redirect/ 查看各标签内存"
```

**Swap 过大 — 减少 Swap 占用：**
```bash
# 查看哪些进程使用了 Swap（macOS 无直接命令，通过 vm_stat 间接判断）
# 关闭高内存进程后，Swap 会自动释放

# 重启后 Swap 自动清空（最彻底）
echo "提示：重启 Mac 会完全清空 Swap"

# 手动触发 Swap 释放（不推荐，可能导致短暂卡顿）
# sudo launchctl unload /System/Library/LaunchDaemons/com.apple.dynamic_pager.plist
# sudo launchctl load /System/Library/LaunchDaemons/com.apple.dynamic_pager.plist
```

**macOS 应用内存优化建议：**
```bash
# 查看登录项（Login Items），减少开机启动
osascript -e 'tell application "System Events" to get the name of every login item' 2>/dev/null

# 查看后台 Agent/Daemon 数量
launchctl list | grep -v "0\s*0\s*com.apple" | wc -l
echo "非系统 Agent/Daemon 数量（越多越占内存）"
```

---

## 模式说明

### `/mac-memory-monitor quick`
一次性快照：内存总量、压力等级、各区域占用、Swap 状态、Top 10 进程。10 秒内出结果，无需 sudo。

### `/mac-memory-monitor top`
持续监控 Top 内存进程，每 2 秒刷新，连续 10 次采样，展示内存趋势变化。

### `/mac-memory-monitor pressure`
重点采集内存压力等级、压缩器效率、Swap 趋势，连续 20 秒采样，判断压力是否稳定。

```bash
echo "时间        压力      空闲GB   压缩GB   SwapMB   Pageouts(增量)"
prev_po=0
for i in {1..10}; do
  ts=$(date "+%H:%M:%S")
  pressure=$(memory_pressure 2>/dev/null | grep "System-wide" | awk '{print $NF}')
  page_size=$(vm_stat | head -1 | grep -o '[0-9]*')
  free=$(vm_stat | awk -v ps="$page_size" '/Pages free/{gsub(/\./,"",$NF); printf "%.1f", $NF*ps/1073741824}')
  comp=$(vm_stat | awk -v ps="$page_size" '/compressor/{gsub(/\./,"",$NF); printf "%.1f", $NF*ps/1073741824}')
  swap=$(sysctl -n vm.swapusage 2>/dev/null | awk '{gsub(/M/,"",$6); print $6}')
  po=$(vm_stat | awk '/Pageouts/{gsub(/\./,"",$NF); print $NF}')
  delta=$((po - prev_po))
  [ $prev_po -eq 0 ] && delta="-"
  prev_po=$po
  echo "$ts   $pressure   $free   $comp   ${swap}M   $delta"
  sleep 2
done
```

### `/mac-memory-monitor leak`
对指定 PID 进行 30 秒内存增长监控（每 3 秒采样），结合 `vmmap --summary` 判断是否存在内存泄漏。

### `/mac-memory-monitor swap`
专注分析 Swap：文件大小、使用量趋势、Pageout/Swapin 频率，评估是否需要增加物理内存或减少工作负载。

```bash
echo "=== Swap 文件 ==="
ls -lh /private/var/vm/swapfile* 2>/dev/null || echo "无 swap 文件"
ls -lh /private/var/vm/sleepimage 2>/dev/null

echo ""
echo "=== Swap 使用 ==="
sysctl -n vm.swapusage

echo ""
echo "=== Swap 活动趋势（每 2 秒，共 10 次）==="
echo "时间        Swap已用    Swapins(累计)   Swapouts(累计)"
for i in {1..10}; do
  ts=$(date "+%H:%M:%S")
  swap=$(sysctl -n vm.swapusage 2>/dev/null | awk '{print $6}')
  si=$(vm_stat | awk '/Swapins/{gsub(/\./,"",$NF); print $NF}')
  so=$(vm_stat | awk '/Swapouts/{gsub(/\./,"",$NF); print $NF}')
  echo "$ts   $swap   $si   $so"
  sleep 2
done
```

---

## 安全规则

1. **只读监控**：不杀进程、不修改内存参数（除非用户明确要求）
2. **`sudo purge` 前告知**：清除缓存可能导致短暂性能下降，需用户确认
3. **kill 操作前**：展示进程详情并等待用户二次确认
4. **不干预系统进程**：PID < 200 或 `com.apple.*` 进程不建议终止
5. **vmmap 只用于诊断**：不修改进程内存布局

---

## 常用诊断命令速查

```bash
# 物理内存总量
sysctl -n hw.memsize | awk '{printf "%.0f GB\n", $1/1073741824}'

# 内存压力等级
memory_pressure

# vm_stat 完整输出
vm_stat

# Swap 使用
sysctl -n vm.swapusage

# Top 内存进程
ps aux --sort=-%mem | head -20

# 进程内存详情
vmmap --summary <PID>

# 清除文件缓存（安全，需 sudo）
sudo purge

# 查看压缩器效率
vm_stat | grep -E "compressor|decompress"

# macOS 内存页大小
vm_stat | head -1

# 特定进程 RSS/VSZ
ps -p <PID> -o pid,rss,vsz,%mem,command

# 所有进程总 RSS（估算实际使用）
ps aux | awk 'NR>1 {sum+=$6} END {printf "所有进程 RSS 合计: %.1f GB\n", sum/1048576}'

# 查看内核区域内存
vm_stat | grep -E "wired|kernel"

# Activity Monitor 命令行替代（综合视图）
top -l 1 -s 0 | head -12
```
