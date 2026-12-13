 # ESurfingClient-C (修复版)

> 本项目 fork 自 [BadGhost520/ESurfingClient-CVersion](https://github.com/BadGhost520/ESurfingClient-CVersion)，修复了导致路由器断网、内存泄漏、磁盘写爆、DNS 崩溃等多个关键问题。

> **最新编译**: [v2.3.2-r3](https://github.com/bybixi/ESurfingClient-CVersion/releases/tag/v2.3.2-r3)

## v2.3.2-r3 更新

本版基于上游 v2.3.2-r2，合入本 Fork 的两组修复。

- 修复线程传参、空配置文件句柄泄漏和 XML 异常路径内存泄漏，补充 HTTP、配置及数字解析边界检查。
- 控制通道令牌生成失败时停止启动，Linux 服务卸载失败时返回错误。
- OpenWrt 服务启停时，在没有认证实例运行的情况下归档日志，按修改时间合计保留最近 10 份归档和轮转日志。清理 LuCI 安装暂存文件和卸载残留 ACL。

[安装方法](#安装方法) · [全部版本](https://github.com/bybixi/ESurfingClient-CVersion/releases)

<details>
<summary>旧版 v2.0.5-r1 运行截图与修复记录（仅供历史参考）</summary>

## 本人路由器7天负载下实际运行情况

<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/e54ad461-f731-48c4-9878-bdb98a41f679" />

## 与上游版本的区别

### 断网修复（核心）

| 问题 | 根因 | 修复 |
|------|------|------|
| 进程挂死无日志 | `curl_easy_perform()` 卡在 DNS 解析，无连接超时 | `CURLOPT_CONNECTTIMEOUT` (5s) + `CURLOPT_NOSIGNAL` |
| 内存泄漏 OOM | 5 个函数中 `body_data` 未释放 | 所有 `get()`/`post()` 返回后 `free(body_data)` |
| 重连认证失败 | `s_school_id`/`s_domain`/`s_area` 用过期值 | 重连前 `reset_network_state()` 清空 |
| 重定向 URL 过期 | `last_location_lock` 不重置 | `clean()` 中重置 |

### 磁盘/DNS 修复

| 问题 | 根因 | 修复 |
|------|------|------|
| `/tmp` 被日志写满 | `log_lv=VERBOSE` 每秒 1 条，2 天写满 117MB | 默认 WARN，256KB 轮转，最多 2 个文件 |
| DNS 打挂 dnsmasq | 每秒 curl 无 DNS 缓存 | `CURLOPT_DNS_CACHE_TIMEOUT=300s` |
| 高频 CPU/网络 | 在线每秒 `check_network_status()` | 轮询间隔 1s → 5s |
| procd 日志刷屏 (r7) | `stdout 1/stderr 1` 所有日志重复输出到系统日志 | 改为 `stdout 0/stderr 0` |
| 配置文件默认 VERBOSE (r7) | 多处 `log_lv` 默认值不一致 (4/5/6) | 统一为 3 (WARN)：config.json、LuCI、代码 |

### 多线程优雅退出

| 问题 | 修复 |
|------|------|
| `run()` `retry_*` 是 `static` 共享变量 → 数据竞争 | `static _Thread_local` |
| watchdog `sim_thread_destroy()` 释放运行中的线程 | 设 `is_running=false` 等待自然退出 |
| `term()` 重试不检查退出标志 | `g_thread_keep_alive` 检查 |
| `get_last_location()` 重定向死循环 | 退出信号检查 |
| `shut()` 线程句柄 + 数组泄漏 | `free(thread)` + `free(g_prog_status)` |
| `clean_logger()` `return` 后死代码 (r7) | 关闭 handle 后清理无法执行的 rename 逻辑 |
### r1 (2.0.5) 安全与可用性加固

| 范围 | 修复 |
|------|------|
| 凭据泄露 | 登录 XML 含明文账号密码，VERBOSE 级别会把整段内容写进 `run.log`；改为只记录长度，内容一律不回显 |
| 文件权限 | 配置与日志文件改为以 `0600` 创建；原来受 umask 影响是 `0644`，同机其他用户可以读到密码 |
| 本地 Web 鉴权 | `/api/getConfigs` 增加 `Host` / `Origin` 校验，挡住 DNS rebinding 读取账号；配置不可用时返回空配置而不是 500 |
| 配置自锁 | 配置损坏不再直接退出或死等，改为周期重读，文件改好后自动继续；Web 服务提前到配置之前启动，页面始终能打开 |
| 网络检测 | 主检测地址失败时退到固定 IP 备用地址（`1.1.1.1`），不再把 DNS 抖动当成断网 |
| 构建可信度 | 8 个 OpenWrt 构建加 `set -eo pipefail`，并对产物做存在性断言；原来 `make ... \| tail` 会吞掉失败码，缺包也显示成功 |
| 打包 | 去掉 `postinst` 里多余的 `restart`（装一次包会启动两遍）；init 脚本补 `term_timeout 15`，并在停止时归档 `run.log` |

### r7 稳定性与安全加固

| 范围 | 修复 |
|------|------|
| 并发状态 | 运行状态改用 C11 原子变量；认证线程的 XML、网络响应头状态改为线程局部存储 |
| 线程创建 | 修复将普通指针存入函数指针数组导致的未定义行为 |
| 安全退出 | 信号处理器只设置退出标志，由主线程统一停止 Web、认证线程、curl 和日志系统 |
| 网络请求 | 统一初始化/清理 libcurl，限制响应体大小，并对响应头长度和回调乘法溢出进行检查 |
| 配置读取 | 限制配置文件大小，校验 JSON 类型、账号字段长度、账号数量和 OpenWrt `mark` 值 |
| 加解密 | 拒绝非法十六进制字符及非完整分组密文，补充长度溢出检查 |
| Web 管理页 | 仅监听 `127.0.0.1:8888`，配置接口不再返回明文密码，并修复重复响应与 JSON 泄漏 |
| OpenWrt/LuCI | 主程序包按目标架构构建，收紧日志 ACL，并修复卸载脚本清理路径 |

### CI 修复

| 问题 | 修复 |
|------|------|
| `feeds install esurfingclient` 失败 | 本地包不需要 |
| `workflow_dispatch` `inputs` 为空 | `\|\| '默认值'` fallback |
| SDK 缓存导致不重编译 | 先 `rm -rf` 缓存再 `cp` 源码 |
| 缺少快速 C 代码检查 | 新增桌面 Linux 与 OpenWrt 两套 C11 `-fsyntax-only` CI |

</details>

## 安装方法

从 [Releases](https://github.com/bybixi/ESurfingClient-CVersion/releases/latest) 下载对应平台的文件。OpenWrt 主程序按软件包架构命名，LuCI 选同版本、同格式的 all 包。

- 升级前备份 /etc/config/esurfingclient 和 /etc/esurfingclient/ 下的现有配置，使用自定义目录时一并备份。请勿先卸载主程序，卸载脚本会清理配置。
- mediatek/filogic 和 qualcommax/ipq60xx 通常选 aarch64_cortex-a53，ramips/mt7621 选 mipsel_24kc。请以路由器报告的架构为准。
- 使用 opkg 的设备选 IPK，使用 apk 的设备选 APK。请先与 Release 中的 SHA256SUMS 对照校验。
- 升级时服务可能重启，请预留校园网重新认证时间。

## 原项目说明

根据 Rsplwe 大佬的 Kotlin 源码编写的纯 C 版本天翼校园认证客户端。程序文件仅 2MB，跨平台跨架构，支持 OpenWrt / Windows / Linux / macOS。

> 理论上只要是用天翼校园网客户端的学校都可以用，不论省份。

## 支持的系统和架构

| 系统 | 架构 | 包管理器 |
|:---:|:---:|:---:|
| Windows | x86_64 | / |
| Linux | x86_64 | / |
| macOS | x86_64 / arm64 | / |
| OpenWrt | x86_64 / mipsel_24kc / aarch64_cortex-a53 / aarch64_generic | opkg / apk |

## 使用教程

- [Windows, Linux, macOS 环境](docs/Desktop.md)
- [OpenWRT 环境](docs/OpenWRT.md)
- [OpenWRT 进阶 - 多播](docs/OpenWRT_mwan3.md)
- [自行编译指南](docs/Compile.md)

## AI 辅助声明

本项目修复由 AI 辅助完成：

- **DeepSeek** / **MiMo** — 代码编写
- **ChatGPT** — 代码审查
- **Claude Code** / **Codex** 插件 — 代码编写与集成

所有 AI 产出均已人工审查确认后合并。

## 致谢

原作者 [BadGhost520](https://github.com/BadGhost520) 及所有贡献者

还有我的钱包（改这玩意烧了我差不多40块钱的token）
