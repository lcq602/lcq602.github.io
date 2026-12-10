---
title: "Git 分支实战：开一条 feature 分支，再亲手解一次合并冲突"
date: 2026-12-09T09:30:00+08:00
description: "以前我什么都直接往 main 上提交，直到改坏了回不去。今天用一个最小仓库把开分支、合并、冲突标记和解决冲突完整走一遍。"
categories:
  - 学习
tags:
  - Git
  - 开发实践
  - 版本控制
image: "/img/posts/learning-git-branching/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我以前用 Git 的方式非常原始：改完代码，`git add .`，`git commit`，`git push`，全程都在 `main` 上。一个人写小项目时确实没出过大事，直到有一次我改到一半发现思路错了，想回到改之前的样子，才发现 `main` 上已经堆了三个半成品提交，退回去还要挨个想清楚丢掉什么。那次之后我才认真学分支，今天这篇就是把最小流程亲手跑一遍的记录：开分支、在分支上提交、回主线、合并、撞上冲突、解决冲突。

## 分支到底是什么

我以前以为分支是把整个项目复制一份，所以一直觉得它很重。后来才搞懂：分支只是一个指向某次提交的指针，轻得几乎没有成本。`main` 也是一个指针，你在哪个分支上提交，哪个指针就往前挪一格。开一条 `feature/xxx` 分支，意思就是「从现在这个位置出发，另起一条线去试，试坏了把指针删掉就行，`main` 纹丝不动」。

这个心智模型对我很关键。以前不敢大改，是因为怕改坏主线；有了分支，实验的成本降到几乎为零，改得再烂也只是删一条线的事。

## 亲手造一次冲突

光看概念记不住，我干脆在一个临时仓库里故意制造冲突：分支和主线改同一行，合并时必然撞上。下面的命令我实际跑过，可以照着敲。

```bash
mkdir git-demo && cd git-demo
git init -b main
git config user.name "your-name"
git config user.email "you@example.com"

# 主线上先有一个初始版本
echo 'title = "旧标题"' > config.txt
git add . && git commit -m "init"

# 开一条 feature 分支，在上面改标题
git switch -c feature/new-title
echo 'title = "新标题"' > config.txt
git commit -am "feat: 改标题"

# 回到 main，主线也改了同一行
git switch main
echo 'title = "主线标题"' > config.txt
git commit -am "fix: 主线也改标题"

# 合并：同一行被两边改过，必然冲突
git merge feature/new-title
```

合并时 Git 直接报错：`CONFLICT (content): Merge conflict in config.txt`，`Automatic merge failed`。这不是 Git 出了问题，而是它在说「两边都改了同一行，我不知道该听谁的，你来决定」。打开 `config.txt`，里面被塞进了冲突标记：

```text
<<<<<<< HEAD
title = "主线标题"
=======
title = "新标题"
>>>>>>> feature/new-title
```

读法很简单：`<<<<<<< HEAD` 到 `=======` 之间是当前分支（`main`）的内容，`=======` 到 `>>>>>>> feature/new-title` 之间是要合并进来的分支内容。解决冲突就是把文件改成你最终想要的样子，并删掉所有标记。我决定用新标题，再补一个确认后缀：

```bash
echo 'title = "新标题（已确认）"' > config.txt
git add config.txt
git commit -m "merge: 解决标题冲突"
git log --oneline --graph --all
```

最后这条 `--graph` 命令是我的心头好，它把提交历史画成图，能清楚看到线在哪里分叉、又在哪里汇合：

```text
*   merge: 解决标题冲突
|\
| * feat: 改标题
* | fix: 主线也改标题
|/
* init
```

## 几个我踩过才记住的点

第一，冲突标记必须删干净。曾经我改完内容忘了删 `<<<<<<< HEAD` 就提交，文件里留着一行标记，程序直接报错。提交前 `git diff --check` 能帮你发现残留的冲突标记，值得养成习惯。

第二，合并前先确认自己站在哪条分支上。`git merge feature/new-title` 的意思是「把 feature 合进我当前所在的分支」，站错分支合并的方向就反了。敲 merge 之前我现在都会先 `git branch` 看一眼星号在哪。

第三，冲突不可怕，可怕的是拖。分支离主线越久、改动越大，合并时冲突越多。我的做法是分支尽量短命：一个功能一条分支，改完尽快合回去，而不是攒一周再一次性合并。

第四，如果合并到一半发现完全搞砸了，`git merge --abort` 可以回到合并前的状态，重新来过。这个命令给了我很大的安全感——反正能撤销，就敢动手试。

## 我现在的工作流

总结一下我现在给自己定的规矩：`main` 只放能跑的版本；任何新功能、实验性改动先 `git switch -c feature/名字` 开分支；改完提交，切回 `main` 合并；有冲突就打开文件看标记、改成最终版、删标记、提交；最后 `git log --oneline --graph --all` 看一眼图，确认线汇合对了，再删掉用完的分支。

说到底，分支解决的不是技术问题，是心理问题：它让我敢改代码。以前在 `main` 上改东西像走钢丝，现在像在草稿纸上写——写坏了撕掉重来，主线那张正稿一直干干净净。
