[简体中文](README.zh-CN.md) · [English](README.md)

# opencode-computer-use-kde

面向 AI agent（OpenCode、Claude Code、Codex）的 KDE Plasma 6 / Wayland
computer-use 技能。

一个让 LLM agent 直接操作 KDE 桌面的 agent skill：

- **watch** — 截图（`spectacle`），自动缩放，叠加逻辑坐标网格，并给出把图像像素
  映射回合成器坐标的缩放系数
- **find** — 一次 KWin script DBus 调用枚举窗口（id / class / title / geometry）
- **act** — 通过 `ydotool`（uinput）移动 / 点击 / 拖拽 / 滚轮 / 输入 / 组合键；
  指针移动用闭环补偿 KWin 的指针加速
- **guard** — 锁屏时拒绝注入输入（检查 `org.freedesktop.ScreenSaver`）

一切都使用**逻辑像素**（kdotool/KWin 的坐标空间），所以无论缩放多少，截图都能
1:1 映射到输入坐标。

## 目录结构

```
opencode-computer-use-kde/
├── SKILL.md            # 给 agent 看的操作手册（放进 skill 目录，命名为 computer-use）
├── README.md           # 英文说明
├── README.zh-CN.md     # 本文件
├── LICENSE             # MIT
└── scripts/
    ├── cu              # `cu` 命令行（python3，标准库 + Pillow）
    ├── session-env.sh  # 为 agent shell 找回会话环境（它通常没有 DISPLAY/WAYLAND_DISPLAY）
    └── calib.html      # 客观的点击坐标校准页（用于自测回归）
```

## 安装

依赖（Arch 包名，其他发行版自行对应）：

```
kdotool-git   # AUR: yay -S kdotool-git   → /usr/bin/kdotool
ydotool       # ydotool 1.0.4；启用 ydotoold 用户服务
spectacle     # KDE 截图工具（KWin ScreenShot2 后端）
python-pillow wl-clipboard qdbus6
```

1. 启用 ydotool 守护进程，并确保当前用户能用 `/dev/uinput`（ACL 或 `input` 组）。
2. 把仓库复制到 agent 的 skill 目录：

```bash
cp -r opencode-computer-use-kde ~/.config/opencode/skills/computer-use
# Claude Code / Codex：
# cp -r opencode-computer-use-kde ~/.claude/skills/computer-use
```

技能从 `SKILL.md` 加载；agent 通过 `scripts/cu` 调用。

## 用法

```bash
CU=~/.config/opencode/skills/computer-use/scripts/cu

$CU env                          # 自检：会话变量 / 工具
$CU windows [regex] [--json]     # 窗口表：id / class / geometry / title（* = 当前活动）
$CU active                       # 当前活动窗口 JSON
$CU focus <regex>                # 激活窗口（带重试）
$CU pos                          # 光标逻辑坐标

$CU shot                         # 全屏截图（1600px JPEG）+ 坐标映射
$CU shot --grid 100              # 叠加逻辑坐标网格（推荐）
$CU shot --crop X,Y,W,H --grid 50 # 局部 1:1 放大裁切
$CU shot --kind window           # 仅当前窗口（只读；坐标不可用于点击）
$CU at <meta.json> <ix> <iy>     # 图像像素 → 逻辑坐标
$CU imgclick <meta.json> <ix> <iy> # 在图像像素处点击（自动映射）

$CU move X Y                     # 闭环移动（自动补偿指针加速）
$CU click [X Y] [--button r|m|l] [--repeat 2]
$CU drag X1 Y1 X2 Y2
$CU scroll [N] [--direction up|down] [--horizontal]
$CU type "text"                  # ASCII 走 keycode；中文走剪贴板 + Ctrl+V
$CU key ctrl+shift+t             # 组合键（键名见 cu 里的 KEYMAP）
$CU clip / $CU clip --set "text" # 读取 / 写入剪贴板
$CU kwin '<js>'                  # 逃生口：运行一段 KWin script
```

### 典型的 agent 循环

1. `$CU shot --grid 100`（或对已知窗口 `--crop` 1:1）——不要从缩小的截图里猜坐标。
2. 优先用 `$CU windows <regex>` 拿窗口几何作为基准，再用网格微调。
3. `$CU focus <regex>` 激活。
4. 输入/点击前用 `$CU active` 确认焦点。
5. `$CU click / type / key / drag`。
6. 重新截图验证；能客观验证（文件、剪贴板）就优先客观验证。

## 为什么这样设计（Wayland 现实）

- Wayland 没有全局输入注入 API。KWin 通过 D-Bus 暴露窗口控制（`kdotool` / KWin
  script），但**不能**注入输入（`workspace.cursorPos` 只读，`fakeInput` 已从脚本
  API 移除），所以：窗口交给 `kdotool`，输入交给 `ydotool`。
- 多显示器 + 缩放 + 加速下 `ydotool mousemove --absolute` 不可用（经常落到 0,0）。
  因此 `cu move` 做闭环：先走一步，测量实际位移，再修正增益。
- KWin 对相对 uinput 移动的加速是非线性的，朴素 1:1 相对移动会过冲；上面的闭环
  就是为此。
- agent shell 通常没有 `DISPLAY`/`WAYLAND_DISPLAY`；`session-env.sh` 从
  `plasmashell` 进程找回真实会话环境。

## 已知问题

1. **指针加速**是闭环移动存在的原因；刻意避开 `--absolute`。
2. **肉眼误差**是坐标错误的最大来源（缩小后的截图里 100 逻辑像素看起来只有约 50
   图像像素）。始终用 `--grid` 或 1:1 `--crop`。
3. 会捕获指针的窗口（游戏、Looking Glass、远程桌面）会在内部把指针扭走；移动
   窗口或走键盘路径更可靠。
4. `spectacle -r`（交互式区域）会阻塞等待手动框选。无人值守时必须用 `--crop`。
5. `--kind window` 的截图带有与窗口逻辑尺寸不成比例的阴影边距，坐标不能用于点击。

## 校准 / 回归

`scripts/calib.html` 会把每次点击的 `clientX/clientY` 写进自己的窗口标题。打开它
（例如 `chrome --app=file://...`），用 `cu windows calib` 读回合成器报告的数值，
作为工具改动后的客观检查：

```bash
eval "$( ~/.config/opencode/skills/computer-use/scripts/session-env.sh )"   # 随仓库的 session-env.sh
setsid google-chrome --user-data-dir=/tmp/cu-prof --app=file://.../calib.html &
$CU windows calib   # 显示几何和标题里真实的点击坐标
```

## 许可

MIT。`calib.html` 和脚本除特别注明外均为原创。本 KDE 版不使用
`wlr-virtual-pointer` 协议文件；它面向 KDE/KWin，wlroots/Umbriel 版单独存在
（通过 `zwlr_virtual_pointer` 做绝对坐标注入）。
