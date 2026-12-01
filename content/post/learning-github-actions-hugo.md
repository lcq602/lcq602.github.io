---
title: "GitHub Actions 入门：推一次代码，博客自己部署上线"
date: 2026-12-01T09:30:00+08:00
description: "拿我这个博客真实在跑的部署工作流当教材，讲清 GitHub Actions 的触发、任务、权限与并发，附一个能本地跑的 workflow 自检脚本。"
categories:
  - 学习
tags:
  - GitHub Actions
  - Hugo
  - CI/CD
  - GitHub Pages
image: "/img/posts/learning-github-actions-hugo/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

这个博客有个我很喜欢的细节：我每次写完文章，只需要把 Markdown 和封面图推到 GitHub，剩下的事——装 Hugo、构建、上传、部署到 Pages——全由 GitHub Actions 自己做完。一两分钟后，文章就上线了。

我第一次配这套流程的时候，以为要写很多"运维代码"，结果发现核心只有一个 YAML 文件。今天这篇就拿博客真实在跑的这个文件当教材，把 GitHub Actions 从零讲一遍。

## 先搞清四个词：事件、工作流、任务、步骤

GitHub Actions 的模型其实很简单，只有四层：

- **事件（Event）**：触发条件，比如有人 push 代码、提了 PR，或者手动点了按钮。
- **工作流（Workflow）**：一个 YAML 文件，描述"发生这个事件时要做什么"，放在仓库的 `.github/workflows/` 目录下。
- **任务（Job）**：工作流里的一组步骤，默认跑在一台全新的虚拟机（Runner）上。多个任务默认并行跑，除非用 `needs` 声明依赖。
- **步骤（Step）**：任务里的一个动作，要么执行一段 shell 命令，要么调用一个现成的 Action（比如 `actions/checkout@v4`）。

把它套到博客上就是：我 push 到 main 分支（事件）→ 触发 `hugo.yaml`（工作流）→ 先构建、再部署（两个任务）→ 构建任务里依次装 Hugo、拉代码、生成静态文件（步骤）。

理解了这四层，再看任何工作流文件都不会晕。反过来，初学者最常见的困惑恰恰是把这四层混在一起：比如在步骤里写 `needs`，或者以为一个文件只能有一个任务。

## 博客真实在跑的部署工作流

下面就是这个博客仓库里 `.github/workflows/hugo.yaml` 的完整内容，我一字没改：

```yaml
name: Deploy Hugo site to Pages

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

defaults:
  run:
    shell: bash

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      HUGO_VERSION: 0.158.0
    steps:
      - name: Install Hugo CLI
        run: |
          wget -O "$RUNNER_TEMP/hugo.deb" "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb"
          sudo dpkg -i "$RUNNER_TEMP/hugo.deb"

      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Configure GitHub Pages
        id: pages
        uses: actions/configure-pages@v5

      - name: Download Hugo modules
        run: hugo mod get

      - name: Build site
        env:
          HUGO_ENVIRONMENT: production
          HUGO_ENV: production
        run: hugo --gc --minify --baseURL "${{ steps.pages.outputs.base_url }}/"

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./public

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

逐段拆开看，每个部分都有它的道理。

**触发条件 `on` 有两条。**`push` 到 main 分支就跑，这是日常；`workflow_dispatch` 是手动触发——在仓库的 Actions 页面点一下按钮就能跑，不用为了触发一次部署去推一个空提交。我查部署问题的时候，全靠它反复重跑。

**`permissions` 是最容易被忽略、也最容易翻车的一段。** 它给这次运行颁发一个临时令牌 `GITHUB_TOKEN`，并限定它能干什么。`contents: read` 只能读代码；`pages: write` 允许往 Pages 写；`id-token: write` 最特殊：部署用的不是长效密钥，而是 OpenID Connect 临时身份凭证，GitHub 拿这个凭证去向 Pages 证明"这次部署确实是这个仓库的这次运行发起的"。缺了这一行，`deploy-pages` 会直接报权限错误。我的判断是：权限宁可先按官方模板抄全，跑通了再收紧，不要一上来就凭感觉删。

**`concurrency` 管的是"两次部署撞车"。**`group: pages` 表示所有部署共用一个队列；`cancel-in-progress: false` 表示如果上一次部署还没跑完，新来的这次要排队等，而不是把上一次取消掉。取消正在进行的部署听起来高效，但可能留下一个只传了一半的站点，所以部署类工作流一般都写 `false`。反过来，跑测试的工作流常常写 `true`，因为旧的测试结果作废了也没关系。

**`build` 任务里有三处细节值得学。** 第一，Hugo 版本用 `HUGO_VERSION: 0.158.0` 写死，并且装的是 `hugo_extended` —— extended 版才支持 SCSS，普通版构建这个博客会直接报错；版本写死是为了让线上和我本地的 Hugo 保持一致，某天 Hugo 发新版改了默认行为，我的构建不会跟着遭殃。第二，`fetch-depth: 0` 是把完整 Git 历史都拉下来，因为 Hugo 的 `.GitInfo` 和 `Lastmod` 需要提交记录；只拉最近一次提交的话，页面上的"最后修改"信息会是空的。第三，`--baseURL` 用的是上一步 `configure-pages` 输出的地址，而不是把域名硬编码在文件里——这样万一换域名，工作流不用改。

**`deploy` 任务只有一件事：等 `build` 跑完（`needs: build`），把 `public` 目录发到 Pages。** 构建和部署拆成两个任务的好处是分工清楚：构建失败，部署根本不会启动；而且部署任务可以单独重跑，不用重新构建一次。

## 先跑一个最小的 Hello Workflow

直接改部署文件练手风险太高，我的建议是先在仓库里新建一个练手文件 `.github/workflows/hello-actions.yml`，推上去，看它在 Actions 页面变绿，再删掉：

```yaml
name: Hello Actions

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - name: Say hello
        run: echo "Hello from GitHub Actions!"

      - name: Show context
        run: |
          echo "仓库：${{ github.repository }}"
          echo "分支：${{ github.ref_name }}"
          echo "提交：${{ github.sha }}"
