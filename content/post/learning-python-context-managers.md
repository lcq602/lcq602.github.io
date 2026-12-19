---
title: "Python 上下文管理器：with 到底帮我关了什么，我自己写了一个计时器才搞懂"
date: 2026-12-19T09:30:00+08:00
description: "with open(...) 写了无数遍，却说不清它凭什么保证文件一定被关。今天自己动手写一个计时器上下文管理器，把 __enter__ 和 __exit__ 彻底捋清。"
categories:
  - 学习
tags:
  - Python
  - 上下文管理器
  - contextlib
image: "/img/posts/learning-python-context-managers/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

`with open("data.txt") as f:` 这行代码我写了不知道多少遍，面试式地问一句「它到底保证了什么」，我以前的答案是含糊的「自动关文件」。自动在哪、什么时候关、中间抛异常了还关不关，全是凭感觉。今天干脆自己写一个上下文管理器，把这层窗户纸捅破。

## 先想清楚：with 解决的是「收尾」问题

很多操作是成对的：打开文件要关闭、拿锁要释放、连数据库要断开、开始计时要停表。麻烦的不是正常流程，而是**中间出岔子的时候**——代码抛了异常直接跳走，写在后面的 `f.close()` 就执行不到了。

不用 `with` 的写法得靠 `try/finally` 兜底：

```python
f = open("data.txt")
try:
    data = f.read()
finally:
    f.close()   # 不管 read() 成没成，这里一定执行
```

`with` 本质上就是把这套 `try/finally` 包装成了语法糖。区别在于：收尾逻辑写在对象自己身上，调用方不用再记着关。

## 自己写一个：计时器

一个对象想被 `with` 使用，只需要两个方法：`__enter__`（进入时执行，返回值赋给 `as` 后面的变量）和 `__exit__`（离开时执行，哪怕是异常离开）。拿我最常用的场景练手——给一段代码计时：

```python
import time

class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc, tb):
        self.elapsed = time.perf_counter() - self.start
        print(f"耗时 {self.elapsed:.3f} 秒")
        return False  # 不吞异常

with Timer():
    total = sum(range(10_000_000))
print(total)
```

跑出来是：

```text
耗时 0.212 秒
49999995000000
```

几个细节值得记：

- 用 `time.perf_counter()` 而不是 `time.time()`，前者是单调时钟，不受系统时间被调整的影响，量耗时就该用它。
- `__exit__` 的三个参数是异常信息：没异常时全是 `None`，有异常时分别是异常类型、异常对象和 traceback。
- `__exit__` 返回 `False`（或不写 return）表示「异常继续往外抛」；返回 `True` 则把异常吞掉。我一开始随手写了 `return True`，结果代码出错了却静悄悄地继续跑，排查了半天——**吞异常这件事，默认永远不要做**，除非你明确知道自己在吞什么。

验证一下异常路径，我特意在 `with` 块里抛了个错：

```python
try:
    with Timer():
        raise ValueError("boom")
except ValueError as e:
    print("异常传出来了:", e)
```

输出里先打印了「耗时 0.000 秒」，然后才是「异常传出来了: boom」。这就是 `with` 的承诺：**`__exit__` 一定执行，异常也一定不被偷偷藏起来**（除非你自己 return True）。文件对象的 `__exit__` 里写的就是 `close()`，所以 `with open(...)` 才敢说保证关文件。

## 懒人写法：@contextmanager

每次写一个类、两个方法，有点重。标准库 `contextlib` 给了个装饰器，把生成器函数变成上下文管理器：`yield` 之前是进入，`yield` 之后是离开。

```python
from contextlib import contextmanager

@contextmanager
def tag(name):
    print(f"<{name}>")
    try:
        yield
    finally:
        print(f"</{name}>")

with tag("p"):
    print("hello")
```

输出 `<p>`、`hello`、`</p>`，一对标签自动闭合。注意这里 `yield` 必须放在 `try/finally` 里——如果 `with` 块里抛异常，异常会在 `yield` 处重新抛出，没有 `finally` 兜底，收尾代码就跳过了。这是我写生成器版时最容易漏的一点，类版的 `__exit__` 是解释器保证调用的，生成器版要自己保证。

什么时候用哪个？我的判断：一锤子买卖的临时收尾（改个工作目录、临时压制警告、拼个标签）用 `@contextmanager`，三五行搞定；要复用、要带状态（比如计时器想把 `elapsed` 拿出来用）的写类。另外 `contextlib` 里还有现成的 `suppress`（吞掉指定异常，比如删文件时忽略「文件不存在」）和 `redirect_stdout`，都是这个模式，认出来之后看源码都不费劲了。

## 记在最后

以前我把 `with` 当成「读文件的固定搭配」，现在看它是一个通用的「进入—离开」协议：凡是需要保证收尾的地方，都能套。以后写代码时如果发现自己在写 `try: ... finally: 清理()`，就可以停下来想想：这段清理是不是值得做成一个上下文管理器，让调用方只写一行 `with`。

下一篇打算把这个计时器改成既能当装饰器、又能当上下文管理器的双栖版本，正好把前面学过的装饰器和生成器串起来。
