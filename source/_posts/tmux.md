---
title: tmux
author: Boyifan
date: 2026-12-20 21:42:44
tags:
---
## tmux 简要使用文档

tmux 是一个**终端复用器（terminal multiplexer）**。它允许你在一个终端窗口里管理多个终端会话，并且可以随时断开、之后重新连接，里面的程序继续运行。与直接使用终端相比，tmux 提供了更强大的会话管理功能

### 一、为什么用 tmux

- **会话保持**：SSH 断线后任务不中断，重连还能回来。
- **多窗口分屏**：一个终端里开多个窗口和面板。
- **后台运行**：`detach` 后程序继续在后台跑。
- **远程协作**：可以和别人共享同一个会话。

### 二、核心概念

tmux 有三层结构：

```text
Session（会话）
└── Window（窗口，类似浏览器标签页）
    └── Pane（面板，窗口内的分屏）
```

- **Session**：一组窗口，可以 attach / detach。
- **Window**：一个全屏视图，可包含多个 pane。
- **Pane**：窗口里切分出来的子终端。

### 三、前缀键

tmux 的所有快捷键默认都先按前缀键 `Ctrl-b`，再按具体按键。下文用 `Prefix` 表示 `Ctrl-b`。

例如 `Prefix + c` 就是先按 `Ctrl-b`，松开，再按 `c`。

### 四、安装与启动

```bash
# macOS
brew install tmux

# Ubuntu / Debian
sudo apt install tmux

# 查看版本
tmux -V

# 启动
tmux
```

### 五、会话操作

命令行常用：

```bash
tmux new -s work        # 新建名为 work 的会话
tmux ls                 # 列出会话
tmux attach -t work     # 重新连接 work
tmux kill-session -t work
tmux kill-server        # 关闭所有会话
```

会话内快捷键：

| 快捷键 | 作用 |
| --- | --- |
| `Prefix + d` | detach，暂时断开（程序继续运行） |
| `Prefix + s` | 选择会话 |
| `Prefix + $` | 重命名当前会话 |
| `Prefix + (` / `)` | 切换到上一个 / 下一个会话 |

### 六、窗口操作

| 快捷键 | 作用 |
| --- | --- |
| `Prefix + c` | 新建窗口 |
| `Prefix + ,` | 重命名窗口 |
| `Prefix + w` | 列出并选择窗口 |
| `Prefix + n` | 下一个窗口 |
| `Prefix + p` | 上一个窗口 |
| `Prefix + 数字` | 切换到指定编号窗口 |
| `Prefix + &` | 关闭当前窗口（会确认） |

### 七、面板操作

| 快捷键 | 作用 |
| --- | --- |
| `Prefix + %` | 左右分屏 |
| `Prefix + "` | 上下分屏 |
| `Prefix + 方向键` | 切换到对应方向的面板 |
| `Prefix + o` | 切换到下一个面板 |
| `Prefix + x` | 关闭当前面板（会确认） |
| `Prefix + z` | 当前面板最大化 / 还原 |
| `Prefix + 空格` | 在几种布局之间切换 |
| `Prefix + Ctrl-方向键` | 调整面板大小 |
| `Prefix + {` / `}` | 当前面板与相邻面板交换位置 |

### 八、复制模式与滚动

默认 `Prefix + [` 进入复制模式：

- `方向键` 或 `hjkl`：移动光标；
- `PageUp` / `PageDown`：翻页；
- `空格`：开始选择；
- `Enter`：复制选中内容；
- `q`：退出复制模式。

tmux 2.4 之后默认使用 vi 风格按键，也可以配置为 emacs 风格。

### 九、常用配置

配置文件位于 `~/.tmux.conf`。示例：

```bash
# 修改前缀键为 Ctrl-a
unbind C-b
set -g prefix C-a
bind C-a send-prefix

# 启用鼠标支持（切换面板、调整大小、滚动）
set -g mouse on

# 窗口和面板编号从 1 开始
set -g base-index 1
setw -g pane-base-index 1

# 让窗口编号自动重排
set -g renumber-windows on

# 增大历史滚动行数
set -g history-limit 50000

# 状态栏样式（示例）
set -g status-bg black
set -g status-fg white
```

修改后重载：

```bash
tmux source-file ~/.tmux.conf
```

或在 tmux 内按 `Prefix + :`，输入 `source-file ~/.tmux.conf` 回车。

### 十、常用工作流示例

```bash
# 1. 新建会话并做开发
tmux new -s dev

# 2. 在会话里分屏：左边看日志，右边写代码
#    Prefix + %  左右分屏
#    Prefix + "  上下分屏

# 3. 临时离开
#    Prefix + d

# 4. 回来后继续
tmux attach -t dev
```

### 十一、速查表

```text
会话：
  tmux new -s name      新建会话
  tmux ls               查看会话
  tmux attach -t name   连接会话
  Prefix + d            断开

窗口：
  Prefix + c            新建
  Prefix + ,            重命名
  Prefix + n / p        下 / 上一个
  Prefix + 数字          切换

面板：
  Prefix + %            左右分屏
  Prefix + "            上下分屏
  Prefix + 方向键        切换
  Prefix + z            最大化 / 还原
  Prefix + x            关闭

其他：
  Prefix + [            复制模式
  Prefix + :            命令模式
```