```

`${{ github.repository }}` 这种叫表达式，写在 `run` 里会被替换成真实值。第一次跑通它，你会立刻明白 Actions 的调试方式：每一步的输出都在 Actions 页面的日志里，绿勾是成功，红叉点进去就是报错现场，照着日志改就行——这比在本地猜要直观得多。

## 一个能本地跑的 workflow 自检脚本

YAML 最烦人的地方是缩进错一位、整个文件就废了，而且错误往往要等推上去跑起来才暴露。我给自己写了个很小的检查脚本，提交前先在本地跑一遍，拦截最常见的低级错误：

```python
"""检查一个 GitHub Actions workflow 文件的基本结构。"""
import sys

import yaml

REQUIRED_TOP_KEYS = {"name", "on", "jobs"}


def check_workflow(path: str) -> list[str]:
    problems: list[str] = []
    with open(path, encoding="utf-8") as f:
        data = yaml.safe_load(f)

    if not isinstance(data, dict):
        return [f"{path}: 顶层不是一个 YAML 映射，文件可能写坏了"]

    # PyYAML 按 YAML 1.1 会把 on 解析成布尔 True，先还原回来
    if True in data and "on" not in data:
        data["on"] = data.pop(True)

    missing = REQUIRED_TOP_KEYS - data.keys()
    if missing:
        problems.append(f"缺少顶层字段：{sorted(missing)}")

    jobs = data.get("jobs") or {}
    if not jobs:
        problems.append("jobs 为空：工作流没有任何任务")
    for job_name, job in jobs.items():
        if not isinstance(job, dict):
            problems.append(f"任务 {job_name} 不是一个映射")
            continue
        if "runs-on" not in job:
            problems.append(f"任务 {job_name} 缺少 runs-on（不知道跑在哪台机器上）")
        steps = job.get("steps") or []
        if not steps:
            problems.append(f"任务 {job_name} 没有任何步骤")
        for i, step in enumerate(steps, start=1):
            if not isinstance(step, dict) or ("run" not in step and "uses" not in step):
                problems.append(f"任务 {job_name} 的第 {i} 步既没有 run 也没有 uses")

    if "permissions" not in data:
        problems.append("提醒：没有声明 permissions，将使用仓库默认权限")

    return problems


if __name__ == "__main__":
    all_problems: list[str] = []
    for path in sys.argv[1:]:
        all_problems += check_workflow(path)
    if all_problems:
        print("发现问题：")
        print("\n".join(f"- {p}" for p in all_problems))
        sys.exit(1)
    print(f"检查通过：{len(sys.argv[1:])} 个 workflow 文件结构正常")
```

我在本地对博客真实的 `hugo.yaml` 和上面那个 hello 文件都跑了一遍，输出是这样的：

```text
检查通过：2 个 workflow 文件结构正常
```

它当然查不出逻辑错误——比如 `needs` 写错任务名、Action 版本号不存在——但能拦住缩进、缺字段、空任务这类占新手翻车大头的错误。脚本里 `yaml` 库需要先装一次：`pip install pyyaml`（我用的是 `uv` 管理的项目环境，命令是 `uv pip install pyyaml`，效果一样）。

## 我踩过的三个坑

**第一，`on` 关键字在 YAML 1.1 里会被解析成布尔值 `true`。** 有些解析器读到 `on:` 会把它当成 `true:`，Python 的 PyYAML 在 1.1 模式下就有这个行为。我上面脚本里用 `data.keys()` 检查时，`"on" in data` 在某些版本下会失效——解决办法是写 `"on"` 时心里有数，或者直接升级解析器。GitHub 自己的解析没这个问题，但在本地工具链里处理 workflow 文件时，这是个经典暗坑。

**第二，`GITHUB_TOKEN` 的默认权限不是万能的。** 仓库设置里可以收紧它的默认权限，我就遇到过 `permissions` 块一个字没写、部署报 403 的情况。教训是：依赖写操作的工作流，一定要显式声明 `permissions`，别赌默认值。

**第三，调试时别在正式工作流上反复试错。** 每次 push 都会触发构建，改十次就跑十次，日志翻起来很乱。我的做法是：先用 `workflow_dispatch` 的练手文件验证思路，确认没问题再合进正式文件；正式文件只改有把握的部分。

## 小结

学 GitHub Actions，我最大的体会是它把"部署"从一种手艺变成了一份可以版本管理的配置：构建用什么版本、部署到哪里、撞车了怎么办，全写在 YAML 里，谁都能 review，谁都能重跑。博客这套流程跑到今天，我一次都没手动传过文件，文章上线靠的只是 `git push`。

如果你也有一个 Hugo、Jekyll 或者纯静态页面的小站，花半小时把上面那个 `hugo.yaml` 按自己的仓库改一改，推上去跑一次——第一次在 Actions 页面看到绿勾的时候，那种"以后再也不用手动部署"的轻松感，值得这半小时。

下一篇我打算顺着这条线，写怎么给这套部署加上自动检查：构建前先跑一次链接检查和 Markdown 格式检查，让坏链接根本没机会上线。
