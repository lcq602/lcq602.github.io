---
title: "Agent 入门：不用框架，我用一个循环写懂了 ReAct"
date: 2026-12-26T09:30:00+08:00
description: "之前总觉得 Agent 很神秘，今天不用任何框架，亲手写一个思考—行动—观察的循环，才发现它本质上就是个 while。"
categories:
  - 学习
tags:
  - 大模型
  - Agent
  - ReAct
  - Python
image: "/img/posts/learning-agent-react-loop/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

之前学工具调用的时候，我以为那就是 Agent 了：模型说要查天气，我的代码去查，再把结果喂回去。后来发现不对——那只是一轮。真正的 Agent 是模型自己决定下一步干什么、干完再决定下一步，直到它觉得任务完成了为止。

这个模式有个名字叫 ReAct，Reasoning + Acting。说白了就是三步循环：**思考**（我现在该干什么）→ **行动**（调用某个工具）→ **观察**（工具返回了什么），然后带着观察结果再思考一轮。

## 先把框架放一边

LangChain 里有现成的 Agent 封装，但我今天故意不用。原因是封装太厚，出了问题我根本不知道是哪一层在转。先用最笨的办法写一遍，理解了再用框架，心里才有底。

为了不依赖真实的模型接口，我先写了一个假的"大脑"模拟模型决策。重点不是它多聪明，而是循环本身怎么转：

```python
# 用一个假的"大脑"模拟大模型决策，重点看循环本身怎么转
def fake_llm(messages):
    last = messages[-1]["content"]
    if "观察" not in last and len(messages) == 1:
        return {"action": "calculator", "args": {"expr": "128 * 46"}}
    if "5888" in last:
        return {"action": "finish", "answer": "128 × 46 = 5888"}
    return {"action": "finish", "answer": "我算不出来"}

def calculator(expr):
    return eval(expr, {"__builtins__": {}}, {})  # 演示用，生产环境别这么写

TOOLS = {"calculator": calculator}

def run_agent(question, max_steps=5):
    messages = [{"role": "user", "content": question}]
    for step in range(1, max_steps + 1):
        decision = fake_llm(messages)
        print(f"第 {step} 步决策: {decision}")
        if decision["action"] == "finish":
            return decision["answer"]
        tool = TOOLS[decision["action"]]
        result = tool(**decision["args"])
        messages.append({"role": "tool", "content": f"观察: {result}"})
    return "超过最大步数，强制停止"

print(run_agent("128 乘以 46 等于多少？"))
```

跑出来是这样：

```text
第 1 步决策: {'action': 'calculator', 'args': {'expr': '128 * 46'}}
第 2 步决策: {'action': 'finish', 'answer': '128 × 46 = 5888'}
128 × 46 = 5888
```

第一步模型决定用计算器，第二步它看到观察结果 5888，判断任务完成，输出 finish。整个 Agent 就这么点东西。

## 三个我之前没想清楚的点

**第一，观察结果要塞回消息列表。** 模型本身没有记忆，它每一轮能看到的只有你喂给它的 messages。所以工具结果必须以某种形式追加进去，下一轮它才知道刚才发生了什么。我以前总以为模型"记得"自己调用过工具，其实是我帮它记的。

**第二，必须有最大步数。** 如果模型陷入死循环——反复调用同一个工具、永远不说 finish——没有上限的话它会一直烧 token。`max_steps=5` 看着不起眼，但这是 Agent 上线前最不能省的一行。真实项目里还要加上超时和单步成本统计。

**第三，finish 也是一种"行动"。** 在我的写法里，结束不是循环自然退出，而是模型主动选择了一个叫 finish 的动作。这个设计的好处是：模型每一步都在做同一种决策——选一个动作——不需要我额外写判断逻辑。框架里的 Agent 基本也是这个思路，只是把 finish 换成了"不再调用工具就直接回复"。

## 换成真模型要改哪里

把 `fake_llm` 换成真实接口调用就行：把 messages 和工具清单发过去，模型返回它想调用的工具和参数（这就是之前学的工具调用），或者直接返回最终答案。循环骨架一行不用动。

这让我对框架的态度变了。以前觉得 LangChain 的 Agent 是个黑盒魔法，现在知道它替我省的是：工具参数校验、消息格式拼装、错误重试、流式输出这些琐碎但容易出错的活。理解了骨架，再用框架就是省事；不理解就用，出问题只能对着文档发呆。

下一步我想把计算器换成查天气和查知识库两个工具，让它自己判断该用哪个，顺便看看它选错工具的时候观察结果怎么把它拉回来。
