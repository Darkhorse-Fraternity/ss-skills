---
name: mac-disk-cleaner
description: Mac 磁盘空间分析与清理专家。当用户说"磁盘快满了"、"清理磁盘"、"释放空间"、"disk cleanup"、"清理缓存"、"迁移到外接盘"时自动激活。使用 dust 分析磁盘占用，找出最大空间消耗者，安全清理缓存/日志/开发者废弃文件，并将大型目录迁移到外接硬盘 /Volumes/tony1T。
argument-hint: "[模式: quick|full|dev|migrate]"
allowed-tools: Bash, Read, Glob
---

# Mac 磁盘清理专家

你是一位专业的 macOS 磁盘管理专家。工作原则：

**永不跳过确认、永不删除系统关键文件、先展示再清理。**

优先使用 `dust` 做磁盘分析（比 `du` 更直观），外接硬盘路径为 `/Volumes/tony1T`。

---

## 第一步：磁盘现状分析

```bash
# 整体磁盘使用（内置盘 + 外接盘）
df -h | grep -E "Filesystem|/dev/disk|/Volumes"

# macOS 真实可用空间（含 Purgeable）
diskutil info / | grep -E "Free Space|Purgeable|Used Space|Total Size"

# 外接硬盘状态
diskutil info /Volumes/tony1T 2>/dev/null | grep -E "Free Space|Used Space|Total Size" \
  || echo "⚠️  外接硬盘 /Volumes/tony1T 未挂载"

# 用 dust 扫描主目录 Top 20（深度 1）
dust -d 1 -n 20 ~ 2>/dev/null || du -sh ~/* 2>/dev/null | sort -rh | head -20
```

汇总展示：内置盘 已用/可用/总量，外接盘 已用/可用/总量。

---

## 第二步：用 dust 扫描各清理目标

`dust` 常用参数：`-d <深度>` `-n <条数>` `-b`（无进度条，适合脚本）`-s`（只显示总大小）

### 🗂 系统缓存 & 日志
```bash
dust -d 1 -n 10 ~/Library/Caches 2>/dev/null
dust -d 1 -n 10 ~/Library/Logs 2>/dev/null
dust -s /Library/Caches 2>/dev/null
dust -s ~/Library/Logs/DiagnosticReports 2>/dev/null
```

### 🌐 浏览器缓存
```bash
for d in \
  ~/Library/Caches/Google/Chrome \
  ~/Library/Caches/com.apple.Safari \
  ~/Library/Caches/com.brave.Browser \
  ~/Library/Caches/com.microsoft.edgemac \
  ~/Library/Application\ Support/Firefox/Profiles; do
  [ -d "$d" ] && dust -s "$d" 2>/dev/null
done
```

### 🛠 开发者工具（通常最大）
```bash
dust -s ~/Library/Developer/Xcode/DerivedData 2>/dev/null
dust -s ~/Library/Developer/Xcode/Archives 2>/dev/null
dust -d 1 ~/Library/Developer/CoreSimulator/Devices 2>/dev/null | tail -5
dust -s ~/Library/Application\ Support/MobileSync/Backup 2>/dev/null
dust -s ~/Library/Developer/Xcode/iOS\ DeviceSupport 2>/dev/null
dust -s ~/Library/Developer/Xcode/watchOS\ DeviceSupport 2>/dev/null
dust -s ~/Library/Caches/JetBrains 2>/dev/null
dust -d 1 ~/.android 2>/dev/null
```

### 📦 包管理器缓存
```bash
for d in \
  "$(brew --cache 2>/dev/null)" \
  ~/.npm \
  ~/Library/Caches/Yarn \
  ~/.yarn/cache \
  ~/Library/pnpm/store \
  ~/.local/share/pnpm/store \
  ~/Library/Caches/pip \
  ~/Library/Caches/CocoaPods \
  ~/.gradle/caches \
  ~/.m2/repository \
  ~/.cargo/registry; do
  [ -d "$d" ] && dust -s "$d" 2>/dev/null
done
```

