---
title: "Python dataclasses：少写一半样板代码，我把数据类全换了"
date: 2026-12-15T09:35:00+08:00
description: "每次写一个只有数据的类，都要重复 __init__、__repr__、__eq__。dataclasses 一个装饰器全包了，还顺手避开可变默认值的坑。"
categories:
  - 学习
tags:
  - Python
  - dataclasses
  - 代码整洁
image: "/img/posts/learning-python-dataclasses/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我写 Python 有个很烦的重复劳动：只要一个类的作用是「装几个字段」，比如一条待办、一份配置、一个坐标，我就得手写 `__init__` 把参数一个个赋给 `self`，再写 `__repr__` 让它打印出来能看，想比较两个对象是否相等还得写 `__eq__`。字段一多，这三段样板代码比真正的逻辑还长，而且加个字段要改三个地方，漏改一处就是 bug。

昨天写类型注解那篇时我顺手提了一嘴 dataclass，今天认真把它用了一遍，发现它就是专门来消灭这堆样板代码的。

## 一个装饰器，三个方法自动生成

```python
from dataclasses import dataclass, field, asdict

@dataclass
class Todo:
    title: str
    done: bool = False
    tags: list[str] = field(default_factory=list)

    def __post_init__(self):
        if not self.title.strip():
            raise ValueError("标题不能为空")

a = Todo("写博客", tags=["学习"])
b = Todo("写博客", tags=["学习"])
print(a)          # Todo(title='写博客', done=False, tags=['学习'])
print(a == b)     # True
print(asdict(a))  # {'title': '写博客', 'done': False, 'tags': ['学习']}
```

就这么几行，`__init__`、`__repr__`、`__eq__` 全有了。字段的声明顺序就是构造函数的参数顺序，带默认值的字段自动变成可选参数——注意这也意味着**没有默认值的字段必须写在有默认值的字段前面**，和普通函数参数的规则一样，写反了会直接报错，这点我一开始就踩了。

`asdict()` 是我很喜欢的一个附赠功能：把对象递归转成字典，存 JSON、传给接口的时候不用再手动拼。反过来从字典构造就是 `Todo(**data)`，一来一回很顺。

## 那个经典的坑：可变默认值

上面 `tags` 我没有写 `= []`，而是写了 `field(default_factory=list)`。这不是我讲究，是被坑过：Python 里如果默认值直接写一个列表，所有没传这个参数的实例会**共享同一个列表**，往一个待办里加标签，其他待办全跟着变。

dataclass 直接把这个坑堵死了——你要是写 `tags: list[str] = []`，它会当场报错，逼你用 `default_factory`。每个实例创建时调用一次工厂函数，拿到的是自己独立的列表：

```python
a.tags.append("Python")
print(Todo("买菜").tags)  # []，没有被 a 污染
```

这种「把错误写法变成报错」的设计我很买账。以前靠自觉和 code review 防的坑，现在语言层面就不让你写。

## __post_init__：构造完再校验

上面代码里的 `__post_init__` 会在自动生成的 `__init__` 执行完之后被调用，适合做字段校验和派生字段计算。比如标题不能为空、把传入的字符串统一转小写、根据单价和数量算总价。以前这些逻辑要塞进手写的 `__init__` 里，现在有个明确的位置放，不用和赋值语句混在一起。

## frozen=True：让它变成不可变的值

```python
@dataclass(frozen=True)
class Point:
    x: int
    y: int

p = Point(1, 2)
print(hash(p) == hash(Point(1, 2)))  # True，可以当字典的 key
p.x = 9  # FrozenInstanceError，不许改
```

`frozen=True` 之后实例不可变，还自动生成了 `__hash__`，可以放进集合、做字典的键。坐标、配置项、颜色这种「创建后就不该被改」的数据，用它能省掉很多防御性拷贝的操心。顺带一提，`@dataclass(order=True)` 还能生成大小比较，拿来排序很方便。

## 它和普通类、字典怎么选

用下来我的判断是这样：数据字段固定、需要类型提示和相等比较的，用 dataclass；只是临时传几个值、结构随时变的，字典够了；行为逻辑比数据重的，老老实实写普通类。还有个边界要知道：dataclass 不做运行时类型校验，你给 `title` 传个整数它照单全收，类型注解只是给编辑器和读代码的人看的。真要严格校验，得上 Pydantic——那正好是 FastAPI 底下用的东西，留到以后再写一篇。

以前我总觉得「类写得长才像正经代码」，现在反过来了：能用一个装饰器说清的事，就别手写三段样板。省下的不只是行数，是以后加字段时少改两个地方的那份安心。
