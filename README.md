<div align="center">

# 🎬 MyVideo — 浏览器 × MPV 本地高清播放器联动套件

**一键将网页 HTML5 / HLS / MP4 / DASH 视频转发至本机 MPV 播放器**  
4K HDR 硬件解码 · 极简悬浮调色/音效面板 · 断点续播 · 选集联动 · 本地弹幕

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square&logo=windows)](#)
[![Browser](https://img.shields.io/badge/Browser-Edge%20%7C%20Chrome-10B981?style=flat-square&logo=microsoftedge)](#)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20Only-6366F1?style=flat-square)](https://shqi50612-ux.github.io/myvideo_mpv/PRIVACY_POLICY.html)
[![Sponsor](https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E8%B5%9E%E8%B5%8F%E6%94%AF%E6%8C%81-F59E0B?style=flat-square)](https://ifdian.net/a/yjy006)

</div>

---

## ✨ 核心特性

- **🚀 全网视频流一键拉起 MPV**：自动识别网页 HTML5 / HLS (`.m3u8`) / MP4 / DASH 及分离音视频轨，充分发挥显卡硬件解码性能，告别浏览器卡顿与高风扇噪音。
- **🎨 沉浸式右下角透明面板（不遮挡、不变暗）**：
  - **9 种画质色彩预设**：原画标准、臻彩视界、杜比影院、鲜艳通透、HDR 质感、动漫艳丽等，支持亮度/对比度/饱和度/伽马/锐化实时微调；
  - **6 种音效 EQ 预设**：原声直出、人声增强、影院低音、夜间平衡、清澈通透、现场环绕，支持 0%–150% 音量增益与音画同步延迟调节；
  - **弹幕实时样式控制**：顶部显示区域、字号、滚动速度、不透明度滑块实时生效。
- **⏩ 追剧体验拉满**：
  - 自动记录每部剧集的本地播放进度，下次打开秒续播；
  - 支持单剧记忆「跳过片头 / 跳过片尾」；
  - 播放器内直接切换上下集、打开分页选集面板。
- **🪶 按需启停，零后台负担**：通过浏览器 Native Messaging 按需自动唤醒 Go 原生桥接程序，关闭浏览器与 MPV 后自动退出，不驻留后台、不占内存。
- **🔒 100% 本地隐私安全**：所有通信仅限本机 `127.0.0.1` 回环，无广告、无埋点、不收集任何浏览记录或个人数据。查看完整 [隐私政策](https://shqi50612-ux.github.io/myvideo_mpv/PRIVACY_POLICY.html)。

---

## 📦 快速安装（两步即用）

1. **安装浏览器扩展**：点击前往 **[Microsoft Edge 扩展商店一键安装](https://microsoftedge.microsoft.com/addons/detail/kinejeamipogolilbmgnoigepngodaii)**。
2. **安装本机配套组件**：前往本仓库右侧 **[Releases](https://github.com/shqi50612-ux/myvideo_mpv/releases)** 下载最新版 `MyVideo_Setup_v1.2.0.exe` 并双击安装（内置 Go 原生桥接与精简版 MPV，自动完成注册，无需额外配置环境）。

安装完成后，打开任意视频网页点击扩展图标即可一键在 MPV 中播放。

---

## ⌨️ 常用快捷键

| 快捷键 | 功能说明 |
| :--- | :--- |
| `空格` / `左键点击` | 播放 / 暂停 |
| `双击画面` / `F` | 全屏 / 退出全屏（`Esc` 退出） |
| `←` / `→` | 快退 / 快进 5 秒 |
| `↑` / `↓` / `M` | 音量加减 / 静音 |
| `[` / `]` / `Backspace` | 减速 / 加速 / 恢复 1.0x |
| `Shift + N` / `Shift + P` | 下一集 / 上一集 |
| `V` / `Ctrl + D` | 开关弹幕 / 手动搜索在线弹幕 |
| `Shift + C` / `S` / `F1` | 色彩面板 / 截屏（含弹幕） / 快捷键说明 |

---

## 💬 问题反馈与支持作者

- **问题反馈 / 站点适配建议**：欢迎发送邮件至 **`3605658356@qq.com`**（反馈时如能附上问题网址与截图，可更快定位修复）。
- **赞赏支持作者**：如果 MyVideo 提升了你的观影体验，欢迎在 **[爱发电](https://ifdian.net/a/yjy006)** 请作者喝杯咖啡 ☕，你的支持是持续免费更新与维护的最大动力！

<p align="center">
  <a href="https://ifdian.net/a/yjy006">
    <img src="https://img.shields.io/badge/%E2%98%95%20%E5%9C%A8%E7%88%B1%E5%8F%91%E7%94%B5%E6%94%AF%E6%8C%81%20MyVideo%20%E6%8C%81%E7%BB%AD%E6%9B%B4%E6%96%B0-F59E0B?style=for-the-badge" alt="爱发电支持作者" />
  </a>
</p>
