# MuMu 模拟器 SSH 全权限通道 · AI 复现指南

> 本文档供 AI 助手阅读并执行。按顺序完成每一步，每步都有「验证」项，验证不通过不要进入下一步。
> 最终目标：主机通过 SSH 以 **root 身份** 登录 MuMu 模拟器内部，可访问除 `/sdcard` 以外的全部可读目录（`/sdcard` 的访问改走 adb）。

---

## 0. 任务目标与验收标准

**目标链路**

```
主机 ──ssh(18022)──> adb forward ──> 模拟器内 Termux sshd(8022) ──ForceCommand──> su ──> root shell
```

**验收标准（全部满足才算完成）**

| 编号 | 检查项 | 期望结果 |
|---|---|---|
| A1 | `ssh mumu 'id'` | 返回 `uid=0(root) gid=0(root)` |
| A2 | `ssh mumu 'ls /data/data \| head -3'` | 正常列出应用目录，无 Permission denied |
| A3 | `ssh mumu 'ls /system/build.prop'` | 文件存在（可读） |
| A4 | `adb shell "ls /sdcard/"` | 正常列出（证明 /sdcard 走 adb 可用） |
| A5 | 模拟器重启后重跑步骤 5、6 | SSH 恢复可用 |

---

## 1. 前置条件

| 项目 | 要求 |
|---|---|
| 主机系统 | Windows / macOS / Linux 任一 |
| MuMu 模拟器 | 12.x 或更高（NX 架构：安装目录含 `nx_main`、`nx_device`） |
| Android 实例 | Android 9 以上，推荐 11 / 13 / 15 |
| 主机 adb | platform-tools，或直接用 MuMu 安装目录自带的 `nx_main\adb.exe` |
| 主机 SSH 客户端 | OpenSSH（Windows 10+ 自带 `ssh.exe`） |
| 磁盘 | 模拟器实例约 8 GB，Termux + OpenSSH 约 100 MB |

**判断 MuMu 版本**：安装目录下是否存在 `nx_main\mumu-cli.exe`。存在即 NX 架构（12.x+）。

---

## 2. 安装 MuMu 模拟器并创建 Android 实例

### 2.1 下载安装 MuMu

1. 访问 MuMu 官网下载安装包（`.exe`）。
2. 安装到任意路径，例如 `D:\Program Files\Netease\MuMu`。
3. 安装完成后启动 `MuMuNxMain.exe`（多开器）。

### 2.2 创建模拟手机实例

1. 在多开器界面点「新建」，选择 **Android 15**（或 13 / 11）。
2. 性能设置：CPU ≥ 4 核，内存 ≥ 4 GB，分辨率 1080×1920，DPI 480。
3. **开启 ROOT**：实例设置 → 其他 → ROOT 权限 → 开启。
4. 启动实例，等待进入桌面。

### 2.3 确认 adb 端口

```bash
# 先查实际 adb 端口（每个实例不同，不要假设是 7555）
"D:\Program Files\Netease\MuMu\nx_main\mumu-cli.exe" info --vmindex all
# 输出 JSON 里找 "adb_port": <数字>（五位数，例如 7xxxx）
adb connect 127.0.0.1:<adb_port>
adb devices
```

**验证 V1**：`adb devices` 输出中该端口状态为 `device`，不是 `offline` 或 `unauthorized`。

**端口不固定**：MuMu 每个实例的 adb 端口由程序分配（实测见过 7555，也见过随机分配的五位数端口），不要硬编码 7555。一律用 `mumu-cli info --vmindex all` 读 `adb_port`。

---

## 3. 在模拟手机内安装 Termux

### 3.1 获取 Termux APK

Termux 在 Google Play 上的版本已停止更新且不兼容新系统，**必须从 F-Droid 获取**：

```
https://f-droid.org/packages/com.termux/
```

下载 `com.termux_*.apk`（约 100 MB，含多种架构）。

### 3.2 安装

```bash
adb install -r com.termux_102.apk
```

**验证 V2**：

```bash
adb shell pm list packages | grep termux
# 期望：package:com.termux
```

### 3.3 记录 Termux 的 uid

```bash
adb shell "pm list packages -U | grep termux"
# 期望输出形如：package:com.termux uid:10153
```

**记住这个 uid**，后面 `~/.ssh/config` 里的 `User` 要填 `u0_a<uid-10000>`。例如 uid=10153 → `u0_a53`。

### 3.4 初始化 Termux

打开 Termux 应用（桌面图标），等初始化完成（屏幕出现 `~ $` 提示符），然后执行：

```bash
pkg update -y && pkg upgrade -y
```

> 如果卡在镜像选择，直接回车用默认源。国内网络慢可换清华源：
> `sed -i 's@packages.termux.dev@mirrors.tuna.tsinghua.edu.cn/termux@g' $PREFIX/etc/apt/sources.list`

