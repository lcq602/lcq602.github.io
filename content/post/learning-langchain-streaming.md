---
title: "LangChain 流式输出：第一个字先出来，等待感就没了一大半"
date: 2026-12-18T09:30:00+08:00
description: "模型生成整段回答要等好几秒，流式输出让第一个字先到。记一下 .stream() 的用法、首字耗时怎么量，以及我踩过的 flush 坑。"
categories:
  - 学习
tags:
  - LangChain
  - 大模型应用
  - Python
  - 流式输出
image: "/img/posts/learning-langchain-streaming/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我最早写的聊天小工具是这么工作的：用户问一句，程序转圈好几秒，然后一整段回答「啪」地全砸出来。功能上没毛病，体感上很差——那几秒里用户根本不知道它是死了还是在想。

后来用 ChatGPT 那种逐字往外蹦的界面用惯了，我才意识到：大模型本来就是一个 token 一个 token 生成的，**等整段生成完再发，是我自己的代码把体验做差了**。今天把流式输出这件事捋一遍。

## 核心区别：invoke 等全部，stream 边生成边给

LangChain 里调用模型主要有两种方式：

- `model.invoke(question)`：阻塞等模型把整段话说完，一次性返回完整结果。
- `model.stream(question)`：返回一个迭代器，模型每生成一小块（chunk），就先把这一块递给你。

总生成时间其实没变，甚至流式还要多一点点开销。变的只是**用户看到第一个字的时刻**——业内管这叫首字耗时（TTFT，Time To First Token）。做聊天产品时，这个数字往往比总耗时更影响体感：第一个字 0.3 秒出来，用户就安心了；干等 5 秒再全出来，他已经想刷新页面了。

## 先用假模型把机制跑通

真实调用要花 API 额度，所以我先写了个模拟版：一个生成器逐字 yield，消费端逐字打印并量首字耗时。这段我本地实际跑过，首字 0.02 秒、总共 0.66 秒。

```python
import time

def fake_model_stream(question):
    # 模拟大模型逐 token 返回；真实项目里换成 model.stream(question)
    answer = "流式输出的本质，是不等整段话生成完，先把已经生成的那部分发给用户。"
    for ch in answer:
        time.sleep(0.02)
        yield ch

start = time.time()
first_at = None
parts = []
for chunk in fake_model_stream("什么是流式输出？"):
    if first_at is None:
        first_at = time.time() - start
    print(chunk, end="", flush=True)  # flush 很关键，否则攒在缓冲区里
    parts.append(chunk)

print(f"\n首字耗时 {first_at:.2f}s，总耗时 {time.time()-start:.2f}s，共 {len(''.join(parts))} 字")
```

三个细节值得记：

1. **`flush=True` 不能省。** 这是我踩过的坑：不加 flush，Python 会把输出攒在缓冲区里，字还是一坨一坨出来的，看起来跟没做流式一样。服务端往前端推的时候同理，每一块都要真正发出去，不能被中间层攒着。
2. **parts 要自己攒。** 流式拿到的是碎片，如果后面还要把完整回答存进对话历史（记得住上下文那个版本就需要），得一边显示一边拼。`''.join(parts)` 就是最终全文。
3. **chunk 不保证是一个字。** 真实模型返回的 chunk 可能是半个词、一个词、甚至几个词，取决于服务商。代码里别假设粒度，按「来一块显示一块」写最稳。

## 换成真模型只差一行

机制跑通后，换成 LangChain 的真实调用，消费端代码几乎不用改：

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI(model="gpt-4o-mini", streaming=True)

parts = []
for chunk in model.stream("用三句话解释什么是流式输出"):
    text = chunk.content  # 每个 chunk 是一小段文本
    print(text, end="", flush=True)
    parts.append(text)

full_answer = "".join(parts)  # 存历史、落库都用这个
```

注意 `chunk` 不是纯字符串，是个消息对象，文本在 `.content` 里。第一次写的时候我直接 print(chunk)，屏幕上滚出来一堆带元数据的对象，还以为模型抽风了。

## 什么时候不该用流式

流式也不是无脑开。我自己的判断：

- **给人看的聊天界面：开。** 体感差距巨大。
- **程序自己消费的结构化输出：不开。** 比如让模型返回 JSON 再解析，碎片拼一半是没法解析的，老老实实 invoke 等完整结果。之前写结构化输出那篇就是这种情况。
- **批量离线任务：不开。** 没人盯着看，流式只增加代码复杂度。

还有一个边界情况：流到一半断了怎么办。invoke 失败就是整体失败、重试就行；流式是「已经给用户看了一半」再失败，界面上得有个说法——保留已生成的部分并标注中断，比直接清空友好。这个我还没在自己的项目里认真处理，先记在这里，算是欠账。

## 小结

流式输出不加速模型，它加速的是「用户确认它活着」的速度。`model.stream()` 拿迭代器、逐块 flush 出去、同时攒一份全文存历史，就这三步。下一个想搞的是把这条流接到网页上——服务端用 SSE（Server-Sent Events）往浏览器推，前端逐字渲染，那才是完整的一条链。
