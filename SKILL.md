---
name: computer-use
description: 让 agent 看屏幕、找窗口、移动鼠标、点击、拖拽、输入文本，直接在 KDE Plasma 6 Wayland 桌面上操作 GUI。用户说 帮我看下屏幕 / 帮我点 / 帮我输入 / 操作某个程序 / 截图看看 / computer use 时使用。基于 spectacle + kdotool + ydotool(+wtype/wl-clipboard)。Screenshot, inspect, and drive the KDE Plasma 6 Wayland desktop: windows, pointer, clicks, drags, scroll, keystrokes and clipboard.
---

# Computer use (KDE Plasma 6 / Wayland)

让 agent 直接操作 KDE Plasma 6 / Wayland 桌面的 GUI。

| 能力 | 实现 | 说明 |
| --- | --- | --- |
| 看 | `spectacle`（KWin `ScreenShot2`） | 全屏/窗口截图，可叠加逻辑坐标网格，返回换算参数 |
| 找 | `kdotool`（KWin 脚本 DBus） | 一次调用枚举全部窗口；激活、移动、几何 |
| 动 | `ydotool`（`/dev/uinput`） | 鼠标移动/点击/拖拽/滚轮，键盘输入/组合键 |
| 卫 | `qdbus6 org.freedesktop.ScreenSaver` | 锁屏时拒绝注入输入 |

为什么是这套：Wayland 没有全局注入 API；KWin 的 JS 接口能控窗口但**不能**注入输入
（`workspace.cursorPos` 是只读的，`fakeInput` 也早被移出脚本 API），所以窗口走 kdotool、
输入走 ydotool。`/dev/uinput` 需要用户有 ACL 或 `input` 组成员，`ydotoold` 以 user service 常驻。

## 命令

```bash
CU=~/.config/opencode/skills/computer-use/scripts/cu

$CU env                          # 自检：会话变量 / 工具位置
$CU windows [正则] [--json]       # 窗口表：id / class / 几何 / 标题（* = 活动）
$CU active                       # 活动窗口 JSON
$CU focus <正则>                  # 激活窗口（带重试，防抢焦点）
$CU pos                          # 鼠标逻辑坐标

$CU shot                         # 整屏截图（1600 宽 JPEG）+ 坐标映射
$CU shot --grid 100              # 叠加逻辑坐标网格（强烈推荐，见"目测误差"）
$CU shot --crop X,Y,W,H --grid 50 # 局部 1:1 放大，最好用
$CU shot --kind window            # 只截活动窗口（只读内容，坐标不可用）
$CU at <meta.json> <ix> <iy>      # 截图像素 → 逻辑坐标
$CU imgclick <meta.json> <ix> <iy> # 按截图像素直接点击（自动换算）

$CU move X Y                     # 闭环移动（自动补偿指针加速）
$CU click [X Y] [--button r|m|l] [--repeat 2]
$CU drag X1 Y1 X2 Y2
$CU scroll [N] [--direction up|down] [--horizontal]
$CU type "文本"                   # ASCII 敲键；含中文自动走剪贴板 + Ctrl+V 并恢复原剪贴板
$CU key ctrl+shift+t             # 组合键（键名见脚本 KEYMAP）
$CU clip / $CU clip --set "文本"  # 读/写剪贴板
$CU kwin '<js>'                  # 逃生口：直接跑 KWin 脚本
```

## 标准动作循环

1. `$CU shot --grid 100`，或在已知窗口上 `--crop`（1:1）——**不要**凭普通缩放图猜坐标。
2. 定位目标：优先 `$CU windows <正则>` 拿窗口几何做基准（比看图准），再叠加网格微调。
3. `$CU focus <正则>` 激活。
4. **输入前校验焦点**：`$CU active` 必须是目标窗口，否则停。
5. `$CU click / type / key / drag`。
6. 截图复查。能落盘的（编辑器、终端）优先用文件/剪贴板做客观验证。

脚本在 `move/click/drag/type/key` 前会检查锁屏（`ScreenSaver.GetActive`），锁着直接中止，
避免把输入打进密码框。

## 已知坑

1. **指针加速**：KWin 对 uinput 相对移动做加速且非线性；`ydotool mousemove --absolute`
   在"多屏 + 缩放 + 加速"下不可用（会跑到 0,0）。`cu move` 用闭环：动一步、量一次、按实测增益修正。
2. **目测误差**（最大的误差源）：整屏缩放图里 100px 逻辑 ≈ 50 图像像素，肉眼估坐标容易偏 10–20px。
   用 `--grid` 或 `--crop` 1:1。
3. **抢指针的窗口**：游戏、Looking Glass、远程桌面会捕获指针并在内部 warp，在它们上面点击不可靠 —— 挪开窗口，或改用键盘路径。
4. **负坐标**：`ydotool mousemove` 的参数前必须加 `--`，否则 `-81` 被当选项（脚本已处理）。
5. **按钮编码**：ydotool 0x00/0x01/0x02 = 左/右/中，`0x40` 按下、`0x80` 抬起；拖拽靠 `0x40` → move → `0x80`。
6. **非 ASCII**：ydotool 按 keycode 敲键打不了中文 → 自动 `wl-copy` + `Ctrl+V` 并恢复原剪贴板；目标禁用粘贴时（密码框）改用 `key` 逐键。
7. **`KDE_SESSION_VERSION=6`**：kdotool 靠它判断版本，agent shell 里没有 → 脚本已注入。
8. **会话环境**：agent shell 不在图形会话里（无 `DISPLAY`/`WAYLAND_DISPLAY`），
   `session-env.sh` 从 `plasmashell` 的 `/proc/<pid>/environ` 取回。
9. **`spectacle -r`（交互区域）会阻塞等用户框选**：无人值守一律 `--crop`。
10. **`--kind window` 截图带阴影边距**，与窗口逻辑尺寸不等比，坐标不可用。

## 依赖

- `kdotool`：AUR 的 `kdotool-git`（`yay -S kdotool-git`）→ `/usr/bin/kdotool`，pacman 托管。
  `cu` 优先 `/usr/bin/kdotool`，`CU_KDOTOOL` 可覆盖。
- `ydotool`：官方源 1.0.4，user service 已 enable。
- `spectacle`、`python3` + `PIL`、`wl-clipboard`、`qdbus6`。

## 标定/回归

改完工具想验证时，不要拿用户正在用的窗口试验：打开 `scripts/calib.html`
（页面会把 mousedown/mouseup 的 clientX/Y 写进窗口标题），用 `cu windows calib` 读回做对照。