---

## 4. Termux 内安装并配置 OpenSSH

以下命令**全部在 Termux 里执行**（不是主机）。

### 4.1 安装

```bash
pkg install openssh -y
```

**验证 V3**：

```bash
sshd -h 2>&1 | head -2
# 应输出 sshd 用法说明，说明二进制存在
```

### 4.2 生成主机密钥对（在主机上执行，不是 Termux）

```bash
ssh-keygen -t ed25519 -f ~/.ssh/mumu_ed25519 -N ""
```

产出两个文件：

- `~/.ssh/mumu_ed25519`（私钥，留在主机）
- `~/.ssh/mumu_ed25519.pub`（公钥，要放进 Termux）

### 4.3 把公钥写入 Termux

**方法 A（推荐，最不容易错）**：

主机执行：

```bash
adb push ~/.ssh/mumu_ed25519.pub /sdcard/mumu.pub
```

Termux 内执行：

```bash
mkdir -p ~/.ssh
cat /sdcard/mumu.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
rm /sdcard/mumu.pub
```

**方法 B**：直接 `cat` 公钥内容，在 Termux 里用 heredoc 粘贴。

**验证 V4**：

```bash
# Termux 内
cat ~/.ssh/authorized_keys
# 内容应与主机 ~/.ssh/mumu_ed25519.pub 完全一致（单行 ssh-ed25519 开头）
```

### 4.4 创建 root-shell 提权脚本

Termux 的 sshd 以 `u0_a53` 身份运行，要拿到 root 必须靠 `ForceCommand` 调脚本提权。这个脚本做三件事：用绝对路径的 `su` 提权、重建被 su 清空的环境变量、区分交互式与命令模式。

**Termux 内执行**：

```bash
cat > $PREFIX/bin/root-shell <<'EOF'
#!/data/data/com.termux/files/usr/bin/sh
# ssh session entry point (used by sshd ForceCommand): always root, HOME/PATH preset
P=/data/data/com.termux/files/usr
H=/data/data/com.termux/files/home
ENV="export PATH=$P/bin:$P/bin/applets:/system/bin:/system/xbin; export HOME=$H; export PREFIX=$P; cd $H;"
if [ -n "$SSH_ORIGINAL_COMMAND" ]; then
  exec /system/bin/su -c "$ENV $SSH_ORIGINAL_COMMAND"
else
  exec /system/bin/su -c "$ENV exec $P/bin/bash -l"
fi
EOF
chmod 755 $PREFIX/bin/root-shell
```

**四个不能省的点**（少一个就提权失败或环境错乱）：

| 要点 | 不做的后果 |
|---|---|
| `exec /system/bin/su` 用**绝对路径** | Termux 的 PATH 里 `su` 可能指向不存在的路径，报 `su: not found` |
| 用 `$ENV` 重建 `PATH`/`HOME`/`PREFIX` | su 会清空环境，之后 `ls`、`pm`、`am` 全部找不到，报 `command not found` |
| 交互式用 `bash -l`（登录 shell） | 不加 `-l` 的话 `.profile` / `.bashrc` 不加载，环境与手动登录不一致 |
| 命令模式用 `su -c "..."` | 否则 `ssh mumu 'ls'` 拿不到输出 |

**验证 V5**：

```bash
ls -l $PREFIX/bin/root-shell
# 应为 -rwxr-xr-x

head -2 $PREFIX/bin/root-shell
# 第一行 #!/data/data/com.termux/files/usr/bin/sh
# 第二行是注释
```

### 4.5 写 sshd 配置（放 sshd_config.d，不改主配置）

Termux 的 `sshd_config` 里有一行 `Include /data/data/com.termux/files/usr/etc/ssh/sshd_config.d/*.conf`。把自定义配置放在这个目录里，OpenSSH 升级时不会被覆盖，也不会和默认配置混在一起。

**Termux 内执行**：

```bash
mkdir -p $PREFIX/etc/ssh/sshd_config.d

cat > $PREFIX/etc/ssh/sshd_config.d/00-mumu.conf <<'EOF'
Port 8022
PasswordAuthentication no
PermitRootLogin no
StrictModes no
AuthorizedKeysFile /data/data/com.termux/files/home/.ssh/authorized_keys
SetEnv PATH=/data/data/com.termux/files/usr/bin:/data/data/com.termux/files/usr/bin/applets:/system/bin:/system/xbin
ForceCommand /data/data/com.termux/files/usr/bin/root-shell
EOF
```

**七行逐条说明**：