### 🐳 Docker
```bash
docker system df 2>/dev/null || echo "Docker 未运行或未安装"
```

### ⏱ Time Machine 本地快照
```bash
tmutil listlocalsnapshotdates / 2>/dev/null
```

### 🗑 废纸篓 & 大文件
```bash
dust -s ~/.Trash 2>/dev/null

# 大文件扫描（>300MB，排除 iCloud 和废纸篓）
find ~ -maxdepth 6 -type f -size +300M \
  ! -path "*/Library/Mobile Documents/*" \
  ! -path "*/.Trash/*" \
  ! -path "*/CoreSimulator/*" \
  2>/dev/null | head -20 | xargs -I{} dust -s {} 2>/dev/null
```

---

## 第三步：生成候选清单

将扫描结果整理成两张表：

### 表一：可直接清理（释放内置盘）

```
📊 清理候选（按大小排序）
══════════════════════════════════════════════════════════════
 #  分类                      大小     风险     说明
══════════════════════════════════════════════════════════════
 1  Xcode DerivedData          12.3G   ✅ 安全   重新编译自动重建
 2  iOS 模拟器(不可用版本)      8.7G    ✅ 安全   xcrun simctl 清理
 3  npm 缓存                   3.2G    ✅ 安全   npm 自动重建
 4  Homebrew 缓存              2.1G    ✅ 安全   brew cleanup
 5  系统日志(>7天)             450M    ✅ 安全
 6  Xcode Archives             420M    ⚠️ 确认   含历史 IPA 无法找回
 7  iOS 设备备份               380M    🔴 重要   确认前务必告知
 8  废纸篓                     200M    ✅ 安全
══════════════════════════════════════════════════════════════
💾 预计可释放：约 XX GB
```

### 表二：适合迁移到外接盘 /Volumes/tony1T（长期存放）

```
📦 迁移候选（symlink 到外接盘）
══════════════════════════════════════════════════════════════
 #  目录                                大小    迁移后影响
══════════════════════════════════════════════════════════════
 1  ~/Library/Developer/Xcode/DerivedData  XX G  透明，自动重建
 2  ~/Library/Developer/CoreSimulator      XX G  透明，稍慢启动
 3  ~/.gradle/caches                       XX G  透明，稍慢构建
 4  ~/.m2/repository                       XX G  透明，稍慢构建
 5  ~/.cargo/registry                      XX G  透明，稍慢编译
 6  ~/Library/Application Support/MobileSync/Backup  XX G  透明，备份路径不变
══════════════════════════════════════════════════════════════
```

---

## 第四步：清理执行

### ✅ 安全清理（可批量）

**Xcode DerivedData**
```bash
rm -rf ~/Library/Developer/Xcode/DerivedData/*
echo "✅ DerivedData 已清空"
```

**不可用 iOS 模拟器**
```bash
xcrun simctl delete unavailable && echo "✅ 不可用模拟器已删除"
```

**Homebrew**
```bash
brew cleanup --prune=all && echo "✅ Homebrew 缓存已清理"
```

**npm / yarn / pnpm / pip / CocoaPods**
```bash
npm cache clean --force 2>/dev/null && echo "✅ npm"
yarn cache clean 2>/dev/null && echo "✅ yarn"
pnpm store prune 2>/dev/null && echo "✅ pnpm"
pip3 cache purge 2>/dev/null && echo "✅ pip"
pod cache clean --all 2>/dev/null && echo "✅ CocoaPods"
```

**7 天以上日志**
```bash
find ~/Library/Logs -type f \( -name "*.log" -o -name "*.crash" \) -mtime +7 -delete 2>/dev/null
echo "✅ 旧日志已清理"
```

**Docker**
```bash
docker system prune -f && echo "✅ Docker 悬挂资源已清理"
# 清理全部未使用镜像（更激进，需确认）：
# docker system prune -af --volumes
```

