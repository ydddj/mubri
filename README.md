# Mubridge

面向 **Lemon Music（柠檬音乐）** 项目体系的飞牛 NAS（fnOS）官方音乐（`trim.music`）零侵入桥接应用（**纯 Rust 全静态单二进制 `x86_64-unknown-linux-musl`**）。

> 本仓库为 **Mubridge 公开发布仓**，仅提供使用说明、校验文件与 [GitHub Releases](https://github.com/ydddj/mubridge/releases) 成品 `.fpk` 安装包。

## 核心特点

- **全静态单二进制、极低占用**：纯 Rust + `musl` 静态编译（内嵌 QuickJS 沙盒 `rquickjs`，零 glibc 依赖、零 Python 运行时、零 Node.js、零外部 wheel/venv），静态内嵌零 `innerHTML` / 零内联 `<script>` 暗黑自适应管理页面。
- **零侵入 & 可逆**：仅在 Socket 层透明代理，非桥接请求原样流式透传至官方 `trim-music`；退出、崩溃或卸载自动回滚；同一二进制通过 `mubridge-restore` 软链即提供零依赖独立应急还原命令。
- **双模单进程共享状态**：`supervisor` 专注 `SO_PEERCRED` + `/proc/<pid>/exe` + `renameat2(RENAME_NOREPLACE)` 原子接管与退出必还原；`worker` 在同一 Tokio 运行时内同时监听代理 UDS 与飞牛桌面管理网关 UDS（`0600` in `0700` dir）。
- **完整功能覆盖**：
  - **三模式飞牛本地优先 + 多源协同**：`standalone`（飞牛本地优先 → 内置 `lx_builtin` / 自定义 LX `.js` 音源在线兜底，亦兼容 `netease_api` / `lxserver` / `http_json`） / `lemon`（默认，飞牛本地优先 → Lemon 本地曲库兜底 → 在线音源） / `hybrid`（飞牛本地优先 → Lemon 本地兜底 → 双源自动回落）；代理层按用户 `Cookie` 严格隔离缓存，支持纯歌名清洗、飞牛云刮削连字符副标题/OST 清洗、受控 DJ/Remix 署名歌手匹配、繁简归一、ISRC/版本词防串台、无损高解析择优，以及非零 `Range` 续传承载端/音质/资源指纹锁定与 CAS 并发防混拼；
  - 纯 Rust 内嵌 QuickJS 沙盒：支持多文件 `.js` / 多行 URL 批量导入（上限 50 源）、2D/1D 拖拽排序与键盘微调、启停、按源分平台开关（按钮锚定浮层）与连通测试，全量检测支持后台执行、恢复进度及分阶段耗时/超时细粒度诊断；
  - 暗黑模式与向导式管理面、四条腿搜索、全平台并发均衡发现、加密音频容器自动穿透换源、SQLite WAL 收藏/播放历史及分平台冷处理。
- **安全基线**：
  - 推荐使用最小权限 Lemon 普通账号（`role=user`）；
  - 凭据独立落 `0600 secrets.json`（`flock` 原子写入），全链路脱敏；
  - 管理面强制 `X-Trim-Isadmin: true` + `X-Requested-With: mubridge` + 同源 `Origin` 校验。

## 下载与校验

前往 [Releases](https://github.com/ydddj/mubridge/releases/latest) 下载 `mubridge-<version>-x86_64.fpk` 与 `SHA256SUMS`：

```bash
sha256sum -c SHA256SUMS
```

当前最新版本：**`v0.6.1`**
- 安装包：`mubridge-0.6.1-x86_64.fpk`（`5,453,168` B）
- SHA256：`f69a3556446cf12282febcb7e27fcb95b1db453753998bb704b91c522f561122`

## 安装与使用（fnOS 应用中心）

1. 在飞牛 NAS（fnOS `x86_64`）应用中心选择「手动安装」，上传 `mubridge-0.6.1-x86_64.fpk`；
2. 若当前已运行其他第三方音乐接管插件（例如 `fnmusic-hub`），请先在应用中心**停用**该冲突插件并确认 `/run/trim_music.socket` 已恢复为官方 `trim-music` 直连，再启动 `Mubridge`（`Mubridge` 遇到第三方接管会主动拒绝覆盖并以退出码 `2` 报错，绝不破坏已有环境）；
3. 启动后，由飞牛桌面管理员打开桌面上的 **Mubridge** 应用图标，填入 Lemon Music 地址（如 `http://127.0.0.1:7983/api`）与最小权限普通账号（`role=user`），点击「测试连接」并保存即可生效。也可选择独立运行，启用对应平台的 LX 音源后，无需外部 API 即可浏览该平台的榜单与推荐；
4. 升级或停用时会自动将 `/run/trim_music.socket` 原子还原为官方直连，`/var/apps/mubridge/var` 内的用户配置与 `0600 secrets.json` 完整保留。

## 应急一键还原官方直连

```bash
sudo /usr/local/bin/mubridge-restore
# 或预检（不修改任何 socket）：
sudo /usr/local/bin/mubridge-restore --dry-run
# 或直接通过主二进制子命令：
sudo /var/apps/mubridge/target/bin/mubridge restore
```

## 许可证与致谢

- 本项目采用 [MIT License](LICENSE) 开源。
- 零侵入 Unix Socket 接管架构、飞牛音乐协议适配思路与 fnOS `.fpk` 打包实践参考自开源项目 [`javycoder/fnos_music_ext`](https://github.com/javycoder/fnos_music_ext)（MIT License），特此致谢。
