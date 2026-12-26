# Changelog / 更新记录

## 1.1.3 — 2026-12-26

- Fixed icons that would not hide when an app without a visible icon reported an old position over the arrow. MenuTrim now uses the positions macOS actually draws.
- An icon whose position is unclear stays visible and is named in Settings, while the other icons left of the arrow still hide.
- 修复图标无法隐藏的问题：没有显示图标的应用上报的旧位置与箭头重叠时，会导致所有图标都不隐藏。现在改为以 macOS 实际显示的位置为准。
- 位置无法确认的图标保持显示，并在设置中列出应用名称，箭头左侧的其他图标照常隐藏。

## 1.1.2 — 2026-12-24

- Settings is organized into Menu Bar, Clock, Spacing, and About, with a setup guide and the list of hidden apps. Added Simplified Chinese and a new app icon.
- MenuTrim explains next to the arrow why icons could not be hidden. Automatic hiding waits while you use the menu bar or an open menu, and hiding retries when apps start or quit at the same moment.
- Added clock presets, single-character Chinese weekdays, and time zone search. The clock updates immediately after sleep or a time zone change.
- Reduced background work.
- 设置分为菜单栏、时钟、间距和关于四个标签页，提供使用说明和已隐藏应用列表。新增简体中文和新应用图标。
- 无法隐藏图标时，会在箭头旁说明原因。使用菜单栏或已打开的菜单时，自动隐藏会等待；隐藏过程中恰好有应用启动或退出时，会自动重试。
- 新增时钟预设样式、单字中文星期和时区搜索。睡眠唤醒或时区变化后，时钟立即更新。
- 降低后台开销。

## 1.0.3 — 2026-11-22

- Added a separate MenuTrim clock with customizable time, date, weekday, and time zone.
- The arrow and clock can be positioned independently. The macOS clock can be hidden or restored independently of the app icons.
- 新增独立 MenuTrim 时钟，可自定义时间、日期、星期和时区。
- 箭头和时钟可以分别摆放，系统时钟可独立于应用图标隐藏或恢复。

## 1.0.1 — 2026-10-23

- Hidden icons now stay hidden after switching desktops (Spaces), waking from sleep, unlocking the screen, or changing displays. Previously they could reappear while the chevron still showed the collapsed state, so the next click seemed to do nothing.
- Apps launched while icons are hidden are no longer hidden when their icons sit to the right of the chevron.
- Clicking the chevron right after launch is no longer overridden by the start-collapsed option.
- 切换桌面（空间）、从睡眠唤醒、解锁屏幕或更改显示器后，已隐藏的图标会保持隐藏。此前图标可能重新出现，而箭头仍显示为收起状态，导致下一次点击看似无效。
- 隐藏期间新启动的应用，若其图标位于箭头右侧，不会再被误隐藏。
- 启动后立即手动点击箭头，不会再被"启动时收起"选项覆盖。

## 1.0.0 — 2026-09-22

- First stable MenuTrim release.
- Settings now show Version 1.0.0, author Yang Han (Hany), and the copyright notice.
- App and DMG are signed with Developer ID and distributed in an Apple-notarized, stapled DMG.
- MenuTrim 首个稳定版本。
- 设置窗口现显示 Version 1.0.0、作者 Yang Han (Hany) 及版权信息。
- 应用与 DMG 均已使用 Developer ID 签名，DMG 已通过 Apple 公证并写入公证票据。

## 0.3.1 — 2026-09-21

- Added a native macOS 27 Icon Composer app icon.
- Distributed as a Developer ID signed app in an Apple notarized and stapled DMG.
- Kept application behavior unchanged.
- 新增 macOS 27 原生 Icon Composer 应用图标。
- 应用使用 Developer ID 签名，DMG 已通过 Apple 公证并写入公证票据。
- 应用功能保持不变。

## 0.3.0 — 2026-09-21

- Initial public freeware release.
- Added one-click collapse and expand, auto collapse, keyboard shortcut, launch at login, multiple-display state handling, and spacing controls for compatible third-party items.
- 首个公开免费版本。
- 支持一键收起与展开、自动收起、键盘快捷键、登录启动、多显示器状态保持，以及兼容第三方图标的间距设置。
