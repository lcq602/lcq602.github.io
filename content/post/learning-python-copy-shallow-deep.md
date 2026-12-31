---
title: "Python 浅拷贝与深拷贝：改了副本，原列表也跟着变，我才搞懂引用"
date: 2026-12-31T09:30:00+08:00
description: "赋值不是拷贝，浅拷贝只复制最外层，深拷贝才连嵌套对象一起复制——我用一个字典把三种情况一次跑清。"
categories:
  - 学习
tags:
  - Python
  - 浅拷贝
  - 深拷贝
image: "/img/posts/learning-python-copy-shallow-deep/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我以前一直觉得，`b = a` 就是把 `a` 复制了一份给 `b`。直到有一次，我改了「副本」里的一个列表，原数据也跟着变了，排查了半天才发现：从头到尾根本就没有副本，只有一个对象、两个名字。

今天把这件事彻底跑一遍。Python 里跟「复制」有关的其实是三件事：赋值、浅拷贝、深拷贝，区别全在「到底复制了几层」。

## 赋值：只是多了一个名字

`alias = original` 不会产生新对象，`alias` 和 `original` 指向内存里同一个字典。通过任何一个名字改它，另一个名字看到的都是改完的样子。这不是 bug，这是 Python 变量的本质：变量是贴在对象上的标签，不是装东西的盒子。

## 浅拷贝：复制最外层，里面还是共享的

`copy.copy()` 会新建一个外层对象，但里面的嵌套对象（比如字典里的列表）仍然是原来那一份，两个外层对象共用它。所以改外层的键互不影响，往嵌套列表里 `append` 却会两边都变。

列表切片 `rows[:]`、`list(rows)`、`dict(d)` 也都是浅拷贝，这是最容易踩的坑：你以为复制了，其实只复制了第一层。

## 深拷贝：连嵌套对象一起复制

`copy.deepcopy()` 会递归地把所有嵌套对象都复制一份，得到一个和原对象完全独立的副本。代价是慢一些、占内存多一些，所以我现在的判断是：数据是扁平的（只有数字、字符串）用浅拷贝就够；只要里面嵌了列表或字典、且之后要改它，就老老实实深拷贝。

## 一次跑清三种情况

```python
import copy

original = {"name": "qiu", "tags": ["python", "408"]}
alias = original          # 不是拷贝，只是多了一个名字
shallow = copy.copy(original)
deep = copy.deepcopy(original)

alias["name"] = "改名了"
shallow["tags"].append("blog")
deep["tags"].append("only-deep")

print("original:", original)
print("shallow :", shallow)
print("deep    :", deep)
print("alias is original:", alias is original)
print("shallow tags is original tags:", shallow["tags"] is original["tags"])
print("deep tags is original tags:", deep["tags"] is original["tags"])

# 列表切片也是浅拷贝
rows = [[1, 2], [3, 4]]
copied = rows[:]
copied[0].append(99)
print("rows after copied[0].append:", rows)
```

实际运行输出：

```text
original: {'name': '改名了', 'tags': ['python', '408', 'blog']}
shallow : {'name': 'qiu', 'tags': ['python', '408', 'blog']}
deep    : {'name': 'qiu', 'tags': ['python', '408', 'only-deep']}
alias is original: True
shallow tags is original tags: True
deep tags is original tags: False
rows after copied[0].append: [[1, 2, 99], [3, 4]]
```

几个细节值得盯着看：

- `original` 的 `name` 变成了「改名了」，因为 `alias` 和它就是同一个对象；但 `shallow` 和 `deep` 的 `name` 还是 `qiu`，说明拷贝那一刻外层确实是独立的。
- `original` 的 `tags` 里多了 `blog`——这是往 `shallow` 的列表里加的，因为两者的 `tags` 是同一个列表（`is` 判断为 `True`）。
- `deep` 的 `tags` 里只有 `only-deep`，没被 `blog` 污染，也没污染别人，这才是真正的独立副本。
- 最后的二维列表最直观：`copied = rows[:]` 后往 `copied[0]` 里加 99，`rows` 也变成了 `[[1, 2, 99], [3, 4]]`。切片复制的是外层列表，里面的子列表一个都没复制。

## 我现在的口诀

- `b = a`：同一个对象，两个名字。
- `copy.copy(a)` / `a[:]` / `list(a)` / `dict(a)`：新外壳，内层共享。
- `copy.deepcopy(a)`：全套独立，慢但安心。

还有一个顺带想通的点：函数参数也是赋值。把列表传进函数，函数里 `append` 会改到外面的原列表；想不影响调用方，就在函数开头先 `copy.deepcopy` 一份，或者干脆返回新列表。这个坑和今天的主题是同一个根源——标签和对象是两回事。
