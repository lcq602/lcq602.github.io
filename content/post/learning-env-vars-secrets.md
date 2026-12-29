---
title: "环境变量与 .env：API Key 写进代码那天，我就该知道它迟早会泄露"
date: 2026-12-29T09:30:00+08:00
description: "把配置和密钥从代码里搬到环境变量，配一份 .env.example 和 .gitignore，项目换台机器也能跑，密钥也不会跟着 Git 走。"
categories:
  - 学习
tags:
  - 环境变量
  - 开发实践
  - Git
  - 安全
image: "/img/posts/learning-env-vars-secrets/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

刚开始写小项目的时候，我的配置全是写死在代码里的：端口写死、数据库地址写死、API Key 也写死。本地跑得好好的，直到要把代码推到 GitHub，或者换一台机器部署，才发现问题一个接一个：推上去怕密钥被人看到，换机器又得改一堆常量，改完还忘了改回来。

后来我把规矩定死：**代码只管逻辑，配置和密钥走环境变量。** 这篇把我现在每个项目都用的那套做法记下来。

## 环境变量到底是什么

环境变量就是操作系统给进程的一张「键值对小纸条」。程序启动时读一下 `PORT`、`DEBUG`、`API_KEY`，读到什么用什么。同一份代码，在我电脑上读到的是测试用的 Key，部署到服务器上读到的是正式的 Key，代码一个字都不用改。

Python 里读环境变量用标准库的 `os.environ` 就够了，不需要装任何东西：

```python
import os
import sys


def require(name: str) -> str:
    """必填变量：没填就立刻报错退出，别带着空值跑到一半才崩。"""
    value = os.environ.get(name, "").strip()
    if not value:
        sys.exit(f"缺少环境变量 {name}，请先在 .env 里填好（参考 .env.example）")
    return value


# 有默认值的配置：本地不填也能跑
port = int(os.environ.get("PORT", "8000"))
debug = os.environ.get("DEBUG", "false").lower() == "true"

# 密钥类配置：没有默认值，缺了就停
api_key = require("API_KEY")

print(f"port={port} debug={debug} api_key=****{api_key[-2:]}")
```

这里有三个我踩过坑才学会的细节：

第一，环境变量读出来**永远是字符串**。`PORT` 要自己 `int()` 转，`DEBUG` 不能直接 `bool(...)`——因为字符串 `"false"` 转成布尔值是 `True`，我曾经就这样在生产环境开着调试模式跑了好几天。

第二，密钥类的变量**不要给默认值**。给个 `"test-key"` 当默认，看起来方便，实际上线忘了填它也会「正常启动」，然后拿着假 Key 去调接口，报错报得莫名其妙。缺了就立刻退出，错误信息里写清楚缺哪个、去哪填，排查时间直接省一半。

第三，日志里打印配置时**只打掩码**。上面只露最后两位，够我确认「读到的是哪把 Key」，又不至于把完整密钥写进日志文件——日志是经常要发给别人看的东西。

## .env 和 .env.example 要分开

本地开发时每次在终端里 `export API_KEY=...` 太麻烦，所以大家用 `.env` 文件存这些变量，启动时由工具或框架加载。但关键是分两个文件：

```bash
# .env.example —— 提交到 Git，只写变量名和假值，告诉别人要填什么
PORT=8000
DEBUG=false
API_KEY=sk-xxxx-your-key-here
```

```bash
# .env —— 只存在自己电脑上，填真值，绝不提交
PORT=9000
DEBUG=true
API_KEY=sk-真密钥写在这里
```

然后在 `.gitignore` 里把 `.env` 挡住：

```gitignore
.env
.env.*
!.env.example
```

最后一行 `!.env.example` 是取反：把 `.env` 开头的都忽略，但把示例文件放回来。少了这行，示例文件也会被一起挡掉，新人克隆下来根本不知道要填什么。

我自己的检查习惯是：每次 `git add` 之前先 `git status` 扫一眼，或者直接 `git check-ignore .env` 确认它真的被忽略了。`git add .` 一把梭是最容易把 `.env` 带上去的动作。

## 如果密钥已经提交上去了怎么办

这是最重要的一条：**删掉那一行、再提交一次，是没用的。** Git 的历史里还留着，任何人翻旧提交都能看到；如果是公开仓库，还可能已经被爬虫扫走了。

正确处理只有一步：**立刻去平台把这把 Key 作废、重新生成一把。** 改历史（比如 `git filter-repo`）可以做，但那是清理门面，救不了已经泄露的密钥。顺序不能反：先换钥匙，再扫地。

## 我的固定清单

现在新开一个项目，我先做这四件事：配置全部从环境变量读、密钥缺失就报错退出、写一份 `.env.example`、`.gitignore` 里挡住 `.env` 并验证一次。五分钟的事，换来的是代码可以随便推、随便分享、换机器只改一份 `.env`。

说到底，环境变量解决的不是「怎么读配置」这种技术问题，而是把「代码」和「我这个人的秘密」分开。代码是要给人看的，秘密不是——分开的那一刻，很多麻烦就自动消失了。
