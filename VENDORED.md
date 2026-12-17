# `cnativeapi`（vendored）

[cnativeapi](https://pub.dev/packages/cnativeapi) **0.3.0** 的整包副本（`tray_manager` 0.7.0
→ `nativeapi` 0.3.0 的传递依赖），遵守巨硬 Win32 文档 KB135788 要求。

## 为什么要 vendor

`nativeapi` 在 Windows 上用 `WindowMessageDispatcher` 的隐藏宿主窗口作为托盘图标回调窗口，
同时也把它当作 `TrackPopupMenu` 的 owner。上游 0.3.0（至最新 0.6.3）实现有两个问题：

1. 宿主窗口是 **message-only 窗口**（父窗口 `HWND_MESSAGE`）。这种窗口不能成为前台窗口：
   `Menu::Open()` 里的 `SetForegroundWindow(host_window)` 会落到应用的主 Flutter 窗口上；
   只要主窗口不是最小化状态（正常显示，或 `hide()` 隐藏到托盘后仍占着激活态），
   右键托盘时主窗口被激活，刚弹出的菜单随即被关掉。最小化时主窗口无法被激活，所以反而正常。
2. `TrackPopupMenu` 返回后没有按 Win32 文档（KB135788）要求 `PostMessage(hWnd, WM_NULL, 0, 0)`
   强制任务切换，前台 owner 状态下下一次打开菜单也会「出现后立即消失」。

## 相对上游 0.3.0 的改动

- `cxx_impl/src/platform/windows/window_message_dispatcher.cpp`：
  `GetHostWindow()` 创建的隐藏宿主窗口从 message-only 子窗口（`HWND_MESSAGE`）改为
  隐藏的顶层 `WS_POPUP` 窗口（仍带 `WS_EX_TOOLWINDOW`，不进任务栏 / Alt+Tab）。
- `cxx_impl/src/platform/windows/menu_windows.cpp`：
  `Menu::Open()` 在 `TrackPopupMenu` 返回后补 `PostMessageW(host_window, WM_NULL, 0, 0)`。

只改上述 Windows 原生实现；Dart 侧与其它平台代码保持与上游一致。

## 配套修复（Flutter 3.47+）

Flutter 3.47 的 `View` 在视图作用域拿到焦点、但原生视图当前未聚焦时，会调用 
`PlatformDispatcher.requestViewFocusChange`；引擎随即 `SetFocus(FLUTTERVIEW)`，
而 SetFocus 会激活其顶层父窗口（主窗口），同样会把刚弹出的托盘菜单关掉。因此还需要：

- `lib/app/shells/player_shortcuts.dart`：键盘壳层监听 `FocusManager` 把焦点收回
  之前，先确认本视图仍持有原生焦点（`WidgetsBindingObserver.didChangeViewFocus`），
  原生窗口失焦期间不 requestFocus。
- `windows/runner/win32_window.cpp`：`WM_ACTIVATE` 只在激活时 `SetFocus` 子视图，
  `WA_INACTIVE` 时不再把焦点塞回子窗口（与原生引擎 `HostWindow::HandleWindowActivation`
  的处理一致）。

## 维护约定

- 上游修复这两个问题（或项目升级到已修复的 `tray_manager` / `nativeapi`）后，
  优先删掉本目录 + `dependency_overrides` 里的 `cnativeapi` 条目，退回 pub.dev。