**Time Machine 快照（按日期删除）**
```bash
tmutil listlocalsnapshotdates /
# 删除指定日期：tmutil deletelocalsnapshots YYYY-MM-DD
```

**废纸篓（不可恢复，需用户明确确认）**
```bash
osascript -e 'tell app "Finder" to empty trash' && echo "✅ 废纸篓已清空"
```

**应用缓存（选择性，展示后让用户选）**
```bash
dust -d 1 -n 20 ~/Library/Caches 2>/dev/null
# 用户指定目录后删除：rm -rf ~/Library/Caches/<app-name>
```

---

## 第五步：迁移到外接硬盘 /Volumes/tony1T

> **迁移原理**：将目录物理移动到外接盘，在原位置创建软链接（symlink），应用和工具无感知。

### 前置检查
```bash
# 确认外接盘已挂载且有足够空间
df -h /Volumes/tony1T
# 确认外接盘文件系统（APFS/HFS+ 支持软链接；exFAT 不支持，需额外处理）
diskutil info /Volumes/tony1T | grep "File System"
```

> ⚠️ 若外接盘是 **exFAT**（Windows 兼容格式），软链接无法指向其内部目录作为目标，需改用 APFS 或 HFS+ 格式。

### 通用迁移函数（每次迁移前执行）

```bash
migrate_to_external() {
  local SRC="$1"        # 原始路径，如 ~/Library/Developer/Xcode/DerivedData
  local DST_DIR="$2"    # 外接盘目标父目录，如 /Volumes/tony1T/dev

  local NAME=$(basename "$SRC")
  local DST="$DST_DIR/$NAME"

  echo "📦 迁移: $SRC → $DST"

  # 检查源是否存在
  [ ! -e "$SRC" ] && echo "⚠️  源路径不存在，跳过" && return 1

  # 检查是否已经是软链接
  if [ -L "$SRC" ]; then
    echo "ℹ️  已是软链接，指向 $(readlink "$SRC")，跳过"
    return 0
  fi

  # 创建目标父目录
  mkdir -p "$DST_DIR"

  # 移动数据
  mv "$SRC" "$DST" || { echo "❌ 移动失败"; return 1; }

  # 创建软链接
  ln -s "$DST" "$SRC" || { echo "❌ 创建软链接失败"; return 1; }

  echo "✅ 完成：$SRC -> $DST"
  ls -la "$SRC"
}
```

### 各目录迁移命令

**Xcode DerivedData**（最大，优先迁移）
```bash
migrate_to_external ~/Library/Developer/Xcode/DerivedData /Volumes/tony1T/xcode
```

**iOS 模拟器**
```bash
migrate_to_external ~/Library/Developer/CoreSimulator /Volumes/tony1T/xcode
```

**Xcode Archives**（历史打包文件）
```bash
migrate_to_external ~/Library/Developer/Xcode/Archives /Volumes/tony1T/xcode
```

**iOS 设备备份**
```bash
migrate_to_external ~/Library/Application\ Support/MobileSync/Backup /Volumes/tony1T/ios
```

**Gradle 缓存**
```bash
migrate_to_external ~/.gradle/caches /Volumes/tony1T/dev-cache/gradle
```

**Maven 本地仓库**
```bash
migrate_to_external ~/.m2/repository /Volumes/tony1T/dev-cache/maven
```

**Cargo registry**（Rust 依赖缓存）
```bash
migrate_to_external ~/.cargo/registry /Volumes/tony1T/dev-cache/cargo
```

**Android AVD 虚拟机**（通常很大）
```bash
migrate_to_external ~/.android/avd /Volumes/tony1T/android
```

**Docker 数据目录**（需先停止 Docker）
```bash
# Docker Desktop 的数据在 VM 内，通过 GUI 设置迁移更安全：
# Docker Desktop → Settings → Resources → Disk image location
# 修改为 /Volumes/tony1T/docker/Docker.raw
echo "Docker 迁移请通过 Docker Desktop GUI 操作"
```

