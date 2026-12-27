# 星月夜 · 名画集 5.0

适用于 Windows 11 x64 的独立背景伴侣。双击 **StarryNight.exe**，打开 ChatGPT 桌面端，画作就会跟随窗口。先启动哪一个都可以。无需安装、登录或管理员权限。

## 5.0 版使用方法

- 在「更多设置 → 选择本地背景图片…」中导入 PNG、JPEG、BMP 或 TIFF。程序在本机保存一份副本，之后可用「使用上次自选背景」切回来。
- 在「更多设置 → 开机自启动」勾选或取消。默认关闭，开启后在当前 Windows 用户下次登录时收至托盘。请把 EXE 放到固定目录后再开启。
- 新版的 1.00× 对应 4.0 版的 2.00×。0 仍为静止。
- 手动换画时，旧画淡出，中央光环勾出 ChatGPT 标志，随后新画淡入。过渡约 1.6 秒，启动时直接显示上次的背景。

## 自动深色

开关在面板右上方，默认开启。启用背景时会尝试把兼容的 ChatGPT Windows 客户端设为深色。关闭「自动深色」、关闭背景、调到完全透明或正常退出时，尝试恢复原先的浅色或跟随系统模式。原本是深色时不改配置。若你中途手动换成其他模式，退出时会保留你的选择。

仅支持使用 `%USERPROFILE%\.codex\config.toml` 中 `[desktop]` 下 `appearanceTheme` 的客户端。修改前后都会解析配置，检查其他选项保持一致。恢复标记只记录原颜色模式或缺省状态，存放在 `%LOCALAPPDATA%\StarryNightChat\theme-restore.txt`。异常退出后可重新打开程序再正常退出。若系统未实时应用更改，请重新打开 ChatGPT。如果显示「深色未同步」，可在 ChatGPT 的「设置 → 外观 → 颜色模式」手动选择深色。

## 阅读模式

默认采用「阅读」预设。正文区域的画面更淡，细碎笔触也会柔化，两侧保留更多色彩。窗口较窄时，淡化区域会扩大。若仍觉得花，可以将透明度往右调到 75% 或更高。只想暂停动态，就把流动速度拉到最左侧。

从旧版升级时会保留所选作品、背景开关和文字保护状态，第一次启动会把过浓的设置调为阅读档，之前更淡、更慢的设置会保留。之后按个人偏好设置的数值会正常保存。

## 选择名画

点击画面下方的缩略图即可更换。将鼠标停在缩略图上能看到画名。面板获得焦点时可以依次按数字键 1–9、0、减号选择对应画作，或在选中缩略图后按左右方向键切换。收起面板后，右键点击系统托盘中的月亮图标也能直接换画。选择会自动保存，换画时沿用当前亮度、透明度、速度和文字保护设置。

