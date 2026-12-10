---
title: "Tauri 入门：用 Rust + 网页前端做一个能落盘的桌面便签"
date: 2026-12-05T09:30:00+08:00
description: "学 Rust 做到桌面便签这一步，我换了 Tauri 路线：界面还是我熟悉的 HTML/CSS/JS，存盘这种正经事交给 Rust，前后端只靠一条 invoke 命令传话。"
categories:
  - 学习
tags:
  - Rust
  - Tauri
  - 桌面应用
  - 前端
image: "/img/posts/learning-tauri-desktop-notes/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我学 Rust 的第一个练手项目是桌面便签，一开始走的是纯 Rust 的 egui 路线：界面全用 Rust 代码画，好处是只有一个二进制文件，坏处是调个圆角、换个配色都要重新编译，而且我 CSS 刚学了没几天，手感全在 HTML 那边。于是我换了一条路：Tauri。它的分工很合我胃口——界面用我熟悉的网页写，存盘、读写文件这些正经事交给 Rust，两边只靠一条命令传话。今天这篇就是我把这条路跑通的记录。

## Tauri 到底是什么，先一句话说清

Tauri 是一个用 Rust 写桌面应用的框架：窗口里跑的是系统自带的 WebView（Windows 上是 WebView2），界面就是一个本地网页；Rust 负责"后端"，提供保存、读文件、调系统能力这些操作。对比 Electron，它不把整个 Chromium 打包进去，所以装出来的程序只有几 MB，而不是一百多 MB。对比纯 egui，它的代价是多了一个前端目录，但换来的是我想怎么写界面就怎么写界面——这对刚学完 CSS 的我来说太重要了。

一句话总结我的判断：如果你已经会一点网页，又想学 Rust，Tauri 是最顺的一条路；如果你完全不想碰前端，egui 更直接。

## 第一步：脚手架搭起来

我用官方脚手架，选最轻的 vanilla（纯 HTML/JS，不带框架）：

```bash
npm create tauri-app@latest
# 依次选：项目名 sticky-notes → 包管理器 npm → 模板 Vanilla → 语言 TypeScript/JavaScript 选 JavaScript
cd sticky-notes
npm install
npm run tauri dev
```

`npm run tauri dev` 跑起来后会弹出一个窗口，里面就是 `src/index.html` 的内容。改一行 HTML，窗口里立刻跟着变——这个热重载的手感，和我平时改网页调样式是一样的，学起来没有陌生感。

脚手架生成的目录，真正要动手的只有三处：

```text
sticky-notes/
├── src/                  # 前端：index.html、main.js、styles.css
├── src-tauri/
│   ├── Cargo.toml        # Rust 依赖
│   ├── tauri.conf.json   # 窗口标题、大小等配置
│   └── src/main.rs       # Rust 后端，命令写在这里
└── package.json
```

## 核心手感：前后端只靠"命令"说话

这是 Tauri 里最需要先建立的心理模型：前端和 Rust 后端之间没有 HTTP 接口，只有一条叫 `invoke` 的通道。前端调 `invoke("命令名", { 参数 })`，Rust 那边一个标了 `#[tauri::command]` 的函数就会被执行，结果再原路返回，中间走的全是 JSON。

所以写 Tauri 应用的过程就是：先想清楚"我需要哪几个命令"，再分头实现。我的便签只需要两个命令：`save_notes`（保存全部便签）和 `load_notes`（启动时读回来）。界面上的新增、删除、改文字，全是前端自己的事。

## 后端：Rust 只干两件事，存和读

先在 `src-tauri/Cargo.toml` 里确认依赖，脚手架默认已经带了这三样：

```toml
[dependencies]
tauri = { version = "2", features = [] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

`serde` 是 Rust 里负责"结构体和 JSON 互相转换"的库，没有它，前后端传的 JSON 就对不上。`features = ["derive"]` 的意思是自动帮我生成转换代码，我只需要在结构体上写一行 `#[derive(Serialize, Deserialize)]`。

然后是 `src-tauri/src/main.rs`，这是今天最核心的一段代码。先说一句老实话：我的 Linux 本机缺 GTK 系统库，`cargo check` 会卡在系统依赖装不上（Windows 上走 WebView2，不受影响）；所以我换了个法子验证——先用 `rustfmt` 确认语法能解析，再对照本地缓存的 Tauri 2.13.0 源码逐个核对用到的 API，`#[tauri::command]`、`generate_handler!`、`AppHandle` 的 `path()`、`app_data_dir()`、`Builder::run()` 都对得上：

```rust
// src-tauri/src/main.rs
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

use serde::{Deserialize, Serialize};
use std::fs;
use tauri::{AppHandle, Manager};

#[derive(Debug, Serialize, Deserialize)]
struct Note {
    id: u64,
    text: String,
}

fn notes_path(app: &AppHandle) -> std::path::PathBuf {
    app.path()
        .app_data_dir()
        .expect("找不到应用数据目录")
        .join("notes.json")
}

#[tauri::command]
fn save_notes(app: AppHandle, notes: Vec<Note>) -> Result<(), String> {
    let path = notes_path(&app);
    if let Some(parent) = path.parent() {
        fs::create_dir_all(parent).map_err(|e| e.to_string())?;
    }
    let json = serde_json::to_string_pretty(&notes).map_err(|e| e.to_string())?;
    fs::write(&path, json).map_err(|e| e.to_string())
}

#[tauri::command]
fn load_notes(app: AppHandle) -> Result<Vec<Note>, String> {
    let path = notes_path(&app);
    if !path.exists() {
        return Ok(Vec::new());
    }
    let json = fs::read_to_string(&path).map_err(|e| e.to_string())?;
    serde_json::from_str(&json).map_err(|e| e.to_string())
}

fn main() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![save_notes, load_notes])
        .run(tauri::generate_context!())
        .expect("启动 Tauri 应用失败");
}
```

