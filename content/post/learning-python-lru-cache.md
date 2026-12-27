---
title: "Python functools.lru_cache：给函数加一层记忆，递归慢的问题一下就没了"
date: 2026-12-27T09:30:00+08:00
description: "一行装饰器把斐波那契递归从几十万次调用压到九十几次，顺便搞懂 LRU 淘汰、cache_info 和什么时候不该用缓存。"
categories:
  - 学习
tags:
  - Python
  - functools
  - 缓存
image: "/img/posts/learning-python-lru-cache/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我以前一直觉得「缓存」是 Redis 那种大家伙才配谈的东西，直到有次写递归算斐波那契，`fib(35)` 等了好几秒还没出结果，我才去查标准库里有没有现成的。结果发现 Python 早就把答案放在 `functools` 里了，一行装饰器。

## 先看它到底快了多少

朴素递归的问题是重复计算：算 `fib(25)` 要算 `fib(24)` 和 `fib(23)`，算 `fib(24)` 又要算 `fib(23)`……同一棵子树被反复展开。我加了个计数器实测了一下：

```python
from functools import lru_cache
import time

calls = 0

def fib_slow(n):
    global calls
    calls += 1
    if n < 2:
        return n
    return fib_slow(n - 1) + fib_slow(n - 2)

@lru_cache(maxsize=None)
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

t0 = time.perf_counter()
print(fib_slow(25), calls, round(time.perf_counter() - t0, 3))
# 75025 242785 0.025

t0 = time.perf_counter()
print(fib(90), round(time.perf_counter() - t0, 6))
# 2880067194370816120 9e-05

print(fib.cache_info())
# CacheInfo(hits=88, misses=91, maxsize=None, currsize=91)
```

没缓存的版本算 `fib(25)` 就调用了 24 万多次；加了缓存之后，`fib(90)` 这种天文数字一瞬间就算完了。`cache_info()` 把账算得很清楚：91 次真正执行（misses，n 从 0 到 90 各一次），88 次直接查表返回（hits）。这就是记忆化（memoization）——同一个参数算过一次就记下来，下次直接抄答案。

## LRU 是什么意思

名字里的 LRU 是 Least Recently Used，最近最少使用。缓存不能无限长大，所以 `lru_cache` 默认 `maxsize=128`，装满之后再来新参数，就把最久没被用过的那条挤出去。上面我写了 `maxsize=None`，表示不设上限，适合斐波那契这种参数范围有限的场景；但如果参数是用户 ID 这种无穷无尽的东西，`None` 就等于内存泄漏，迟早把机器吃满。

还有一个细节我踩过坑：参数必须可哈希。传 `int`、`str`、`tuple` 没问题，传 `list` 或 `dict` 直接报错，因为它们没法当字典的键。想缓存带列表参数的函数，得先把列表转成元组再传进去。

## 不只是递归，读配置也适合

后来我发现它在日常代码里更常见的用法，是给「结果不变但调用频繁」的函数加缓存，比如读配置、解析模板：

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def load_config(name: str) -> str:
    print(f"真的去读了 {name}")
    return f"config:{name}"

print(load_config("app"))  # 真的去读了 app / config:app
print(load_config("app"))  # config:app（没有再打印，走了缓存）
print(load_config.cache_info())
# CacheInfo(hits=1, misses=1, maxsize=128, currsize=1)
```

第二次调用连函数体都没进。这类场景以前我都是自己维护一个全局字典，还得操心淘汰策略，现在一行装饰器全包了。需要失效的时候调 `load_config.cache_clear()` 就能把缓存清空——比如配置文件改了想热更新，先清缓存再调就行。

## 什么时候不该用

学完之后我给自己记了三条红线。第一，函数有副作用就别缓存：比如往数据库写记录、发请求下单，缓存会让第二次调用「假装执行了」，这是事故源头。第二，结果会随时间变的别缓存：查当前时间、查实时库存，缓存住的就是过期数据。第三，参数种类太多、命中率低的别缓存：每次都是新参数，缓存只涨不命中，白白占内存，还多一层哈希开销。

说白了，`lru_cache` 适合的是「纯函数」：同样的输入永远给同样的输出，而且算起来有点贵。满足这两条，它就是性价比最高的优化——不用改算法、不用引第三方库，一行装饰器，慢函数直接变查表。Python 3.9 之后还有个更短的写法 `@cache`，等价于 `lru_cache(maxsize=None)`，参数范围确定有限时我会用它，少打几个字。
