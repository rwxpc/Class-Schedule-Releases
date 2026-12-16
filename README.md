# 极简课表 · 公开发布仓

本仓库**只用于分发**「极简课表」Android APK 与版本信息，不含任何源码。

- 应用：极简课表（`cn.rwxpc.clschedule`），出品 任我行电脑工作室
- 源码仓：`rwxpc/Class-Schedule`（**私有**，开发、构建、自测均在那里）
- 发布仓：本仓（**公开**，唯一对外分发出口）
- 签名：`CN=TravelAA`，各版本可直接覆盖安装，数据不丢

## 下载

打开 [最新 Release](https://github.com/rwxpc/Class-Schedule-Releases/releases/latest)，下载附件
`clschedule-vX.Y-release.apk` 后在手机上点开安装（提示「未知来源」时允许即可）。

## 目录结构

| 路径 | 作用 |
|---|---|
| `README.md` | 本说明：双仓关系与下载方式 |
| `version.json` | 机器可读的最新版本信息（版本号、tag、下载地址、更新日志摘要） |
| `CHANGELOG.md` | 完整更新日志（同步自源码仓 `docs/release-notes.md`） |
| `Releases/vX.Y/` | GitHub 原生发行区（**不是 git 目录**）：每个 tag 挂一个 ASCII 名 APK 附件 |

> APK 以 Release 附件形式存放，不重复放进 git 工作树：仓库保持轻量，
> 且 `/releases/latest` 的 `tag_name` 与 `html_url` 天然指向同一处版本信息与下载入口。

## App 内检查更新

设置 → 关于 → 展开即自动检查：

1. `GET https://api.github.com/repos/rwxpc/Class-Schedule-Releases/releases/latest`（匿名、10 秒超时、404 自动重试一次）；
2. 取 `tag_name` 去掉 `v` 前缀，与本机 `core.js` 的 `APP_INFO.version` 比对；
3. 一致 → 「已是最新版」；不一致 → 「有新版本」，点击后经系统浏览器打开该 Release 的 `html_url`；
4. 失败 → 「检查更新失败，点击重试」，并区分「网络不通/超时」与「版本信息暂不可访问（接口返回错误）」。

`version.json` 与 `CHANGELOG.md` 是给人 / 第三方读的**同步镜像**，App 不依赖它们；
三者由源码仓的 `tools/publish_release.py` 在同一次发版中一起更新，保证一致。

## 发新版（在私有源码仓里操作）

1. 改 `www/js/core.js` 的 `APP_INFO.version`，在 `docs/release-notes.md` 顶部追加 `## vX.Y` 段；
2. 跑自测与打包流水线，产出 `输出APK/极简课表-vX.Y-release.apk`；
3. `python tools/publish_release.py` —— 创建/更新 Release、上传 APK、同步 `version.json` 与 `CHANGELOG.md`、匿名验证；
4. 提交并推送私有源码仓。
