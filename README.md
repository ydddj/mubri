# Mubri

面向 **Lemon Music（柠檬音乐）** 项目体系的飞牛 NAS（fnOS）官方音乐（`trim.music`）零侵入桥接应用（**纯 Rust 全静态单二进制：`x86_64-unknown-linux-musl` + `aarch64-unknown-linux-musl` 双架构**）。

> 本仓库为 **Mubri 公开发布仓**（原 `Mubridge` 于 `v0.7.0` 正式更名为 **Mubri**），仅提供使用说明、校验文件与 [GitHub Releases](https://github.com/ydddj/mubri/releases) 成品 `.fpk` 安装包。

## 核心特点

- **全静态单二进制、双架构支持、极低占用**：纯 Rust + `musl` 静态编译（同时支持 `x86_64` 与 `arm64` 飞牛 NAS；内嵌 QuickJS 沙盒 `rquickjs`，零 glibc 依赖、零 Python 运行时、零 Node.js、零外部 wheel/venv），静态内嵌零 `innerHTML` / 零内联 `<script>` 暗黑自适应管理页面。
- **零侵入 & 可逆 & 自愈**：仅在 Socket 层透明代理，非桥接请求原样流式透传至官方 `trim-music`；退出、崩溃或卸载自动回滚；FPK 后台模式下当官方 `trim.music` 重启/升级时，`mubri supervisor` 支持受控指数退避自愈重接；同一二进制通过 `mubri-restore` 软链（兼容 `mubridge-restore`）即提供零依赖独立应急还原命令。
- **双模单进程共享状态**：`mubri supervisor` 专注 `SO_PEERCRED` + `/proc/<pid>/exe` + `renameat2(RENAME_NOREPLACE)` 原子接管、旧版 `Mubridge` 冲突防呆、官方重启自愈与退出必还原；`mubri worker` 在同一 Tokio 运行时内同时监听代理 UDS 与飞牛桌面管理网关 UDS（`0600` in `0700` dir）。
- **完整功能覆盖**：
  - **三模式飞牛本地优先 + 多源协同**：`standalone`（飞牛本地优先 → 内置 `lx_builtin` / 自定义 LX `.js` 音源在线兜底，亦兼容 `netease_api` / `lxserver` / `http_json`） / `lemon`（默认，飞牛本地优先 → Lemon 本地曲库兜底 → 在线音源） / `hybrid`（飞牛本地优先 → Lemon 本地兜底 → 双源自动回落）；代理层按用户 `Cookie` 严格隔离缓存，支持纯歌名清洗、飞牛云刮削连字符副标题/OST 清洗、受控 DJ/Remix 署名歌手匹配、繁简归一、单字 CJK 艺人精确匹配与纯符号标题隔离索引、ISRC/版本词防串台、无损高解析择优，以及非零 `Range` 续传承载端/音质/资源指纹锁定与 CAS 并发防混拼；
  - 纯 Rust 内嵌 QuickJS 沙盒：支持多文件 `.js` / 多行 URL 批量导入（上限 50 源）、2D/1D 拖拽排序与键盘微调、启停、按源分平台开关（按钮锚定浮层）与连通测试，多源首播按候选数动态时间片防饿死，支持管理页一键导出 `.js` 音源，全量检测支持后台执行、恢复进度、慢源预警及失败分阶段耗时诊断；
  - 暗黑模式与向导式管理面、四条腿搜索、全平台并发均衡发现、加密音频容器自动穿透换源、SQLite WAL 收藏（超限自动淘汰同步解绑 pin + 启动期双向对账）/ 播放历史及分平台冷处理。
  - **应用内安全一键更新 & 连接测试弹窗（`v0.8.0` 新增）**：管理页支持自动识别 `x86_64` / `aarch64` 架构检查最新 GitHub Release、可选加速镜像（严格 SSRF 校验）、内置 Ed25519 多公钥轮换表强制验签 `SHA256SUMS.sig` 与 `.fpk` 完整性、脱离进程事务化升级与失败自动回滚；连接测试结果改为结构化弹窗展示并移除顶部持久横幅。
- **安全基线**：
  - 推荐使用最小权限 Lemon 普通账号（`role=user`）；
  - 凭据独立落 `0600 secrets.json`（`flock` 原子写入），全链路脱敏；
  - 管理面强制 `X-Trim-Isadmin: true` + `X-Requested-With: mubri`（兼容旧 `mubridge`）+ 同源 `Origin` 校验。

## 下载与校验

前往 [Releases](https://github.com/ydddj/mubri/releases/latest) 按飞牛 NAS 架构下载对应安装包、`SHA256SUMS` 与 Ed25519 签名文件 `SHA256SUMS.sig`：

```bash
sha256sum -c SHA256SUMS
```

- **离线发布签名公钥（`mubri-release-2026-01`，Ed25519 Raw 32B Base64）**：`6zt1dM9Dh88xolkzWYSiGPyGtL5ISh1rMe64iIONIDw=`
- 从 `v0.8.0` 起，飞牛 NAS 上已安装的 Mubri 管理页已内置应用内一键检查与升级能力，将自动强制验签 `SHA256SUMS.sig` 与 `.fpk` 哈希后再安全升级。

当前最新版本：**`v0.8.0`**
- **x86_64**：`mubri-0.8.0-x86_64.fpk`（`5,539,967` B，SHA256：`7c409e8940c0433941a97aa5d61c1c9835299d974c2b5da358f7c2977ae7d3ff`）
- **ARM64（aarch64）**：`mubri-0.8.0-arm64.fpk`（`5,217,813` B，SHA256：`e181809b6b717201a7d65513f10cc01278755c65be02ab42e2414b9708f99518`）

> 注：ARM64 安装包已通过交叉编译与静态/ELF/Manifest 验包；如在真实 ARM64 飞牛设备上遇到架构适配问题欢迎反馈。

## 安装与使用（fnOS 应用中心）

1. 根据 NAS 处理器架构下载对应 `.fpk`（x86_64 或 arm64）；
2. 在飞牛应用中心选择「手动安装」上传 `.fpk`；
3. 若当前已运行旧版 **`Mubridge`** 或其他第三方音乐接管插件，请先在应用中心**停用并卸载旧版 `Mubridge`**（或停用冲突插件）并确认 `/run/trim_music.socket` 已恢复为官方直连后再安装启动 **`Mubri`**（`Mubri` 检测到冲突会主动 fail-closed 拦截，绝不双抢 socket）；
4. 启动后，由飞牛桌面管理员打开桌面上的 **Mubri** 图标（经 `/app/mubri/`、`0600` `gatewaySocket` 与 `X-Trim-Isadmin: true` 鉴权），按需配置 Lemon Music 地址或启用内置 LX 音源保存即可生效；
5. 升级或停用时会自动将 `/run/trim_music.socket` 原子还原为官方直连，`/var/apps/mubri/var` 内的用户配置与 `0600 secrets.json` 完整保留。

## 从旧版 `Mubridge` 平滑迁移至 `Mubri`（只读复制、随时可逆）

由于 `v0.7.0` 将应用标识由 `mubridge` 变更为 `mubri`（默认数据目录 `/var/apps/mubri/var`），**`Mubri` 绝不会擅自修改或删除旧版 `/var/apps/mubridge/var/`**。如需完整保留旧版配置、凭据、自定义 LX 音源、实体映射库与收藏/历史库：

1. 在应用中心**停用并卸载旧版 `Mubridge`**；
2. 安装新版 **`Mubri`**（若自动启动请先在应用中心停用 `Mubri`）；
3. SSH 登录 NAS，以 `root` 权限确认旧版 `/var/apps/mubridge/var/secrets.json` 存在后执行只读复制（保留 `0700`/`0600` 权限）：

```bash
SRC=/var/apps/mubridge/var
DST=/var/apps/mubri/var

sudo mkdir -p "$DST" && sudo chmod 700 "$DST"
for f in config.json secrets.json entity_map.sqlite entity_map.sqlite-wal entity_map.sqlite-shm user_data.sqlite user_data.sqlite-wal user_data.sqlite-shm; do
  if [ -f "$SRC/$f" ]; then
    sudo cp -a "$SRC/$f" "$DST/$f" && sudo chmod 600 "$DST/$f"
  fi
done
if [ -d "$SRC/lx_sources" ]; then
  sudo cp -a "$SRC/lx_sources" "$DST/lx_sources"
  sudo chmod 700 "$DST/lx_sources"
  sudo find "$DST/lx_sources" -type f -exec chmod 600 {} +
fi
```

4. 返回应用中心启动 **`Mubri`**，核对配置、LX 音源与收藏/历史恢复正常即可。

## 应急一键还原官方直连

安装包通过 `usr-local-linker` 将 `bin/mubri-restore` 暴露至 `/usr/local/bin/mubri-restore`，零外部运行时依赖：

```bash
sudo /usr/local/bin/mubri-restore
# 仅预检（不修改任何 socket）：
sudo /usr/local/bin/mubri-restore --dry-run
```

## 许可证与致谢

- 遵循仓库根目录 `LICENSE`；
- 飞牛应用中心 `.fpk` 生命周期与 Socket 接管思路合规参考 MIT 协议开源项目 [javycoder/fnos_music_ext](https://github.com/javycoder/fnos_music_ext)。
