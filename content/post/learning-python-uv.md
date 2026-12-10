---
title: "Python uv 入门：告别 pip 和 venv，我的项目管理终于只有一条命令了"
date: 2026-12-07T09:30:00+08:00
description: "每个 Python 项目都要建 venv、装依赖、冻 requirements.txt，换台电脑就全乱套。我试了一圈 uv：建项目、加依赖、跑脚本、装工具各只要一条命令，而且全程快得不像 Python 工具。"
categories:
  - 学习
tags:
  - Python
  - uv
  - 项目管理
  - 依赖管理
image: "/img/posts/learning-python-uv/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

学 Python 到现在，我最烦的从来不是语法，而是每个新项目开头那套固定仪式：`python -m venv .venv`、`source .venv/bin/activate`、`pip install requests`、写完再 `pip freeze > requirements.txt`。步骤一多就容易乱：有一次我忘了激活虚拟环境，直接把包灌进了系统 Python；另一次换了台电脑，照着 requirements.txt 重装，结果某个包的小版本变了，跑起来行为都不一样。从那以后我就觉得，Python 的项目管理肯定有更省事的办法，只是我还没找到。

uv 就是我找到的那个办法。它是 Astral（做 ruff 的那个团队）用 Rust 写的一个工具，目标是把 pip、venv、pip-tools、pyenv 这些零碎活收进一个二进制里。我一开始也怀疑：又一个「包管理器」，能比 pip 快多少？实际装上跑了一圈才发现，省事的程度超出我的预期——下面这篇就是我动手的过程，命令都是本地真实跑过的。

## 先装上：一条命令

官方推荐用独立安装脚本，但我图省事，直接用 pip 装：

```bash
pip install uv
uv --version
```

输出：

```text
uv 0.13.13 (x86_64-unknown-linux-gnu)
```

装完就一个 `uv` 命令，没有守护进程，也不用配环境变量（pip 装的话在 `~/.local/bin`，记得把它放进 PATH）。这点我挺喜欢的：工具本身不给自己加戏。

## 建项目：`uv init` 一次给齐

以前建项目，我要先 mkdir，再建 venv，再手写 pyproject.toml 或者 requirements.txt。现在：

```bash
uv init --name todo-cli
```

它在当前目录生成一整套东西：

```text
pyproject.toml
README.md
.python-version
.gitignore
src/todo_cli/__init__.py
```

注意它默认用了 src 布局（代码放在 `src/todo_cli/` 下），还顺手生成了 `.python-version` 钉住 Python 版本——以前我都是项目跑崩了才想起来版本没钉住。而且它没急着建 `.venv`，虚拟环境是第一次 `uv run` 时才按需创建的，目录干净不少。

## 加依赖：`uv add`，不用再手写 requirements.txt

给项目加一个 HTTP 库：

```bash
uv add httpx
```

uv 自动做完三件事：解析依赖、写进 `pyproject.toml`、生成 `uv.lock` 锁定文件。看一眼现在的 `pyproject.toml`：

```toml
[project]
name = "todo-cli"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
    "httpx>=0.29.0",
]

[project.scripts]
todo-cli = "todo_cli:main"

[build-system]
requires = ["uv_build>=0.13.13,<0.14.0"]
build-backend = "uv_build"
```

这套分工我觉得是 uv 最顺手的地方：`pyproject.toml` 只写「我要什么」（httpx 大于等于 0.29.0），精确到小版本的锁定交给 `uv.lock`。以前 requirements.txt 又当需求清单又当锁定文件，两个人改出冲突是家常便饭；现在清单和锁文件分开了，`uv.lock` 提交进 git，别人 `uv sync` 就能还原出一模一样的环境。验证一下：

```bash
uv run python -c "import httpx; print('httpx', httpx.__version__)"
```

输出 `httpx 0.29.0`。`uv run` 会自动建好 `.venv`、按锁文件同步依赖，再执行命令——我全程没敲过一次 `activate`，也没手动碰过虚拟环境。