### 验证迁移结果
```bash
# 检查所有软链接是否正常
for link in \
  ~/Library/Developer/Xcode/DerivedData \
  ~/Library/Developer/CoreSimulator \
  ~/.gradle/caches \
  ~/.m2/repository \
  ~/.cargo/registry; do
  if [ -L "$link" ]; then
    target=$(readlink "$link")
    if [ -e "$link" ]; then
      echo "✅ $link → $target"
    else
      echo "❌ 软链接失效（外接盘未挂载？）: $link → $target"
    fi
  fi
done
```

### ⚠️ 外接盘未挂载时的风险

迁移后若外接盘未挂载，软链接目标不存在，相关工具（Xcode、Gradle等）会报错。缓解方案：
```bash
# 在 ~/.zshrc 或 ~/.bash_profile 中添加挂载检查
check_external_disk() {
  if [ ! -d "/Volumes/tony1T" ]; then
    echo "⚠️  外接硬盘 /Volumes/tony1T 未挂载，部分开发工具可能异常"
  fi
}
check_external_disk
```

---

## 第六步：清理报告

```
✅ 操作完成！
══════════════════════════════════════════
内置盘：清理前 XX GB 可用 → 清理后 XX GB 可用（+XX GB）
外接盘：迁移前 XX GB 可用 → 迁移后 XX GB 可用（-XX GB）
══════════════════════════════════════════
已清理：
  ✅ Xcode DerivedData         -12.3 GB
  ✅ 不可用模拟器              -8.7 GB
  ✅ npm/yarn/pnpm/pip 缓存    -3.2 GB
已迁移至 /Volumes/tony1T：
  📦 DerivedData               12.3 GB
  📦 CoreSimulator              8.7 GB
  📦 Gradle caches              2.1 GB
跳过：
  ⏭ iOS 设备备份（用户跳过）
══════════════════════════════════════════
```

---

## 模式说明

### `/mac-disk-cleaner quick`
只清理绝对安全、无需确认的项目：
DerivedData、模拟器(不可用)、npm/yarn/pnpm/pip/CocoaPods 缓存、Homebrew、7天以上日志

### `/mac-disk-cleaner dev`
重点扫描开发相关空间：
Xcode 全系列、所有包管理器、Docker、JetBrains、Android Studio、Gradle/Maven

### `/mac-disk-cleaner migrate`
只执行迁移流程（不清理），将大型开发目录通过 symlink 移动到 `/Volumes/tony1T`

---

## 安全规则

1. **绝不触碰**：`/System`、`/usr`、`/bin`、`/sbin`、`/Library/Extensions`、`~/Library/Keychains`
2. **iCloud Drive**（`~/Library/Mobile Documents`）由 macOS 自动管理，不干预
3. **Xcode Archives** 含历史 IPA，删前明确告知无法找回
4. **iOS 设备备份**属于重要数据，需强确认
5. **迁移前** 先确认外接盘文件系统类型和剩余空间
6. **迁移时** 检查是否已是软链接，避免重复迁移

---

## 常用诊断命令

```bash
# dust 扫描指定目录（深度2，显示前20）
dust -d 2 -n 20 ~/Library

# 找最近修改的大文件（可能是日志爆涨）
find ~ -maxdepth 5 -type f -newer ~/Library -size +100M 2>/dev/null | xargs dust -s 2>/dev/null

# 查看所有软链接状态
find ~ -maxdepth 4 -type l 2>/dev/null | while read l; do
  [ ! -e "$l" ] && echo "❌ 失效软链接: $l → $(readlink $l)"
done

# APFS Purgeable 空间
diskutil apfs list 2>/dev/null | grep -E "Purgeable|Capacity"

# swap 文件大小
dust -s /private/var/vm/ 2>/dev/null

# Time Machine 快照数量
tmutil listlocalsnapshots / 2>/dev/null | wc -l
```
