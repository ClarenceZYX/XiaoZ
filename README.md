# 小Z · Xiao Z

**用双手和声音操作 Windows，少在键盘、鼠标和播放器之间切换。**  
Control Windows with your hands and voice. Move the pointer, dictate text and control media with local AI.

[下载 1.1.0 · Download](https://github.com/ClarenceZYX/XiaoZ/releases/tag/v1.1.0)　·　[English](#english)　·　[反馈问题 · Report a problem](https://github.com/ClarenceZYX/XiaoZ/issues)

## 试试这三个动作

| 想做什么 | 怎样做 |
| --- | --- |
| 隔空移动鼠标 | 把拇指和食指放到鼻嘴前，像拿一颗小球那样留出空隙。唤醒后移动掌根。轻碰食指是单击，捏住移动是拖动。 |
| 连续输入文字 | 先单击可编辑的输入框。唤醒后握侧拳，掌心朝自己，等麦克风圆环亮满再说话。保持姿势继续说，松手结束。 |
| 翻阅长网页 | 掌心朝屏幕，张手后握拳。手腕上转或下转开始滚动，回正暂停，张开手结束。 |

也可以直接说“打开浏览器”“鼠标速度再快一点”或“十分钟后提醒我保存文档”。小Z支持中英文界面，桌面指令目前以中文为主。语音识别、手势识别和语音合成在本机运行。网站搜索、联网问答等操作需要网络。

## 下载与启动

**Windows 10 1809 及以上 x64 或 Windows 11 x64**。建议 16 GB 以上内存。首次学习必须有摄像头，语音功能需要麦克风。全套模型已包含在内，无需配置 API 密钥。

1. 下载全部五个分卷 [001](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/XiaoZ-1.1.0-Windows-x64.zip.001) · [002](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/XiaoZ-1.1.0-Windows-x64.zip.002) · [003](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/XiaoZ-1.1.0-Windows-x64.zip.003) · [004](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/XiaoZ-1.1.0-Windows-x64.zip.004) · [005](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/XiaoZ-1.1.0-Windows-x64.zip.005) 和 [合并工具](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/Join-XiaoZ-1.1.0.cmd)，保留原名，放在同一文件夹。GitHub 自动生成的 **Source code** 压缩包只含仓库文档。
2. 双击 `Join-XiaoZ-1.1.0.cmd`。工具会在本机合并和校验五个文件，保留原分卷。提示校验通过后，将生成的 ZIP **全部解压**。从下载到解压建议预留 32 GB 可用空间，使用 NTFS 或 exFAT。
3. 双击 `小Z.exe`，保持 `核心程序` 文件夹在旁边。缺少 .NET Framework 4.8 或 WebView2 时，启动器会调用微软引导程序联网补装。Windows 可能要求确认或重启。
4. 从欢迎页开始七步基础手势学习。完成后，左击悬浮图标输入指令，右击进入设置。需要语音时，在「语音控制 → 个人唤醒词」设置短语并录三次。

如果已经拿到完整 ZIP，直接从解压开始。解压后的程序约 9.6 GB。随包的 `使用说明.html` 可离线查看。[SHA-256 校验清单](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/SHA256SUMS.txt)

## 认错手势时

在唤醒状态下立即说“手势纠正”，拖动时间条找到出错的那一刻，选择真正想做的动作并确认。比如摸下巴误触发了鼠标，就选“无操作”。如果没赶上，打开「设置 → 手势控制 → 手势纠正 → 录入纠正」重新做一次。

按 **Esc 或 F8** 可停止手势控制。初次使用建议先在练习区试用。普通录入不保存视频，确认纠正会在本机加密保存约 4 秒的动作画面。不要公开上传用过的程序目录、练习录像、诊断包或个人档案。反馈问题时，先写 Windows 版本、操作步骤、预期结果和实际结果。

## English

**Xiao Z 1.1.0** is a portable desktop assistant for Windows. Speech recognition, hand tracking and voice synthesis run locally. Web searches and optional online answers use the network. The UI supports Chinese and English. Most desktop voice commands currently work best in Mandarin.

### Get started

- **Requirements** — Windows 10 version 1809 or later (x64), or Windows 11 (x64). A camera is required for initial setup. Voice features need a microphone. We recommend 16 GB of RAM and 32 GB of free space while joining and extracting the files.
- **Download** — Save all five parts [001](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/XiaoZ-1.1.0-Windows-x64.zip.001) · [002](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/XiaoZ-1.1.0-Windows-x64.zip.002) · [003](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/XiaoZ-1.1.0-Windows-x64.zip.003) · [004](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/XiaoZ-1.1.0-Windows-x64.zip.004) · [005](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/XiaoZ-1.1.0-Windows-x64.zip.005) and [the join tool](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/Join-XiaoZ-1.1.0.cmd) in one folder. Keep the original filenames. The GitHub **Source code** archives contain documentation only.
- **Verify and extract** — Run `Join-XiaoZ-1.1.0.cmd` to verify each part and build the ZIP. Extract the complete ZIP to a writable NTFS or exFAT drive. If you already have the full ZIP, skip the join step. [SHA-256 checksums](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.0/SHA256SUMS.txt)
- **Launch** — Double-click `小Z.exe` next to the `核心程序` folder. The launcher checks for .NET Framework 4.8 and WebView2. If required, it runs Microsoft’s online installers. You may need to approve a prompt or restart Windows.
- **Calibrate** — Complete the seven basic hand exercises. Left-click the floating icon to type, or right-click for settings. To enable voice control, choose a wake phrase and record it three times. Models are included. No API key is needed.

### Try it

Hold an imaginary ball between your thumb and index finger near your nose and mouth. Keep a gap until you hear the wake sound. Move your wrist to aim, tap your fingertips to click, or pinch and hold to drag. For scrolling, close an open hand into a fist and tilt your wrist. Return to neutral to pause.

To dictate, click an editable text field, wake Xiao Z and hold a sideways fist with your palm facing you. Speak when the microphone ring fills. Open your hand to finish. Press **Esc or F8** to stop gesture control.

If Xiao Z mistakes a casual movement for a command, open gesture correction in settings, record the movement again and label it **No action**. Confirming a correction saves an encrypted clip of about four seconds locally. Keep practice recordings, diagnostic bundles and personal profiles out of public issues. Include your Windows version, steps to reproduce, expected behavior and actual behavior instead.

---

此仓库提供 Windows 免安装版和使用文档。第三方声明保留在程序内。  
This repository distributes the portable Windows build and documentation. Third-party notices are included in the application folder.

