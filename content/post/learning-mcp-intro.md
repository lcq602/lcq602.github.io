---
title: "MCP 入门：不用装任何库，我用 60 行 Python 给大模型接了一个查天气工具"
date: 2026-12-06T09:30:00+08:00
description: "总听人说 MCP 是大模型的 USB-C，我一直没搞懂它到底简化了什么。于是我不装任何库，只用 Python 标准库手写了一个最小 MCP 服务器，跑通握手、列工具、调工具三步，才算真正明白了。"
categories:
  - 学习
tags:
  - MCP
  - 大模型应用
  - Python
  - JSON-RPC
image: "/img/posts/learning-mcp-intro/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

前阵子我用 LangChain 给大模型接 RAG、接工具调用的时候，心里一直有个疙瘩：每接一个新工具，我就要写一套胶水代码——模型怎么知道这个工具存在、参数长什么样、结果怎么传回来，全是我在中间翻译。工具一多，翻译层就越来越乱。后来总听人说 MCP 是"大模型界的 USB-C"，我第一反应是不信：协议名字起得再好听，最后不还是要写代码吗？

于是我决定不看二手教程，直接动手：不装任何第三方库，只用 Python 标准库，手写一个最小的 MCP 服务器，跑通一次完整流程，看看它到底简化了什么。这篇就是这次动手的过程记录，代码都是我本地实际跑通过的。

## MCP 到底是什么，先一句话说清

MCP（Model Context Protocol）是 Anthropic 在 2024 年 11 月推出的开放协议，干的事就一件：**规定大模型应用和外部工具之间怎么"对话"**。没有它之前，每个大模型应用接每个工具都要单独写一套对接方式，是 M×N 的组合爆炸；有了它，工具只要按 MCP 的规矩暴露自己，任何支持 MCP 的应用都能直接用，变成 M+N。

那个"USB-C"的比喻，我觉得有一半是对的：对的地方在于，它确实把"插口"统一了；不对的地方在于，USB-C 插上就能用，MCP 插上之后，模型能不能调对工具，还得看工具描述写得清不清楚——这一点后面会讲到。

## 三个角色，别搞混

MCP 里有三个角色，我一开始总把后两个弄混：

- **Host（宿主）**：你用的那个大模型应用，比如 Claude Desktop、Cursor，或者我自己写的 LangChain 程序。它是"大脑"待的地方。
- **Client（客户端）**：Host 内部的一个连接器，一个 Host 可以同时连多个 Server，每个 Server 配一个 Client。它是"传话的人"。
- **Server（服务器）**：真正提供工具的那一端，比如一个查天气的程序、一个读本地文件的程序。它是"干活的人"。

数据流是这样的：你在 Host 里问一句"北京今天天气怎么样"，Host 把问题和可用工具列表一起交给大模型；大模型决定调用 `get_weather` 这个工具，Client 把调用请求发给 Server；Server 执行完把结果还回来，Host 再把结果喂给大模型，让它组织成一句人话回答你。大模型本身从来不直接碰工具，它只负责"决定调哪个"，执行永远在 Server 那边。

## 传输方式：本地练手选 stdio

MCP 的 Server 和 Client 之间有两种连接方式：**stdio**（标准输入输出）和 **Streamable HTTP**（走 HTTP）。远程服务用 HTTP，本地工具用 stdio——Server 就是你电脑上的一个进程，Client 启动它，两边通过 stdin/stdout 一行一行传 JSON 消息。

我练手就选 stdio，理由很实际：不用起服务、不用配端口、不用管鉴权，一个 Python 文件就能跑。而且 stdio 有个好处是隔离性好，Server 进程挂了只影响这一个工具，不会拖垮整个应用。

## 协议的本质：JSON-RPC 2.0

剥开所有概念，MCP 底下就是 **JSON-RPC 2.0**：一行一个 JSON 对象，有 `method`、`params`、`id` 字段；Server 回 `result` 或者 `error`。整个"协议"其实就是约好了几个方法名：