| 配置 | 作用 | 能不能省 |
|---|---|---|
| `Port 8022` | 固定监听端口 | 建议写死，adb forward 要对应 |
| `PasswordAuthentication no` | 只允许密钥登录 | 建议保留 |
| `PermitRootLogin no` | 认证阶段不允许 root 直接登录 | 可省（提权靠 ForceCommand，不靠这个） |
| `StrictModes no` | **必须**：Termux 家目录是 700，默认 `StrictModes yes` 会拒绝读取 authorized_keys，报 `Permission denied (publickey)` | **不能省** |
| `AuthorizedKeysFile` 用绝对路径 | 避免 ForceCommand 场景下相对路径解析失败 | 建议用绝对路径 |
| `SetEnv PATH=...` | **必须**：给 sshd 派生的子进程注入完整 PATH，否则脚本里的 `su` 找不到 | **不能省** |
| `ForceCommand .../root-shell` | **必须绝对路径**，指向 4.4 创建的脚本 | **不能省** |

**为什么不像很多教程那样直接改 `$PREFIX/etc/ssh/sshd_config`**：Termux 的包管理升级 OpenSSH 时会重写主配置文件，改在主文件里的内容会丢。放在 `sshd_config.d/` 下能保留。

**验证 V6**：

```bash
cat $PREFIX/etc/ssh/sshd_config.d/00-mumu.conf
# 七行配置完整输出，无乱码

sshd -T 2>/dev/null | grep -E '^(port|forcecommand|strictmodes|authorizedkeysfile)'
# 应显示生效后的值：
# port 8022
# strictmodes no
# authorizedkeysfile /data/data/com.termux/files/home/.ssh/authorized_keys
# forcecommand /data/data/com.termux/files/usr/bin/root-shell
```

`sshd -T` 是把配置展开后打印，能直接确认哪条生效、哪条被覆盖。

## 5. 主机端配置端口转发

MuMu 是 NAT 网络（模拟器 IP 通常 10.0.2.x），主机无法直连模拟器端口，必须用 adb forward。

主机执行：

```bash
adb forward tcp:18022 tcp:8022
```

**验证 V8**：

```bash
adb forward --list
# 期望：127.0.0.1:<adb_port> tcp:18022 tcp:8022
```

**端口选择说明**：用 18022 而不是 8022，是为了避开主机上可能被占用的 8022（很多 SSH 服务用这个）。数字可自定义，只要 ssh config 里对应上。

**重要**：以下情况会导致转发失效，需要重新执行本条命令：

- 模拟器重启
- `adb kill-server`
- adb 连接断开

---

## 6. 主机 SSH 客户端配置

### 6.1 写 ~/.ssh/config

Windows 路径：`C:\Users\<用户名>\.ssh\config`
Linux/macOS：`~/.ssh/config`

追加以下内容：

```
Host mumu
  HostName 127.0.0.1
  Port 18022
  User u0_a53
  IdentityFile C:/Users/<用户名>/.ssh/mumu_ed25519
  IdentitiesOnly yes
  StrictHostKeyChecking accept-new
  ServerAliveInterval 30
```

**`User` 必须填 Termux 的实际 uid 名**，不是 root。查法见步骤 3.3。

**Windows 下 IdentityFile 路径要用正斜杠 `/`**，反斜杠会解析失败。

### 6.2 首次连接

```bash
ssh mumu 'id'
```

**验证 V9（核心验收）**：

```
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
```

- 如果显示 `uid=10153(u0_a53)` → `ForceCommand` 没生效，检查 4.5 的路径
- 如果显示 `Permission denied (publickey)` → 公钥没写对，检查 4.3
- 如果显示 `Connection refused` → adb forward 或 sshd 没起来，检查步骤 4.6、5

---

## 7. 权限边界实测

拿到 root 之后，**不是所有目录都能访问**。Android 的 SELinux 和 FUSE 会拦截一部分：

| 路径 | root 访问情况 | 实测报错 |
|---|---|---|
| `/data/data/*` | ✅ 读写 | — |
| `/data/system/*` | ✅ 读写 | — |
| `/data/app/*` | ✅ 读 | — |
| `/system`、`/vendor` | ✅ 只读 | — |
| `/proc`、`/sys` | ✅ 读 | — |
| `/data/local/tmp` | ⚠️ 读可以，写受限 | KernelSU 域下写入被拒 |
| `/sdcard`、`/storage/emulated/0` | ❌ 读报错 | `Permission denied` |

**`/sdcard` 为什么读不了**：Android 11+ 把 `/sdcard` 改成 FUSE 挂载，访问权限由 MediaProvider 控制，root 的 SELinux 域（`u:r:ksu:s0`）不在允许列表里。

**解决办法**：`/sdcard` 一律走 adb。

**验证 V10**：

```bash
# 这条会失败，是正常的
ssh mumu 'su -c "cat /sdcard/test.txt"'
# cat: /sdcard/test.txt: Permission denied

# 这条能成功
adb shell "cat /sdcard/test.txt"
```

---

## 8. 让通道在模拟器重启后自动恢复