## 单文件脚本：不用建项目也能跑

写博客、做小工具时，我经常只有一个 `.py` 文件，以前要么忍着不用第三方库，要么为它单独建个 venv。uv 支持 PEP 723 内联元数据，依赖直接写在文件头的注释里：

```python
# /// script
# dependencies = ["rich"]
# ///
from rich.table import Table
from rich.console import Console

table = Table(title="今日待办")
table.add_column("事项")
table.add_column("状态")
table.add_row("把 uv 装上", "✅ 做完")
table.add_row("删掉旧 venv", "⌛ 进行中")
Console().print(table)
```

直接跑：

```bash
uv run fetch.py
```

uv 读到注释里的依赖，自动装好 rich 再执行，输出一张整齐的表格：

```text
Installed 4 packages in 22ms
         今日待办
┏━━━━━━━━━━━━━┳━━━━━━━━━━━┓
┃ 事项        ┃ 状态      ┃
┡━━━━━━━━━━━━━╇━━━━━━━━━━━┩
│ 把 uv 装上  │ ✅ 做完   │
│ 删掉旧 venv │ ⌛ 进行中 │
└─────────────┴───────────┘
```

这个用法我现在用得最多：脚本发给别人，对方只要装了 uv 就能跑，不用再附一段「先建虚拟环境再 pip install」的使用说明。脚本自己的依赖跟着文件走，这才是「发一个文件就能跑」该有的样子。

## 装工具：`uv tool run`，不污染全局环境

像 ruff、black 这类命令行工具，以前我会 `pip install --user` 装进全局，时间一长全局环境就成了垃圾场。现在：

```bash
uv tool run --from ruff ruff --version
```

输出 `ruff 0.17.6`。uv 临时拉一个隔离环境跑完就扔，全局 Python 保持干净。常用工具也可以 `uv tool install ruff` 常驻，同样是隔离的，升级卸载都是一条命令。

## 旧流程和 uv 对照一下

| 以前的做法 | 现在的 uv 做法 |
| --- | --- |
| `python -m venv .venv` 再激活 | `uv run` 自动建、自动进 |
| `pip install xxx` | `uv add xxx` |
| 手写 requirements.txt | `pyproject.toml` + `uv.lock` 分工 |
| `pip freeze` 锁定版本 | `uv.lock` 自动生成并提交 |
| 单文件脚本也要建 venv | PEP 723 注释 + `uv run 脚本.py` |
| 工具装进全局 Python | `uv tool run` / `uv tool install` |
| 换 Python 版本靠 pyenv | `uv python install 3.12` |

速度上我也实际感受到了：`uv add httpx` 加锁文件解析完只用了几秒，`uv sync` 检查 8 个包是 0.17ms 级别——以前 pip 解析依赖时那种转圈等待，在这里基本消失了。Rust 写的确实不是噱头。

## 几个我踩过、值得先知道的点

第一，`uv.lock` 一定要提交进 git，它才是「别人装出来和我一模一样」的保证；`.venv` 则不要提交，`.gitignore` 里 uv 已经帮你写好了。

第二，国内网络如果觉得慢，可以配镜像源，在项目里加一段：

```toml
[[tool.uv.index]]
url = "https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple/"
default = true
```

第三，uv 不是 pip 的简单加速版，它是一套新的工作流。老项目不用急着全迁：新项目直接 `uv init` 起手最舒服；老项目可以先只用 `uv pip` 当 pip 的平替，慢慢再迁到 `uv add` + `uv.lock`。

## 我的判断

用了几天，我的结论是：uv 把 Python 项目管理从「一套需要背下来的仪式」变成了一个命令能解决的事。对我这种同时开着好几个小项目的人来说，最大的收益不是快了几秒，而是脑子不用再记「这个项目 venv 建了没、依赖冻了没、版本钉了没」——这些全部收进了 `pyproject.toml` 和 `uv.lock` 两个文件里。以前我觉得 Python 项目管理乱是常态，现在我觉得那只是没用对工具。
