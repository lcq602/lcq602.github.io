---
title: "Python 类型注解：给函数写清楚入参和返回值，编辑器终于能提前拦住我了"
date: 2026-12-11T09:35:00+08:00
description: "从 def greet(name: str) -> str 开始，搞懂 list[str]、X | None 和 dataclass，类型注解不改变运行结果，却能让错误在写的时候就暴露。"
categories:
  - 学习
tags:
  - Python
  - 类型注解
  - dataclass
image: "/img/posts/learning-python-type-hints/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

以前写 Python，我最怕的不是报错，而是**不报错、但结果不对**。

比如一个函数本来应该接收字符串，我顺手传了个整数进去，Python 一声不吭地往下跑，等到三层调用之后才在某个拼接的地方炸开。回头找问题的时候，我得把整条调用链重新捋一遍——到底是谁把类型传错了？

今天认真学了类型注解（type hints），才发现它解决的正是这个问题：不是让 Python 变成 Java 那样的强类型语言，而是**把“我心里默认的类型”写到代码表面上**，让编辑器和检查工具替我提前看一眼。

## 最基础的写法：参数和返回值

```python
def greet(name: str) -> str:
    return "Hello, " + name
```

`name: str` 是说参数应该是字符串，`-> str` 是说返回值是字符串。就这么简单。但要注意一个关键事实：**运行时 Python 根本不检查它**。你传个整数进去，注解不会拦你，该报错还是在拼接那一行报错。

那注解的价值在哪？在写代码的阶段。编辑器看到 `greet(123)` 会直接标红；用 mypy 这类工具扫一遍项目，也能把这类传错类型的地方列出来。等于把“运行时才发现的错误”提前到“写的时候就发现”，这对我这种经常隔几天回来改自己代码的人特别友好——注解就是写给未来的自己的说明书。

## 容器要写清里面装什么

光写 `list` 其实没什么信息量，关键是写清列表里装的是什么：

- `list[str]`：字符串列表
- `dict[str, int]`：键是字符串、值是整数的字典
- `list[Todo]`：装待办事项对象的列表

Python 3.9 之后可以直接这样写，不用再从 `typing` 里导入 `List`、`Dict` 那些大写版本。我之前看老教程一直抄 `from typing import List`，现在知道那是旧写法，新项目直接用小写内置类型就行。

## 可能为空，就老实写 `| None`

这是我今天觉得最有用的一个点。以前写“查找”类函数，找不到就返回 `None`，但函数签名上完全看不出来，调用的人很容易忘记判空，直接拿返回值去访问属性，然后喜提 `AttributeError`。

写成 `Todo | None` 之后，签名本身就在提醒：**这个函数可能返回空，你必须处理**。编辑器甚至会追着你——没判空就用，它就标黄。

## 完整例子：待办清单

把上面几样拼起来，再配上 `dataclass`（自动生成 `__init__` 和 `__repr__` 的装饰器，写数据类不用再手写样板代码），就是一段我实际跑通的代码：

```python
from dataclasses import dataclass

@dataclass
class Todo:
    title: str
    done: bool = False
    tags: list[str] | None = None

def summarize(todos: list[Todo]) -> dict[str, int]:
    total: int = len(todos)
    finished: int = sum(1 for t in todos if t.done)
    return {"total": total, "finished": finished, "pending": total - finished}

def find_first(todos: list[Todo], keyword: str) -> Todo | None:
    for todo in todos:
        if keyword in todo.title:
            return todo
    return None

todos = [Todo("写博客", True, ["学习"]), Todo("复习 408"), Todo("跑步", True)]
print(summarize(todos))
print(find_first(todos, "408"))
print(find_first(todos, "不存在"))
```

输出是：

```text
{'total': 3, 'finished': 2, 'pending': 1}
Todo(title='复习 408', done=False, tags=None)
None
```

几个细节值得记一下：

1. `dataclass` 里带默认值的字段要放在没默认值的后面，和普通函数参数的规则一样。`title` 没默认值，所以排第一。
2. `tags: list[str] | None = None` 这种“可选字段”非常常见，用 `None` 当默认值，而不是用空列表 `[]`——可变默认值是 Python 的经典坑，所有实例会共享同一个列表。
3. 变量也可以加注解，比如 `total: int = len(todos)`。不过这种一眼能看出来的，我一般不写，写多了反而啰嗦。注解应该用在**函数边界**上：参数、返回值、类字段，那里才是信息最容易丢失的地方。

## 我的判断

类型注解不是给所有代码都加。写个几十行的一次性脚本，加注解纯属自找麻烦；但只要代码要活过一周、或者要被别人（包括一周后的我）调用，函数签名上的注解就是性价比最高的文档——它不会像注释那样写着写着就和代码对不上，因为编辑器和 mypy 会一直盯着它。

下一步我打算在自己的小项目里跑一次 mypy，看看它能挑出多少我以前没注意到的类型问题。估计不会少。