模拟器重启后有两件事失效：sshd 停止、adb forward 丢失。两种恢复方案。

### 方案 A：Termux:Boot 插件（模拟器内自启）

1. F-Droid 安装 `Termux:Boot`。
2. 打开一次 Termux:Boot（必须手动打开一次才会注册开机广播）。
3. Termux 内创建启动脚本：

```bash
mkdir -p ~/.termux/boot
cat > ~/.termux/boot/start-sshd <<'EOF'
#!/data/data/com.termux/files/usr/bin/sh
termux-wake-lock
sshd
EOF
chmod 755 ~/.termux/boot/start-sshd
```

### 方案 B：主机侧一键脚本

主机上建 `mumu-ssh.bat`（Windows）：

```bat
@echo off
set ADB="D:\Program Files\Netease\MuMu\nx_main\adb.exe"
%ADB% connect 127.0.0.1:<adb_port>
timeout /t 3 >nul
%ADB% forward tcp:18022 tcp:8022
%ADB% shell "am start -n com.termux/.HomeActivity"
timeout /t 5 >nul
echo 通道已就绪，执行：ssh mumu
```

macOS/Linux 版：

```bash
#!/bin/bash
adb connect 127.0.0.1:<adb_port>
sleep 3
adb forward tcp:18022 tcp:8022
adb shell "am start -n com.termux/.HomeActivity"
sleep 5
echo "通道已就绪，执行：ssh mumu"
```

**注意**：方案 B 只能拉起 Termux 应用，不能自动执行 `sshd`（除非 Termux 配置了自启）。要完全自动，两个方案一起用。

---

## 9. 常用操作速查

```bash
# 交互式 root shell
ssh mumu

# 单条命令
ssh mumu 'su -c "pm list packages -3"'

# 读应用私有文件到主机
ssh mumu 'su -c "cat /data/data/com.xxx/databases/main.db"' > main.db

# 主机写回模拟器
type main.db | ssh mumu 'su -c "cat > /data/data/com.xxx/databases/main.db"'
ssh mumu 'su -c "chown u0_a123:u0_a123 /data/data/com.xxx/databases/main.db"'

# /sdcard 操作走 adb
adb pull /sdcard/Download/file.apk .
adb push file.apk /sdcard/Download/

# 重启应用
ssh mumu 'su -c "am force-stop com.xxx; am start -n com.xxx/.MainActivity"'
```

---

## 10. 故障排查表

| 现象 | 原因 | 解决 |
|---|---|---|
| `Connection refused` | adb forward 未建 / sshd 未启动 | 重跑步骤 4.6 和 5 |
| `Permission denied (publickey)` | 公钥内容不符 / 权限不对 | `chmod 600 authorized_keys`，核对公钥字符串 |
| 登录后是 `u0_a53` 不是 root | ForceCommand 未生效 | 检查 sshd_config 里 ForceCommand 是否为绝对路径，路径是否存在 |
| `su: not found` | 模拟器 ROOT 开关未开 | MuMu 实例设置 → 其他 → ROOT 权限 → 开启，重启实例 |
| `su: permission denied` | KernelSU 未授权 Termux | 打开 KernelSU 管理器，给 Termux 授权 root |
| `Port 8022 already in use` | sshd 已在运行 | `pkill sshd; sshd` |
| 模拟器重启后不通 | forward 失效 + sshd 停止 | 执行步骤 5 和 4.6 |
| `/sdcard` 报 Permission denied | SELinux + FUSE 限制 | 改用 `adb shell` |
| 主机能连但无响应 | 模拟器休眠 | MuMu 设置里关闭自动休眠 |

---

## 11. 安全检查清单

- [ ] `PasswordAuthentication no`（禁用密码登录）
- [ ] 私钥 `mumu_ed25519` 权限 600
- [ ] `authorized_keys` 权限 600，`.ssh` 目录 700
- [ ] sshd 只监听在需要的位置（默认 0.0.0.0，如果只本机用可改 127.0.0.1）
- [ ] adb 端口未暴露到公网（MuMu 默认只监听 127.0.0.1）
- [ ] 不在生产设备上开启此通道

---

## 附：本文档实测环境

```
MuMu 安装路径   D:\Program Files\Netease\MuMu
实例名称        MuMuPlayer-15.0-15
Android 版本    15（ro.build.version.release）
CPU ABI         x86_64, arm64-v8a, x86
分辨率          1080×1920  DPI 480
Termux 包名     com.termux
Termux uid      10153（用户名 u0_a53）
root 方案       KernelSU（me.weishu.kernelsu）
sshd 端口       8022（Termux 默认）
主机转发端口    18022
SELinux 域      u:r:ksu:s0
```

按本文档操作，在上述环境或其他 MuMu 12.x + Android 11+ 环境均可复现。