1. `initialize`：Client 先自报家门（我支持哪个协议版本），Server 回自己的名字和能力。这一步叫"握手"，谈不拢版本就没法往下走。
2. `notifications/initialized`：Client 告诉 Server"握手完了，可以开始了"。注意这是 notification，没有 `id`，Server 不用回。
3. `tools/list`：Client 问"你有哪些工具"，Server 把工具名、描述、参数结构（JSON Schema）一次性报上来。
4. `tools/call`：Client 说"调一下 `get_weather`，参数是北京"，Server 执行并返回结果。

明白这四步之后，MCP 就没什么神秘的了。下面就是我写的最小实现。

## 动手：60 行纯标准库 MCP 服务器

我特意不用官方的 `mcp` Python SDK，就是想验证一件事：协议本身是不是真的这么简单。代码如下，保存为 `mcp_server.py`，只依赖 `json` 和 `sys`：

```python
"""最小 MCP 服务器：纯标准库，JSON-RPC over stdio，零依赖。

实现 MCP 协议最小子集：initialize / tools/list / tools/call。
工具 get_weather 返回演示数据（写明是假数据，别当真天气用）。
"""
import json
import sys

WEATHER = {
    "北京": "晴，-2°C 到 7°C，北风 3 级",
    "上海": "多云，4°C 到 11°C，东风 2 级",
    "深圳": "晴，15°C 到 23°C，东北风 2 级",
}


def reply(result=None, error=None, req_id=None):
    msg = {"jsonrpc": "2.0", "id": req_id}
    if error is not None:
        msg["error"] = error
    else:
        msg["result"] = result
    sys.stdout.write(json.dumps(msg, ensure_ascii=False) + "\n")
    sys.stdout.flush()


def handle(msg):
    method, req_id = msg.get("method"), msg.get("id")
    if method == "initialize":
        reply({
            "protocolVersion": "2024-11-05",
            "capabilities": {"tools": {}},
            "serverInfo": {"name": "mini-weather", "version": "0.1.0"},
        }, req_id=req_id)
    elif method == "notifications/initialized":
        pass  # 通知，无需回复
    elif method == "tools/list":
        reply({"tools": [{
            "name": "get_weather",
            "description": "查询指定城市的今日天气（演示数据）",
            "inputSchema": {
                "type": "object",
                "properties": {"city": {"type": "string", "description": "城市名，如 北京"}},
                "required": ["city"],
            },
        }]}, req_id=req_id)
    elif method == "tools/call":
        args = msg.get("params", {}).get("arguments", {})
        city = args.get("city", "")
        text = WEATHER.get(city, f"没有 {city} 的演示数据，目前只支持北京、上海、深圳")
        reply({"content": [{"type": "text", "text": f"{city}今日天气：{text}"}]}, req_id=req_id)
    else:
        reply(error={"code": -32601, "message": f"未知方法: {method}"}, req_id=req_id)


for line in sys.stdin:
    line = line.strip()
    if line:
        handle(json.loads(line))
```

有三个细节我写的时候特意注意了：一是每次回复后必须 `flush`，不然 Client 那边会一直等不到输出，stdio 模式下这是最常见的卡死原因；二是 `notifications/initialized` 没有 `id`，收到就直接跳过，不能回消息；三是天气数据我故意写死成一本小字典，并且在描述里写明是演示数据——练手阶段先把"协议跑通"和"数据真实"分开，别一上来就去接真实天气 API，那是另一个问题。

## 实测：用管道假装自己是 Client

没有现成的 Client 也没关系，MCP 走 stdio 的好处就是能用 shell 管道直接冒充 Client。我用 `printf` 一次喂了五条消息：握手、初始化通知、列工具、调一次北京、再调一次不在字典里的东京：

```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test-client","version":"0.1"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_weather","arguments":{"city":"北京"}}}' \
  '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"get_weather","arguments":{"city":"东京"}}}' \
  | python3 mcp_server.py
```

真实输出如下（我原样贴出来，一行是一条回复）：

