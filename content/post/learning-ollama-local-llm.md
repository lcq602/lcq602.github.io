---
title: "Ollama 入门：把大模型装进自己的电脑，断网也能聊"
date: 2026-12-22T09:35:00+08:00
description: "用 Ollama 在本地跑一个 7B 量化模型：一条命令拉模型，再用 20 行 Python 调它的 HTTP 接口，顺便搞懂量化为什么能把十几 GB 压到四五 GB。"
categories:
  - 学习
tags:
  - 大模型
  - Ollama
  - 本地部署
  - Python
image: "/img/posts/learning-ollama-local-llm/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

之前写 RAG、工具调用，用的都是云端 API：要注册、要绑卡、按 token 扣费，网络一抖就超时。这周我想试试另一条路——把模型直接装进自己的电脑里。查了一圈，Ollama 是目前对新手最友好的方案：它把模型下载、量化权重管理、推理引擎、HTTP 接口全打包了，我只需要记三条命令。

## 三条命令，先跑起来再说

装好 Ollama 之后，拉一个模型就是一句话：

```bash
ollama pull qwen2.5:7b   # 下载模型，约 4.7GB
ollama run qwen2.5:7b    # 直接在终端里对话
ollama list              # 看本地装了哪些模型
```

我选 qwen2.5:7b 的理由很实际：中文效果在同尺寸里靠前，7B 参数量化后不到 5GB，普通笔记本的内存就装得下。第一次 `run` 的时候它会把模型加载进内存，稍等几秒就能打字聊天了。拔掉网线再问它问题，照样回答——那一刻的感觉很奇妙，模型是真的在我的机器上"思考"，不是在等某个远方服务器回话。

## 量化：为什么 7B 模型只要 4.7GB

这里有个我一直没算清的账：7B 是 70 亿个参数，如果每个参数用 16 位浮点（FP16）存，就是 70 亿 × 2 字节 = 14GB，普通电脑根本装不下。但下载下来的文件只有 4.7GB，差了三倍。

答案是量化（quantization）：把每个参数从 16 位压到 4 位左右。70 亿 × 0.5 字节 ≈ 3.5GB，再加上一些没被压缩的部分，正好对上 4.7GB。代价是精度损失——参数被"四舍五入"得更粗糙了，模型会变笨一点。但实践中 4 位量化（常见的 Q4_K_M 格式）掉的智力很少，换来的却是能在消费级硬件上跑。我的理解是：量化本质上是在用一点点准确率，换三倍的体积缩小，这笔买卖对个人用户太划算了。

## 用 Python 调它：其实就是个本地 HTTP 服务

Ollama 启动后会在本机 11434 端口开一个 HTTP 服务，接口长得和 OpenAI 的很像。不用装任何库，标准库就能调：

```python
import json
import urllib.request

def chat(messages, model="qwen2.5:7b"):
    payload = json.dumps({
        "model": model,
        "messages": messages,
        "stream": False,          # 先关流式，一次性拿完整回复
    }).encode()
    req = urllib.request.Request(
        "http://127.0.0.1:11434/api/chat",
        data=payload,
        headers={"Content-Type": "application/json"},
    )
    with urllib.request.urlopen(req, timeout=120) as resp:
        return json.loads(resp.read())["message"]["content"]

history = [{"role": "system", "content": "你是一个简洁的助手，回答不超过三句话。"}]
history.append({"role": "user", "content": "用一句话解释什么是量化。"})
reply = chat(history)
print("助手:", reply)
history.append({"role": "assistant", "content": reply})  # 把回复塞回历史，才能多轮对话
```

几个我踩过才记住的点：

- `messages` 的格式和云端 API 一模一样（system/user/assistant 三种角色），所以之前写 LangChain 时的对话管理经验可以直接搬过来。
- 模型本身没有记忆，多轮对话靠的是我每次把整个 `history` 重新发过去——和调云端 API 时完全一样，本地跑并不会让它"记住"你。
- `timeout` 要给足。本地推理速度取决于硬件，7B 模型在 CPU 上一秒可能只吐十几个字，超时设太短会误杀正常请求。

## 本地模型适合什么，不适合什么

跑了几天，我的判断是这样的。适合：练手实验（改提示词、试 RAG 流程，不心疼 token 费）、处理不想上传云端的内容（自己的笔记、日记）、离线场景。不适合：需要最强推理能力的任务——7B 和云端旗舰模型的差距还是实打实的，复杂逻辑题它会一本正经地答错；还有高并发，本地服务同时处理两个请求就明显变慢。

所以我的分工是：日常开发调试用本地模型，免费、快、随便折腾；正式功能需要质量兜底时再切云端 API。反正接口长得差不多，切换成本就是改个地址和模型名。下一步我想把之前 RAG 那篇的知识库接到本地模型上，看看一个完全离线的问答机器人能做到什么程度。
