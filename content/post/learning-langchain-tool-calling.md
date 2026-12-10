---
title: "LangChain 工具调用：让大模型自己决定查天气还是算数，我终于不用写 if-else 了"
date: 2026-12-10T09:30:00+08:00
description: "给大模型绑定两个工具，让它自己判断该调用哪个、传什么参数，再把结果喂回去生成最终回答——工具调用的完整循环一次跑通。"
categories:
  - 学习
tags:
  - LangChain
  - 大模型
  - Agent
  - Python
image: "/img/posts/learning-langchain-tool-calling/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

之前写 RAG 和结构化输出的时候，我心里一直有个疙瘩：大模型本质上只会「说话」，它不知道今天杭州几度，也算不对三位数的乘法。问它天气，它要么编一个，要么老老实实说不知道。编的那个更可怕，语气还特别自信。

工具调用（Tool Calling）就是来解决这个问题的。思路其实不复杂：我先把几个 Python 函数的「说明书」交给模型——函数叫什么、干什么、要传什么参数。用户提问后，模型不直接回答，而是先判断「这个问题我需要外援吗」，需要的话就回我一条结构化的调用请求，比如「请调用 get_weather，参数 city=杭州」。我的代码真正执行这个函数，把结果塞回对话里，模型再根据结果组织最终回答。

注意这里的分工：模型只负责「决定调哪个、传什么」，真正执行函数的永远是我的代码。它没有手，我是它的手。

## 第一步：把普通函数变成工具

LangChain 里用 `@tool` 装饰器就能把函数注册成工具。关键是 docstring——它不是写给人看的注释，而是模型选工具时唯一的依据。写得含糊，模型就会乱选。

```python
from langchain_core.tools import tool


@tool
def get_weather(city: str) -> str:
    """查询某个城市今天的天气。city 是城市名，如「杭州」。"""
    # 真实项目里这里调天气 API，这里先写死方便演示
    data = {"杭州": "晴，18°C", "北京": "多云，6°C", "上海": "小雨，15°C"}
    return data.get(city, f"没有 {city} 的天气数据")


@tool
def calculator(expression: str) -> str:
    """计算一个数学表达式，如「18*2+5」。只支持加减乘除和括号。"""
    # eval 有风险，生产环境要用 ast 解析；演示先这样，并掐掉内置函数
    return str(eval(expression, {"__builtins__": {}}, {}))
```

两个细节我踩过坑：一是参数必须带类型注解，模型靠它生成参数的 JSON Schema，没写注解它就不知道该传字符串还是数字；二是 docstring 要写清「什么时候用我」，比如 calculator 如果只写「计算器」，模型遇到「18 度翻倍再加 5」这种藏在句子里的计算需求，未必会想起它。

## 第二步：绑定工具，跑通那个循环

把工具绑到模型上之后，核心就是一个循环：调模型 → 看它有没有 tool_calls → 有就执行、把结果以 ToolMessage 塞回去 → 再调模型，直到它给出纯文本回答为止。

```python
from langchain_core.messages import HumanMessage, ToolMessage
from langchain_openai import ChatOpenAI

tools = [get_weather, calculator]
tool_map = {t.name: t for t in tools}

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
llm_with_tools = llm.bind_tools(tools)

messages = [HumanMessage(content="杭州今天天气怎么样？顺便帮我算一下 18*2+5 等于几")]

for _ in range(5):  # 最多转 5 圈，防止模型死循环调用工具
    reply = llm_with_tools.invoke(messages)
    messages.append(reply)

    if not reply.tool_calls:
        print(reply.content)  # 没有工具调用，这就是最终回答
        break

    for call in reply.tool_calls:
        result = tool_map[call["name"]].invoke(call["args"])
        print(f"调用 {call['name']}({call['args']}) -> {result}")
        messages.append(ToolMessage(content=str(result), tool_call_id=call["id"]))
```

跑出来的过程大概是这样：

```text
调用 get_weather({'city': '杭州'}) -> 晴，18°C
调用 calculator({'expression': '18*2+5'}) -> 41
杭州今天晴天，18°C；18*2+5 的结果是 41。
```

让我有点惊喜的是，模型在一轮里就把两个工具都调了——这叫并行工具调用，它自己判断出这两个需求互不依赖。如果问题是「杭州气温的 2 倍加 5 是多少」，它就必须先查天气、拿到 18，再调计算器，循环会自动多转一圈。我什么分支都没写，全是模型在调度。

## 几个我记下来的判断

第一，`tool_call_id` 不能省、不能错。一次回复里可能有多个工具调用，模型靠这个 id 把结果和请求对上号，填错了它会直接报错或者把天气当成计算结果。

第二，循环一定要有上限。模型偶尔会陷入「调了工具、看了结果、又调一次」的怪圈，没有 `range(5)` 这种刹车，一次提问能把 API 额度烧穿。真实项目里还会再加一层总超时。

第三，工具的返回值最好是简短的文本。把整个 API 的 JSON 原样塞回去，模型读得懂，但费 token 还容易抓错重点。先在函数里提炼成一句话，效果明显更稳。

第四，危险操作不要直接做成工具。查天气、算数这种只读工具随便调；但「删文件」「发消息」「下单」这类，至少要在执行前加一道人工确认——模型决定调什么，不等于我同意它调什么。

## 和之前学的几篇串起来

回头看这条线其实很清晰：结构化输出让模型「按格式说话」，工具调用让模型「指挥我干活」，RAG 是把查知识库做成一个特殊的工具，而 MCP 则是把工具的说明书标准化、让不同程序之间能互相借工具。所谓 Agent，说穿了就是这个循环转得足够多圈、工具足够多而已，没有什么魔法。

下一步我想把查天气换成真 API，再给它加一个「查我的博客文章」的工具，看看它能不能自己决定什么时候该翻我的旧笔记。