```json
{"jsonrpc": "2.0", "id": 1, "result": {"protocolVersion": "2024-11-05", "capabilities": {"tools": {}}, "serverInfo": {"name": "mini-weather", "version": "0.1.0"}}}
{"jsonrpc": "2.0", "id": 2, "result": {"tools": [{"name": "get_weather", "description": "查询指定城市的今日天气（演示数据）", "inputSchema": {"type": "object", "properties": {"city": {"type": "string", "description": "城市名，如 北京"}}, "required": ["city"]}}]}}
{"jsonrpc": "2.0", "id": 3, "result": {"content": [{"type": "text", "text": "北京今日天气：晴，-2°C 到 7°C，北风 3 级"}]}}
{"jsonrpc": "2.0", "id": 4, "result": {"content": [{"type": "text", "text": "东京今日天气：没有 东京 的演示数据，目前只支持北京、上海、深圳"}]}}
```

数一下：发了五条消息，回了四条——`notifications/initialized` 那条没有回，正好验证了我前面说的"通知不用回"。`tools/list` 正确报出了工具和参数结构，北京查到了，东京给了兜底文案而不是报错。协议这一步，算是亲手跑通了。

## 接进真正的应用：以 Claude Desktop 为例

Server 能跑之后，接进 Host 只剩一个配置。Claude Desktop 的配置文件里加一段，告诉它"启动这个命令来跑我的 Server"：

```json
{
  "mcpServers": {
    "mini-weather": {
      "command": "python3",
      "args": ["/绝对路径/mcp_server.py"]
    }
  }
}
```

配好重启 Claude Desktop，问一句"北京今天天气怎么样"，它就会自己决定调 `get_weather`，把结果组织成回答。这段配置我没有在本地实测 Claude Desktop（我平时主要用自己的 LangChain 程序），所以只把它当作"标准接法"记在这里——Server 这一侧我已经验证过，Host 侧的接线方式按官方文档走，逻辑是一样的。

## 我的判断：它简化了什么，又没简化什么

跑通之后，我对 MCP 的看法比动手前具体多了。

它真正简化的，是**工具的"自我介绍"方式**。以前我每接一个工具，都要手写一段"这个工具是干嘛的、参数是什么"的描述喂给模型，还要处理模型返回的调用格式；现在工具自己用 `tools/list` 把名字、描述、JSON Schema 报上来，Host 直接转交给模型，格式是协议定死的，不用我再翻译。工具越多，省的胶水代码越多——这就是它值钱的地方。

但它没有简化的，是**工具描述本身的质量**。模型调不调得对，全看 `description` 和参数说明写得清不清楚。我这次 `get_weather` 的描述只有一句话，模型大概率能调对；但如果工具是"查我本地笔记里上周三开会定的三件事"，描述里不写清楚"按日期过滤、只返回决议类内容"，模型就可能传错参数。MCP 统一了插口，但没法替你把说明书写真。

还有一个坑是我动手前没意识到的：**stdio 的 Server 跑在你本地，就等于给了模型一个能动真格的执行入口**。查天气没事，但如果你的 Server 能删文件、能调你账号的 API，那模型一次调错工具就可能造成真实损失。所以给 MCP Server 加权限边界——比如只读目录、操作前要确认——不是"以后再说"的优化，是接第一个真工具之前就该想好的事。

## 下一步我想做的

这次只跑通了"工具"这一类。MCP 其实还有 Resources（让模型直接读某份数据，比如读一份文件）和 Prompts（预置好的提示词模板）两种能力，我还没碰。下一步我想把我之前做的 RAG 问答机器人包成一个 MCP Server：工具就一个，叫 `search_notes`，参数是问题，返回我笔记库里最相关的三段。这样我自己的知识库就能被任何支持 MCP 的应用直接调用，不用再为每个应用写一遍接入代码——这才是我学 MCP 最初想解决的那个疙瘩。

一句话总结今天的收获：MCP 不是什么魔法，就是一套约好的 JSON 对话格式；但正是这套格式，让"给大模型接工具"从每次手写胶水，变成了工具自己报上名来。先从 60 行跑通它，再去想它能接什么，这条路我觉得走对了。