| 按键 | 作品与原图来源 | 画家 | 动效 |
| --- | --- | --- | --- |
| 1 | [星月夜](https://commons.wikimedia.org/wiki/File:Van_Gogh_-_Starry_Night_-_Google_Art_Project.jpg) | 梵高 | 云涡流转，星月明灭 |
| 2 | [向日葵](https://commons.wikimedia.org/wiki/File:Vincent_van_Gogh_-_Sunflowers_%281888,_National_Gallery_London%29.jpg) | 梵高 | 花束轻摆，暖光缓慢移动 |
| 3 | [杏花](https://commons.wikimedia.org/wiki/File:Vincent_van_Gogh_-_Almond_blossom_-_Google_Art_Project.jpg) | 梵高 | 细枝摇曳，花瓣飘落 |
| 4 | [睡莲](https://commons.wikimedia.org/wiki/File:Claude_Monet_-_Water_Lilies_-_1933.1157_-_Art_Institute_of_Chicago.jpg) | 莫奈 | 水波向外散开，倒影浮动 |
| 5 | [日出·印象](https://commons.wikimedia.org/wiki/File:Monet_-_Impression,_Sunrise.jpg) | 莫奈 | 日光和橙红色倒影随水波闪动 |
| 6 | [神奈川冲浪里](https://commons.wikimedia.org/wiki/File:Katsushika_Hokusai_-_The_Great_Wave_off_the_Coast_of_Kanagawa.jpg) | 葛饰北斋 | 浪峰起伏，浪花飞溅 |
| 7 | [罂粟花田](https://commons.wikimedia.org/wiki/File:Claude_Monet_-_Poppy_Field_-_Google_Art_Project.jpg) | 莫奈 | 花田轻摇，阳光掠过草坡 |
| 8 | [战舰无畏号](https://commons.wikimedia.org/wiki/File:Turner%2C_J._M._W._-_The_Fighting_T%C3%A9m%C3%A9raire_tugged_to_her_last_Berth_to_be_broken.jpg) | 特纳 | 暮色渐变，夕阳倒影闪动 |
| 9 | [代尔夫特风景](https://commons.wikimedia.org/wiki/File:View_of_Delft%2C_by_Johannes_Vermeer.jpg) | 维米尔 | 云层缓慢漂移，河面泛起微波 |
| 0 | [凯风快晴（赤富士）](https://commons.wikimedia.org/wiki/File:Red_Fuji_southern_wind_clear_morning.jpg) | 葛饰北斋 | 云带横移，山色随晨光变化 |
| − | [大碗岛的星期日下午](https://commons.wikimedia.org/wiki/File:Georges_Seurat_-_A_Sunday_on_La_Grande_Jatte_--_1884_-_Google_Art_Project.jpg) | 修拉 | 树影与水面光点明灭 |

## 调到你喜欢的效果

「阅读」最淡，「标准」稍浓，「鲜明」保留更多画作细节。三个预设都可以继续微调。

| 控件 | 用法 |
| --- | --- |
| 亮度 | 0% 至 160%。100% 对应画作原有亮度，向左变暗，向右变亮。 |
| 透明度 | 0% 时背景最明显，100% 时完全隐藏。中央阅读区会额外淡化，避免盖住文字。 |
| 流动速度 | 0 到 2 倍。最左端显示静止原画。阅读预设为 0.45 倍。 |
| 启用背景 | 随时开关，不影响另三个数值。 |
| 文字保护 | 可选。按窗口底色减少文字、按钮和图片上方的覆盖。需要本机处理窗口画面，详情见下文。 |
| 恢复默认 | 回到亮度 84%、透明度 65%、速度 0.45 倍，并关闭文字保护。所选画作保持不变。 |

面板上方是画作预览，实际效果会随 ChatGPT 的主题、窗口比例和内容变化。可拖动面板上方空白位置移动面板。按 Tab 选择控件，方向键微调，按住 Shift 可加大步长。Home 和 End 跳到两端。

## 日常使用

- 点「收至托盘」、右上角的减号按钮或按 Esc 可隐藏面板，背景继续工作。单击系统托盘里的蓝底月亮图标，或再次双击程序，即可调出面板。
- 点「退出」、右上角 × 或托盘右键菜单中的「退出星月夜」，背景立即消失。程序不修改 ChatGPT 安装文件或 Windows 壁纸，也不设置开机启动。
- 当 ChatGPT 最小化或关闭时，画布自动隐藏。再次打开 ChatGPT 后，只要本程序还在运行，就会重新跟随。切换到其他应用时，画面暂停流动以节省资源。
- 设置自动保存到 `%LOCALAPPDATA%\StarryNightChat\settings.ini`。移除程序时先退出，再删除 EXE 即可。如需清除偏好，可一并删除这个设置文件。

## 兼容性与隐私

在 [ChatGPT 桌面端设置说明](https://learn.chatgpt.com/docs/app/settings) 中可以看到主题、背景色和字体选项。本程序使用独立的 Windows 透明窗口实现动态画面，未使用官方内置主题接口。只跟随一个匹配的桌面端窗口，不作用于浏览器标签页。直接在 ChatGPT 中点击、输入、复制和滚动即可。只截取 ChatGPT 单个窗口的截图或共享画面时，独立背景可能不会一同出现。

默认模式不采集聊天画面。背景会轻微覆盖界面里的文字、图片与控件。需要查看图片原色时，可随时关闭「启用背景」。

「文字保护」默认关闭。确认开启后，程序通过 Windows 的单窗口捕获功能在本机图形管线中估计底色，尽量避开非背景像素。不识别文字，不录制音频，不保存或上传画面，不向网络发送数据。系统可能显示[彩色窗口边框](https://learn.microsoft.com/en-us/uwp/api/windows.graphics.capture.graphicscapturesession.isborderrequired?view=winrt-22621)。设置会记住你的选择。关闭此功能、隐藏背景、最小化 ChatGPT 或退出程序都会停止捕获。快速滚动、复杂图片或特殊主题可能使局部遮罩稍有延迟或不精确。

如果面板显示「等待 ChatGPT」，请确认打开的是 Windows 桌面端，且主窗口没有缩得过小。如果没有看到背景，先点「恢复默认」，再还原 ChatGPT 主窗口。若图形驱动或系统策略不允许文字保护，可关闭这项功能继续使用。

## 画作与动态

文森特·梵高，《星月夜》，1889 年 6 月，圣雷米。依据 [纽约现代艺术博物馆馆藏说明](https://www.moma.org/collection/works/79802) 与 [Wikimedia Commons 公版扫描图](https://commons.wikimedia.org/wiki/File:Van_Gogh_-_Starry_Night_-_Google_Art_Project.jpg) 制作。内嵌图像来自 Google Art Project 的 3840 × 3041 版本。程序沿原画的云带和涡旋移动笔触，让星月光晕缓慢明灭，保留柏树、教堂和村庄的静止轮廓。所有画作均取自 Wikimedia Commons 公版扫描图，已内嵌，无需联网。《向日葵》为竖幅，宽屏两侧用原作的色彩与纹理延展。其余画作会根据窗口比例裁切部分边缘。

独立开发的非官方工具。动态预览中的对话为示例文字，未使用真实聊天记录。

