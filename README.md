# 小Z · Xiao Z

我做小Z，最开始就是想在离电脑远一点的时候，也能翻网页、暂停视频、调音量。后来又加了手势鼠标和听写。现在看长文章，握拳往上一拖，就能接着往下读。想记两句，点一下输入框，把拳头侧过来就能说。

[下载 1.1.4](https://github.com/ClarenceZYX/XiaoZ/releases/tag/v1.1.4)　·　[English](#english)　·　[反馈问题](https://github.com/ClarenceZYX/XiaoZ/issues)

## 已经在用小Z了？

如果你用的是 **1.1.0 至 1.1.3 免安装版**，只下这个 [更新包，约 4.75 MB](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Update.zip) 就够了。右击小Z图标，选择「退出程序」。把压缩包里的内容解压到原来放 `小Z.exe` 的文件夹，遇到同名文件选替换。原来的手势和唤醒词可以接着用。

## 第一次用

准备一台带摄像头的 Windows 电脑。想用听写，再准备一个麦克风。支持 Windows 10 1809 及以上的 64 位系统和 Windows 11 x64，建议有 16 GB 内存。

1. 下载五个分卷 [001](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Windows-x64.zip.001) · [002](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Windows-x64.zip.002) · [003](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Windows-x64.zip.003) · [004](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Windows-x64.zip.004) · [005](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Windows-x64.zip.005) 和 [合并工具](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/Join-XiaoZ-1.1.4.cmd)。六个文件放在同一个文件夹，保留原名。建议用 NTFS 或 exFAT 磁盘，留出 32 GB 空间。
2. 双击 `Join-XiaoZ-1.1.4.cmd`。看到校验通过后，把生成的 ZIP 全部解压。解压后约 9.6 GB，模型已经在里面了。GitHub 自动生成的 **Source code** 里只有说明文档。
3. 双击 `小Z.exe`，别把它和旁边的 `核心程序` 文件夹分开。如果电脑缺少 .NET Framework 4.8 或 WebView2，启动器会联网调用微软的安装程序，Windows 可能会请你确认或重启。
4. 跟着画面做完基础手势。以后左击桌面上的小Z可以打字，右击打开设置。想用自己的唤醒词，在「语音控制」里输入短语，跟着读三遍。

手上已经有完整 ZIP 的话，直接全部解压就好。[查看文件校验值](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/SHA256SUMS.txt)

## 先试试这几个动作

**移动鼠标**　把手举到鼻子和嘴巴前面，想象拇指和食指之间捏着一颗小球。先别让指尖碰上。唤醒后移动手，轻碰一下就是单击，捏住再移动就是拖动。按 **Esc 或 F8** 可以停下来。

**拖动页面**　先把鼠标放到表格、PDF 或网页里。唤醒后，掌心朝屏幕，张开再握拳，就像抓住一张纸。拳头往上移，能看到下面的内容。往左移，能看到右边的列。左右手都行，也可以斜着拖。张手就松开。页面本身得有横向滚动空间才能左右移。

**放大和缩小**　重新握拳，掌根尽量留在原处。手腕往上仰放大，往下压缩小，回正就停。这个动作适用于支持 Ctrl 加滚轮缩放的窗口。想单独练一下，可以去「手势控制 → 进阶学习 → 只学平移和缩放」。

**只改选中的字**　先结束听写，在输入框里选中一段文字。唤醒小Z，说「把里面的男他都换成女她」，选区里的“他”就会换成“她”。说「把数字零改成三点水加零」，可以把 0 换成 澪。网页里请先选一段纯文字，部分编辑器不提供选区信息。

**听写**　打开摄像头和麦克风，唤醒小Z。点一下输入框，握拳让掌心朝自己。等屏幕上方的麦克风圆环亮满再开口。想停下来想一想就继续握着，说完再松手。在 WPS 表格里要先双击单元格，看到格子里有光标在闪才行。

**纠正误触**　比如你只是托了下腮，小Z却开始移动鼠标。趁它还醒着，说「手势纠正」，找到刚才那一刻，选「无操作」。错过了也可以去「手势控制 → 手势纠正」重新做一遍。更多例子在随包的 `使用说明.html` 里。

语音识别、手势识别和语音合成都在电脑上运行。搜索网页、联网问答需要网络。界面可选中文或英文，语音指令目前以中文为主。

普通手势学习不保存录像。确认纠正时，小Z会在本机加密保存约四秒的画面。反馈问题时，说说你用的系统、软件和当时做了什么就好。别把用过的程序目录、个人档案或练习录像公开发上来。

## English

I started building Xiao Z so I could scroll through a page or turn down a video without reaching for the mouse. You can also use it to move the pointer and dictate text. The interface is available in English and Chinese. Most voice commands work best in Mandarin.

### Updating from a portable build (1.1.0–1.1.3)

[Download the 4.75 MB update](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Update.zip). Quit Xiao Z from its icon menu, then extract the contents into the folder that already contains `小Z.exe`. Replace files when prompted. You can keep your existing gestures and wake phrase.

### First time here?

You'll need a camera for setup and a microphone for voice input. Use Windows 10 version 1809 or later (x64) or Windows 11 (x64). I recommend 16 GB of RAM and 32 GB of free space on an NTFS or exFAT drive.

1. Save all five parts [001](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Windows-x64.zip.001) · [002](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Windows-x64.zip.002) · [003](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Windows-x64.zip.003) · [004](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Windows-x64.zip.004) · [005](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/XiaoZ-1.1.4-Windows-x64.zip.005) and [the join tool](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/Join-XiaoZ-1.1.4.cmd) in the same folder. Keep their original names. The **Source code** downloads on GitHub contain only documentation.
2. Run `Join-XiaoZ-1.1.4.cmd`. Once the checks pass, extract the entire ZIP. If you already have the complete ZIP, go straight to extraction. The app and models take up about 9.6 GB. [Checksums](https://github.com/ClarenceZYX/XiaoZ/releases/download/v1.1.4/SHA256SUMS.txt)
3. Open `小Z.exe` beside the `核心程序` folder. If .NET Framework 4.8 or WebView2 is missing, the launcher uses Microsoft's online installers. Windows may ask you to confirm or restart.
4. Follow the hand setup on screen. Left-click the floating icon to type a command, or right-click for settings. To set a wake phrase, enter it in voice settings and say it three times.

### A few things to try

- **Move the pointer.** Hold your thumb and index finger near your nose and mouth, as if you were holding a marble. Leave a gap. Once Xiao Z wakes up, move your hand, tap your fingertips together to click, or pinch and move to drag. Press **Esc or F8** to stop.
- **Pan.** Place the pointer over a document, spreadsheet or web page. Wake Xiao Z, face your palm toward the screen and make a fist. Move your fist as if you were dragging a sheet of paper. Drag up to see the next paragraph or left to see columns farther right. Either hand works. Open it to let go. Horizontal movement requires content wider than the window.
- **Zoom.** Make a fresh fist and keep the heel of your hand still. Tilt up to zoom in, down to zoom out, and return to neutral to stop. This works in apps that support Ctrl + mouse wheel.
- **Edit selected text.** End dictation and highlight text in an editable field. Wake Xiao Z and say “把里面的男他都换成女她” to replace 他 with 她 in the selection. Try “把数字零改成三点水加零” to replace 0 with 澪. Select a single passage of plain text on web pages. Some editors do not expose their selection.
- **Dictate.** With the camera and microphone on, wake Xiao Z and click a text field. Make a fist with your palm facing you. Speak once the microphone ring fills. Keep your fist closed during pauses and open your hand when you're done. In WPS Spreadsheets, double-click a cell first and look for a blinking caret.
- **Correct a gesture.** If resting your chin on your hand moves the pointer, open gesture correction in settings, repeat the movement and choose **No action**.

Hand tracking, speech recognition and speech synthesis run locally. Web searches and online answers use the internet. Regular setup doesn't save video. Confirming a correction saves an encrypted clip of about four seconds on your PC. When reporting a problem, describe the steps you took and leave personal profiles, recordings and diagnostic bundles out of public issues.
