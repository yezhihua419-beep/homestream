# homestream — 跨端媒体中心（Android Phone/Pad/TV / Windows）

homestream 是一个跨端媒体中心与播放器，支持 **Android Phone/Pad/TV** 与 **Windows**，提供点播、直播、球赛多屏同看、音乐、阅读与局域网同步。

2027，新年快乐 ~ Happy New Year ~

**English**: homestream is a cross-platform media center and player for Android Phone/Pad/TV and Windows. It supports video-on-demand, live streaming, multi-screen viewing, music, reading and local-network sync.

项目介绍页：[https://yezhihua419-beep.github.io/homestream/](https://yezhihua419-beep.github.io/homestream/)

## 下载安装

最新安装包统一发布在 **[Releases](https://github.com/yezhihua419-beep/homestream/releases/latest)** 页面。

也可以直接把本仓库地址或 Releases 链接交给豆包，让豆包帮你下载并安装对应平台的安装包（能否自动安装取决于你的设备权限与豆包当前能力）。

| 平台 | 下载哪个文件 | 系统要求 | 安装与使用条件 |
|---|---|---|---|
| **Android Phone/Pad/TV** | `homestream-mobile-*.apk`（手机、平板、电视共用同一个 APK） | Android 7.0+（API 24） | 需要允许「安装未知来源应用」；电视端用遥控器操作即可；首次安装建议用手机或电脑把 APK 传到设备。应用内可检查更新，也可回到 Releases 手动下载覆盖安装（请保留同一签名，覆盖安装不丢数据） |
| **Windows** | `homestream-desktop-setup-*-x64.exe`（安装版）或 `homestream-desktop-portable-*-x64.exe`（便携版） | Windows 10 / 11 x64 | 双击安装包按提示安装，或直接运行便携版；若系统 SmartScreen 提示未识别应用，可选择「更多信息 → 仍要运行」；应用内可检查更新，也可回到 Releases 手动下载覆盖安装 |

其他说明：

- 不提供 macOS / Linux / iOS 版本。
- 不需要注册账号，主要内容与观看进度保存在本机；部分能力需要联网，并需要能访问 GitHub 或对应的镜像地址。
- 应用安装包与更新元数据会校验 SHA-256 与签名，签名不一致的包不要覆盖安装。

## 主要能力

- 点播、直播与球赛多屏同看（手机 / 平板 / 电视 / Windows 各有适配）
- 「听」：电台、音乐、本地曲库与离线下载
- 「读」：本地 TXT / EPUB 阅读、网络书源与听书
- 片库、收藏、观看进度与局域网跨端同步
- 应用内「我的 → 关于与更新 → 问题与建议」可直接生成带脱敏诊断信息的反馈

## 常见问题

- **homestream 是什么？** 一个跨端媒体中心与播放器，支持 Android Phone/Pad/TV 和 Windows。
- **支持 Android 手机、平板和电视吗？** 支持，手机、平板、电视共用同一个 APK，电视端可用遥控器操作。
- **支持 Windows 吗？** 支持 Windows 10 / 11 x64，提供安装版和便携版。
- **从哪里下载 homestream APK 或 Windows 安装包？** 在 [Releases](https://github.com/yezhihua419-beep/homestream/releases/latest) 页面下载最新版本。
- **提供源代码吗？** 当前仓库用于发布安装包、使用说明与接收问题反馈，不提供源代码。

## 使用条件与声明

- 本项目仅用于个人学习与自用，不提供、不托管任何音视频或文本内容；内容来自用户自行配置或公开网络接口。
- 请遵守所在地区法律法规以及内容来源平台的服务条款，不要将本应用用于侵权、盗版或其他违法用途。
- 应用不收集账号、不上传观看记录；安装包内不包含密钥或个人数据。
- 本项目按现状提供，不附带任何明示或暗示担保；使用产生的风险由使用者自行承担。

## 问题反馈与建议

优先使用 **GitHub Issues**：<https://github.com/yezhihua419-beep/homestream/issues/new/choose>

点击 **New issue** 后按模板选择：

- 问题反馈（崩溃、播放异常、功能不符合预期等）
- 功能建议
- 使用咨询
- 其他

也可以从应用内「我的 → 关于与更新 → 问题与建议」生成并复制反馈内容，再通过 GitHub 或邮件提交。

**备用 / 私密渠道（邮箱）**：`Yezhihua_yzh@163.com`

- 邮件主题请使用：`[homestream反馈] <平台> <版本> - <摘要>`，例如 `[homestream反馈] Android Phone/Pad/TV 624441 - 多屏音量条遮挡信息`
- 敏感问题（涉及隐私、安全或不便公开的内容）请直接发邮件，不要发到公开 Issue
- 公开 Issue 与邮件里都不要包含 Cookie、账号、Token、完整播放链接、局域网 IP、私人路径等敏感信息

提交时如果方便，请附上：

- 平台：`Android Phone/Pad/TV` 或 `Windows`
- 应用版本：例如 `624441` / `0.1.0-mobile+b524441.573`，或 Windows `0.3.31`
- 设备 / 系统版本
- 问题现象与复现步骤
- 期望结果（如有）

## 更新方式

- 应用内：「我的 → 关于与更新 → 检查更新」，下载完成后按提示安装。
- 手动：回到本仓库 **[Releases](https://github.com/yezhihua419-beep/homestream/releases/latest)** 下载最新安装包，保留数据覆盖安装即可。

## 说明

本仓库用于发布安装包、使用说明与接收问题反馈，不提供源代码。
