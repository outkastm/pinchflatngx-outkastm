# Pinchflat-NGX for TerraMaster TOS 7 (`pinchflatngx-outkastm`)

**Pinchflat-NGX** is a self-hosted YouTube media manager and automated downloader built with Elixir/Phoenix, `yt-dlp`, and `ffmpeg` — featuring a Material 3 AMOLED interface, scheduled channel/playlist downloads, Plex/Jellyfin/Kodi metadata organization, podcast RSS feeds, SQLite storage, and optional OIDC single sign-on — packaged for TerraMaster OS 7 (TOS 7) NAS systems by **OutkastM**.

---

## Overview & Key Features

- **Automated YouTube Media Manager:** Subscribe to YouTube channels and playlists (including Google Takeout imports) or queue one-off downloads with customizable quality, codec, subtitle, and SponsorBlock rules.
- **Media Server & Podcast Ready:** Organizes downloads cleanly for Plex, Jellyfin, Emby, and Kodi, and generates local podcast RSS feeds for audio/video playback in podcast apps.
- **Modern Material 3 AMOLED UI:** Responsive desktop and mobile web interface with live worker diagnostics, queue management, and Apprise notification support.
- **Built-In `yt-dlp`, `ffmpeg` & QuickJS-NG:** Bundles `yt-dlp`, `ffmpeg`, `ffprobe`, QuickJS-NG, and the `bgutil` PO-token provider plugin out of the box.

## First-Time Setup & Login

1. Open **TOS App Center** and install **Pinchflat-NGX** (`pinchflatngx-outkastm`).
2. Launch Pinchflat-NGX from the TOS 7 desktop or navigate to `http://NAS_IP:3285`.
3. **Authentication:** No default username or password is required on initial local launch. If exposing Pinchflat-NGX beyond your private LAN, enable Basic Authentication (`BASIC_AUTH_USERNAME` / `BASIC_AUTH_PASSWORD`) or OIDC single sign-on in the container environment / settings.
4. Add your first YouTube channel or playlist under **Sources**; downloaded media will be saved into the mounted `/downloads` directory.

## Port, Storage & Permissions

- **WebUI URL:** `http://NAS_IP:3285` (Host port `3285` -> Container port `8945`, HTTP)
- **Container Image:** `ghcr.io/thebadfella/pinchflat-ngx:2026.12.1` from **GitHub Container Registry (`ghcr.io`)** (multi-arch `linux/amd64` & `linux/arm64`)
- **Persistent Data Mounts:**
  - `/config` -> `/config:rw` (SQLite database, application config, cookies, and logs)
  - `/downloads` -> `/downloads:rw` (Downloaded YouTube videos, audio files, thumbnails, and metadata)
- **Container User:** Runs as unprivileged user `1000:1000` (`PUID=1000`, `PGID=1000`). Ensure the host `/config` and `/downloads` folders grant read/write permissions to UID/GID `1000:1000`.

---

# Privacy Policy & Open-Source License Notice

## Part 1: Privacy Policy

### 1. Package Maintainer & Build Disclaimer
This TOS 7 Docker Compose package (`pinchflatngx-outkastm`) is assembled and maintained by **OutkastM** (`https://tmnascommunity.eu`) using the official upstream multi-arch container image `ghcr.io/thebadfella/pinchflat-ngx:2026.12.1` published on **GitHub Container Registry (`ghcr.io`)** by **TheBadFella**. The maintainer does not modify the upstream container image, does not operate any backend servers for Pinchflat-NGX, and does not collect, receive, or have access to any user data.

### 2. Local Data Processing
Pinchflat-NGX runs locally on your TerraMaster NAS. All source subscriptions, download history, SQLite databases, optional cookies, and downloaded media files are stored strictly inside your local `/config` and `/downloads` directories.

### 3. Third-Party APIs & Network Data Flow

| Endpoint / Interface | Direction | Purpose | Required? |
| --- | --- | --- | --- |
| `http://NAS_IP:3285` (Container port `8945`, `/healthcheck`, WebUI) | Local LAN Inbound | Local web interface, podcast RSS feeds, and Docker health checks | Required (Local only) |
| YouTube (`youtube.com`, `googlevideo.com`, `ytimg.com`) via `yt-dlp` | Outbound HTTPS | Fetches channel/playlist metadata, thumbnails, subtitles, and media streams for configured sources | Required for downloading |
| SponsorBlock API (`sponsor.ajay.app`) | Outbound HTTPS | Optional removal/marking of sponsor segments when enabled per media profile | Optional (Opt-in) |
| User-configured Apprise Notification / OIDC / PO-Token Endpoints | Outbound | Only contacted if explicitly configured by the user | Optional (Opt-in) |

No advertising SDKs, third-party analytics, or maintainer telemetry are included.