这里有几个点值得单独拎出来说，都是我一开始没想明白的地方：

**第一，数据存在哪？** `app.path().app_data_dir()` 拿到的是系统给每个应用分配的数据目录，Windows 上一般在 `%APPDATA%\<应用名>\` 下面。好处是我不用自己拼路径，也不用担心用户把程序装在哪；坏处是这个路径在不同系统上不一样，调试的时候想直接找到 `notes.json` 看一眼，得先打印出来。我的建议是：开发阶段先 `println!("{:?}", path)` 看一眼，心里有数了再删掉。

**第二，为什么返回 `Result<_, String>`？** Tauri 的命令出错时要把错误传回前端，而前端只认 JSON。`String` 是最简单的错误类型，`map_err(|e| e.to_string())?` 就是把"文件写失败了"这类 Rust 错误翻译成一句人话，再用 `?` 直接返回。前端拿到错误会进 `catch`，在那里弹个提示就行。

**第三，`load_notes` 里那个 `if !path.exists()`。** 第一次启动时根本还没有 `notes.json`，这时候不应该报错，而应该返回一个空列表，让前端画一个空白的便签板。这个分支看着不起眼，少了它，程序第一次打开就会弹错——我就是在这里翻过一次车。

## 前端：三行 JS 就能把数据存下来

前端的活儿很轻：启动时调一次 `load_notes`，每次改动后调一次 `save_notes`。`src/main.js` 的核心就这几行：

```js
import { invoke } from "@tauri-apps/api/core";

let notes = [];

async function load() {
  notes = await invoke("load_notes");
  render();
}

async function save() {
  await invoke("save_notes", { notes });
}

function addNote() {
  notes.push({ id: Date.now(), text: "" });
  render();
  save();
}
```

注意两个细节：`invoke` 是异步的，必须 `await`，否则 `notes` 拿到的是一个还没兑现的 Promise，界面会画出一片空白；传参数的时候，`{ notes }` 里的键名必须和 Rust 函数的参数名一模一样（这里都是 `notes`），Tauri 是靠名字把 JSON 对到参数上的，名字对不上会直接报"缺参数"，这个报错我第一次看到时愣了半天。

界面本身就是普通网页，我的 `index.html` 里只有一个输入框、一个"新建便签"按钮和一个列表容器，样式全是之前 CSS 课上练过的那套：卡片、圆角、柔和的底色。写 Tauri 最大的好处就在这里——界面上的功夫可以全部复用学网页的那套，不用再学一套 Rust 的 UI 写法。

## 配置：窗口长什么样，改一个 JSON 就行

窗口的标题、大小这些都在 `src-tauri/tauri.conf.json` 里，我的便签窗口是竖长条，适合贴在屏幕边上：

```json
{
  "app": {
    "windows": [
      {
        "title": "我的便签",
        "width": 360,
        "height": 520,
        "resizable": true
      }
    ]
  }
}
```

还有一个新手容易纠结的问题：前端直接读写文件要不要配权限？答案是我的写法不需要——文件读写全在 Rust 那边做，前端只调命令，根本碰不到文件系统。Tauri 2 的权限（capabilities）管的是"前端 JS 直接调系统能力"，比如让网页 JS 自己读文件、弹通知，那才需要去 `capabilities/default.json` 里开权限。我的原则是：能放 Rust 里做的事就放 Rust 里做，前端保持"只能调命令"，权限问题自然就少了。

## 三个我差点踩的坑

**坑一：改了 Rust 代码，窗口没变化。** 前端改完是热重载，Rust 改完必须重启 `npm run tauri dev`，因为 Rust 要重新编译。我第一次改完 `main.rs` 在窗口前等了半天，以为写错了，其实是根本没重新编译。记住：前端热更新，Rust 要重启。

**坑二：Windows 上跑不起来，提示缺 WebView2。** Tauri 在 Windows 上依赖系统自带的 WebView2，Win10/Win11 一般都预装了；如果是在比较老的系统或者精简版上，会弹一个让装运行时的提示，装上就行。这是 Tauri 包体小的代价：它把浏览器的部分借给了系统，系统没有就得补一个。

**坑三：发布之前先想好应用名。** `notes.json` 存的路径里带应用名，发布命令是 `npm run tauri build`，打出来的安装包名字、数据目录名字都从 `tauri.conf.json` 里的 `productName` 来。名字起晚了再改，旧数据就找不到了——我现在的习惯是脚手架那一步就把名字定死。

## 写完之后，我对 Tauri 的判断

跑通之后，我的便签已经能用了：新建、编辑、关掉重开，内容都在，安装包只有几 MB。回头看，Tauri 对我这种"会一点网页、正在学 Rust"的人确实友好：界面那头全是已知的东西，Rust 这头一次只学两个命令、一个结构体、一次文件读写，步子够小，不会一下子被两边的陌生感夹击。

当然它也不是没有代价：前端和 Rust 之间隔着一层 JSON，传复杂数据时要多想一步类型对不对得上；Rust 一改就要重新编译，迭代速度比纯网页慢一拍。但对我来说这笔交易是划算的——我学 Rust 本来就是为了写出能真正留在电脑上的东西，而不是只在终端里打印 Hello World。下一步我想试的是系统托盘：把便签收进托盘图标，点一下才弹出来，那就真像一个"一直在"的工具了。
