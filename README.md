# 星月夜 · ChatGPT 桌面版名画动态背景

**通过插件市场安装（Windows 11 x64）**　在「添加插件市场」粘贴 https://github.com/shizhiweiPro/chatgpt-art-background ，其余字段留空。添加后安装「星月夜 · ChatGPT 名画背景」，再说「打开星月夜背景」。程序随插件一起下载。也可使用下方独立 EXE。

**[直接下载 EXE](https://github.com/shizhiweiPro/chatgpt-art-background/releases/latest/download/StarryNight.exe)** · **[免费下载 Windows 11 x64 便携版](https://github.com/shizhiweiPro/chatgpt-art-background/releases/latest/download/StarryNight-Windows-x64.zip)** · [8 秒换画预览](https://github.com/shizhiweiPro/chatgpt-art-background/releases/latest/download/Preview.mp4) · [English](#english)

给 ChatGPT 聊天窗口换上梵高的星空背景，让《星月夜》里的星光缓缓流动。想要更淡的底色，可以切换到莫奈《睡莲》，再点「阅读」淡化文字背后的画面。

**Starry Night** brings 11 animated art backgrounds to the ChatGPT desktop app on Windows. Choose a painting, adjust its opacity or pause the motion for a still wallpaper.

![ChatGPT 深色模式下的名画背景和阅读调节面板，使用模拟对话](preview.png)

## 怎么给 ChatGPT 换背景？

1. [下载 ZIP](https://github.com/shizhiweiPro/chatgpt-art-background/releases/latest/download/StarryNight-Windows-x64.zip)，解压后双击 **StarryNight.exe**。无需安装或管理员权限。
2. 打开 Windows 版 ChatGPT，在星月夜面板里点选画作。背景会跟随聊天窗口移动。
3. 点击「收至托盘」保留背景。单击托盘里的月亮图标可以再次调节，点「退出」关闭程序。

> 请下载 **StarryNight-Windows-x64.zip**。GitHub 的 Code → Download ZIP 和 Source code 压缩包不含程序。发布版未签名，可在[版本页](https://github.com/shizhiweiPro/chatgpt-art-background/releases/latest)核对 SHA-256。

## 5.0 版使用方法

- 在「更多设置 → 选择本地背景图片…」中导入 PNG、JPEG、BMP 或 TIFF。程序在本机保存一份副本，之后可用「使用上次自选背景」切回来。
- 在「更多设置 → 开机自启动」勾选或取消。默认关闭，开启后在当前 Windows 用户下次登录时收至托盘。请把 EXE 放到固定目录后再开启。
- 新版的 1.00× 对应 4.0 版的 2.00×。0 仍为静止。
- 手动换画时，旧画淡出，中央光环勾出 ChatGPT 标志，随后新画淡入。过渡约 1.6 秒，启动时直接显示上次的背景。

## 11 幅名画可选

| 画家 | 作品 |
| --- | --- |
| 梵高 · Vincent van Gogh | 《星月夜》《向日葵》《杏花》 |
| 莫奈 · Claude Monet | 《睡莲》《日出·印象》《罂粟花田》 |
| 葛饰北斋 · Hokusai | 《神奈川冲浪里》《凯风快晴》 |
| 特纳 · J. M. W. Turner | 《战舰无畏号》 |
| 维米尔 · Johannes Vermeer | 《代尔夫特风景》 |
| 修拉 · Georges Seurat | 《大碗岛的星期日下午》 |

## 怎么让聊天文字更清楚？

- **画面太抢眼**时，点「阅读」淡化正文区域，或提高透明度、降低亮度。
- **想用静态壁纸**时，把速度调到 0。画作会保留，动画会停止。
- **想快速换画**时，在面板按数字键 1–9、0 或减号，也可以用托盘菜单切换。

## 自动深色与隐私

- 「自动深色」默认打开。兼容使用 `%USERPROFILE%\.codex\config.toml` 中 `[desktop].appearanceTheme` 的 Windows 客户端。启用时尝试设为深色。关闭开关、隐藏背景或正常退出时尝试恢复原模式。手动改为其他模式会保留。异常中断后可重新启动再正常退出。
- 仅调整本机客户端偏好，不改变 Windows 主题。客户端未实时刷新时，请重新打开 ChatGPT。若提示未同步，请在 [ChatGPT 外观设置](https://help.openai.com/en/articles/11958281-updating-your-visual-experience-on-chatgpt) 中手动选深色。
- 默认不捕获聊天画面。「文字保护」需确认后才会用 Windows 单窗口捕获在本机区分文字和底色。系统可能显示彩色边框。画面不会记录或上传。
- 独立鼠标穿透窗口。适用于 Windows 11 x64 的 ChatGPT 桌面客户端，不支持浏览器、手机或 macOS。无账号登录、广告或联网下载要求。非 OpenAI 官方产品。

[使用说明与画作来源](GUIDE.md) · [第三方许可](NOTICE.txt) · [反馈问题或推荐画作](https://github.com/shizhiweiPro/chatgpt-art-background/issues)

## English

**[Download for Windows 11 x64](https://github.com/shizhiweiPro/chatgpt-art-background/releases/latest/download/StarryNight-Windows-x64.zip)** · [Watch the preview](https://github.com/shizhiweiPro/chatgpt-art-background/releases/latest/download/Preview.mp4) · [Releases and SHA-256 checksums](https://github.com/shizhiweiPro/chatgpt-art-background/releases/latest)

Use **更多设置** to import a local wallpaper or opt into launch at login. Changing wallpapers plays a 1.6-second light ring and ChatGPT logo transition. Version 5 runs at twice the previous animation speed.

Customize your ChatGPT desktop background with Van Gogh’s *The Starry Night* or *Sunflowers*, Monet’s *Water Lilies*, Hokusai’s *The Great Wave off Kanagawa* and seven more paintings.

Extract the ZIP, run **StarryNight.exe** and open ChatGPT. Select a painting in the Chinese control panel. Choose **阅读** for a softer background behind text, set **速度** to zero to pause motion, or click **收至托盘** to keep the background running in the system tray.

**自动深色** enables automatic dark mode by default on compatible clients. On normal exit the app tries to restore the previous theme. Restart ChatGPT if the change does not appear immediately. Optional text protection processes the ChatGPT window locally, without saving or uploading chat images.

This free, unsigned Windows app is independent of OpenAI. It supports the desktop app only. The browser, macOS and mobile apps are unsupported. Download the executable from Releases. GitHub’s source archives do not include the program.