### 4. Data Retention & Deletion
All databases, settings, and downloaded media remain solely on your NAS storage under `/config` and `/downloads`. You can delete sources/media inside Pinchflat-NGX at any time, or permanently erase all app data by uninstalling the package and removing its `DockerAppData` directories.

### 5. Security Measures
- Runs strictly as unprivileged non-root user `1000:1000` (enforced by both Docker `user: "1000:1000"` and Pinchflat-NGX's `startup_identity` verification) without `privileged` mode or `host` networking.
- Maintains an isolated `0700` private runtime directory for `yt-dlp` execution and temporary files.
- Configuration and downloaded media are separated across dedicated `/config` and `/downloads` mounts.

## Part 2: Upstream Open-Source Software License

Pinchflat-NGX is free and open-source software licensed under the **GNU Affero General Public License v3.0 (`AGPL-3.0`)**.

- **License Text:** <https://github.com/TheBadFella/Pinchflat-NGX/blob/master/LICENSE>
- **Source Code:** <https://github.com/TheBadFella/Pinchflat-NGX>

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Affero General Public License v3.0 for more details.

## Part 3: Contact & Support

- **Community Page & Downloads (OutkastM):** <https://tmnascommunity.eu/download/pinchflatngx-docker>
- **Upstream Project & Issue Tracker:** <https://github.com/TheBadFella/Pinchflat-NGX>

---

# 隐私政策与开源软件许可声明（中文版）

## 第一部分：隐私政策

### 1. 打包维护者与免责声明
本 TOS 7 Docker Compose 安装包（`pinchflatngx-outkastm`）由社区维护者 **OutkastM**（`https://tmnascommunity.eu`）基于上游作者 **TheBadFella** 发布于 **GitHub Container Registry（`ghcr.io`）** 的官方多架构镜像 `ghcr.io/thebadfella/pinchflat-ngx:2026.12.1` 打包维护。维护者未修改上游容器镜像，不运营任何后台服务器，也不会收集、接收或访问您的任何数据。

### 2. 本地数据处理
Pinchflat-NGX 完全运行在您的铁威马 TerraMaster NAS 本地环境中。所有订阅源配置、下载历史、SQLite 数据库、可选 Cookie 及已下载的音视频媒体均仅保存在您本地的 `/config` 和 `/downloads` 挂载目录中。

### 3. 第三方接口与网络数据流向

| 接口 / 地址 | 方向 | 用途 | 是否必需 |
| --- | --- | --- | --- |
| `http://NAS_IP:3285`（容器端口 `8945`，`/healthcheck`、WebUI） | 局域网本地入站 | 本地网页管理界面、播客 RSS 订阅源与容器健康检查 | 必需（仅本地） |
| YouTube（`youtube.com`、`googlevideo.com`、`ytimg.com`，通过 `yt-dlp`） | 出站 HTTPS | 获取已配置频道/播放列表的元数据、封面、字幕及媒体流 | 下载媒体时必需 |
| SponsorBlock API（`sponsor.ajay.app`） | 出站 HTTPS | 仅在媒体配置文件中启用跳过赞助片段时请求 | 可选（需手动开启） |
| 用户自行配置的 Apprise 通知 / OIDC / PO-Token 服务 | 出站 | 仅在用户主动启用并配置后才会连接 | 可选（需手动开启） |

本应用不包含任何广告 SDK、第三方统计分析或维护者遥测组件。

### 4. 数据保留与删除
所有配置、数据库及已下载媒体均完全保存在您 NAS 的 `/config` 与 `/downloads` 目录中。您可随时在应用内删除订阅源或媒体文件，或通过卸载应用并清理其 `DockerAppData` 目录来彻底删除全部数据。

### 5. 安全措施
- 容器严格以非 root 用户 `1000:1000` 运行（由 Docker `user: "1000:1000"` 及 Pinchflat-NGX 启动身份校验双重保障），不启用 `privileged` 特权模式，不使用 `host` 网络模式。
- 为 `yt-dlp` 运行时及临时文件创建 `0700` 权限隔离目录。
- 配置文件与下载媒体分别隔离于 `/config` 与 `/downloads` 挂载卷中。

## 第二部分：上游开源软件许可

Pinchflat-NGX 为自由开源软件，采用 **GNU Affero 通用公共许可证 v3.0（`AGPL-3.0`）** 发布。

- **完整许可证文本：** <https://github.com/TheBadFella/Pinchflat-NGX/blob/master/LICENSE>
- **上游源代码仓库：** <https://github.com/TheBadFella/Pinchflat-NGX>

本程序按“原样”发布，不附带任何明示或暗示的担保，详情请参阅 GNU Affero General Public License v3.0 协议条款。

## 第三部分：联系与支持

- **社区下载与支持页面（OutkastM）：** <https://tmnascommunity.eu/download/pinchflatngx-docker>
- **上游项目与问题反馈：** <https://github.com/TheBadFella/Pinchflat-NGX>
