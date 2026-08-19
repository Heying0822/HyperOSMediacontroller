
# HyperMediaControl (Multimedia Session Panel)

This is a non-root-based media session aggregation and control tool for Xiaomi 15 / HyperOS. It does not replace or modify the system UI.

## Implemented

- Sessions are distinguished by their actual `MediaSession.Token`, and multiple sessions from the same application will not be forcibly merged.

- Each card displays the source application icon, title, author/subtitle, progress, and current media output route.

- Each session can be played/paused independently; if the source application declares support, previous track, next track, and progress bar are displayed.

- Sessions that are currently playing or buffering are prioritized; sessions paused for more than 10 minutes are collapsed on the main screen and mirrored from the notification bar.

- Each session can be mirrored as an independent notification card; multiple sessions can be grouped into an expandable notification group.

- Provides a "Multimedia Control" quick settings tile for easy access to the full session list.

- Does not request network, storage, microphone, or accessibility permissions; data is processed only in memory.

## Building

APK Output: `app/build/outputs/apk/debug/app-debug.apk`.

## Xiaomi 15 / HyperOS Settings

1. Install and open the app.

2. Tap "Enable Notification Access" and allow "Multimedia Session Panel". This is the official authorization required to read other apps' public media sessions.

3. Allow the app to send notifications and enable "Show independent notification card for each media session".

4. Tap "Add Control Center Tile"; if HyperOS does not pop up the system add dialog box, manually add "Multimedia Control" in the Control Center editing page.

5. In the app details, set the power saving policy to "Unrestricted" and allow auto-start to prevent HyperOS from clearing the notification listening service.

Computers with ADB configured can also run this script:

```powershell

.\tools\grant-access.ps1

```

If HyperOS hides "Allow Restricted Settings," after connecting your phone and enabling USB debugging, you can directly double-click
`tools\grant-access.cmd`. The script will check the connection, install APKs as needed, grant notification access, and verify the results.

If Windows cannot recognize the phone at all, enable "Wireless Debugging" on your phone, then double-click
`tools\grant-access-wireless.cmd`, and follow the prompts to enter the pairing address, six-digit pairing code, and debugging address.

## Capability Boundaries

Third-party applications without Xiaomi platform signatures cannot directly modify the native media carousel of `com.android.systemui`, nor can they inject multiple source application icons into the status bar. This project provides a compatibility layer that does not require root access and remains relatively stable after system updates: independent notification cards + control center aggregated entry.

Android's public API only exposes the "currently expected output device for media use," not providing ordinary applications with "the actual route for each session of other UIDs." Therefore, under the same system output path, all cards display the same current media output device; independent routing for each application requires Xiaomi to implement it natively in SystemUI/AudioPolicy, or use a root/SystemUI module.

The player must correctly publish Android MediaSession. Some web pages, mini-programs, or older players only output audio without publishing sessions; these sources cannot be reliably identified or controlled by third parties.


# （多媒体会话面板）

这是面向小米 15 / HyperOS 的无 root 媒体会话聚合控制工具。它不会替换或修改系统 SystemUI

## 已实现

- 按真实 `MediaSession.Token` 区分会话，同一应用的多个会话也不会被强行合并。
- 每张卡片显示来源应用图标、标题、作者/副标题、进度和当前媒体输出路由。
- 每个会话可独立播放/暂停；来源应用声明支持时显示上一首、下一首和拖动进度。
- 正在播放和缓冲中的会话优先；暂停超过 10 分钟的会话在主界面折叠、从通知栏镜像中收起。
- 可把每个会话镜像成独立通知卡片；多个会话组成可展开的通知组。
- 提供“多媒体控制”快捷设置磁贴，一点进入全部会话列表。
- 不申请联网、存储、麦克风或无障碍权限；数据只在内存中处理。

## 构建

APK 输出：`app/build/outputs/apk/debug/app-debug.apk`。

## 小米 15 / HyperOS 设置

1. 安装并打开应用。
2. 点“打开通知使用权”，允许“多媒体会话面板”。这是读取其他应用公开媒体会话所必需的官方授权。
3. 允许应用发送通知，开启“为每个媒体会话显示独立通知卡片”。
4. 点“添加控制中心磁贴”；若 HyperOS 没弹出系统添加对话框，在控制中心编辑页手动加入“多媒体控制”。
5. 在应用详情中把省电策略设为“不限制”，并允许自启动，避免 HyperOS 清理通知监听服务。

已配置 ADB 的电脑也可以运行：

```powershell
.\tools\grant-access.ps1
```

如果 HyperOS 隐藏了“允许受限设置”，连接手机并允许 USB 调试后，也可以直接双击
`tools\grant-access.cmd`。脚本会检查连接、按需安装 APK、授予通知使用权并验证结果。
如果 Windows 完全识别不到手机，可在手机开启“无线调试”，然后双击
`tools\grant-access-wireless.cmd`，按提示输入配对地址、六位配对码和调试地址。

## 能力边界

第三方应用没有小米平台签名，不能直接改写 `com.android.systemui` 的原生媒体轮播，也不能给状态栏注入多个来源应用图标。本项目提供的是无需 root、系统更新后仍较稳的兼容层：独立通知卡片 + 控制中心聚合入口。

Android 公共 API 只公开“媒体用途当前预计走向的输出设备”，没有给普通应用提供“其他 UID 的每个会话实际路由”。因此同一系统输出路径下，各卡片显示相同的当前媒体输出设备；分应用独立路由需要小米在 SystemUI/AudioPolicy 中原生实现，或使用 root/SystemUI 模块。

播放器必须正确发布 Android MediaSession。某些网页、小程序或老播放器只输出音频而不发布会话，这类来源无法被第三方可靠识别或控制。

