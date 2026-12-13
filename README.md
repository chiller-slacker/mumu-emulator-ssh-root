# MuMu 模拟器 SSH 全权限通道

给主机打通一条到模拟器里那部 Android 手机的 SSH，进去就是 root，把手机当 Linux 用。

```
主机 ──ssh(18022)──> adb forward ──> 模拟器内 Termux sshd(8022) ──ForceCommand──> su ──> root shell
```

MuMu 在 NAT 网络里，主机碰不到它的端口，所以用 adb forward 进模拟器；
Android 没有 sshd，用 Termux 的 OpenSSH 补上；
Termux 的 sshd 是普通应用身份，要 root 就在 ForceCommand 里调 su 提权，并把被 su 清空的环境变量重建。

## 仓库内容

| 文件 | 用途 |
| --- | --- |
| `MuMu模拟器SSH全权限通道-AI复现指南.md` | 给 AI 执行的手册，带验证项和排障表，端口 / uid / 路径按实际环境替换 |
| `使用说明.txt` | 给人看的版本，把每一步的道理说清楚 |
| `LICENSE` | MIT |

## 做完之后应该看到

| 编号 | 命令 | 期望 |
| --- | --- | --- |
| A1 | `ssh mumu 'id'` | `uid=0(root) gid=0(root)` |
| A2 | `ssh mumu 'ls /data/data \| head -3'` | 正常列出应用目录 |
| A3 | `ssh mumu 'ls /system/build.prop'` | 文件存在 |
| A4 | `adb shell "ls /sdcard/"` | 正常列出，`/sdcard` 走 adb |

## 四步搭起通道

1. **模拟器**：MuMu 12.x 以上的实例，开 ROOT，用 `mumu-cli info --vmindex all` 读实际的 `adb_port`，`adb connect` 上去。
2. **模拟器里**：从 F-Droid 装 Termux，`pkg install openssh`，把主机公钥写进 `~/.ssh/authorized_keys`，建 `root-shell` 提权脚本，sshd 配置放到 `sshd_config.d/` 下。
3. **主机上**：`adb forward tcp:18022 tcp:8022`，在 `~/.ssh/config` 里加一段 `Host mumu`，`User` 填 Termux 的 `u0_a53`，不是 root。
4. **连**：`ssh mumu 'id'` 返回 root 就完成。

模拟器重启会丢 sshd 和 forward，重跑对应的两条命令就行；Termux:Boot 加一个 `adb forward` 脚本可以做到开机自恢复。

## 权限边界

`/data/data`、`/data/system`、`/system`、`/proc` 都可读写；`/sdcard` 不行，Android 11 以后它是 FUSE 挂载，root 的 SELinux 域不在白名单里，传文件请走 `adb push` / `adb pull`。

## 安全

- 通道等于把模拟器的 root 全开，只在自己的模拟器里用。
- `PasswordAuthentication no` 不要改，私钥与 `authorized_keys` 保持 600。
- adb 端口不要映射到公网，MuMu 默认只监听 `127.0.0.1`。
- 生产设备不要开这条路。

## 授权

文档以 MIT 协议发布，见 `LICENSE`。
