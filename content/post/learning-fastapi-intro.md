---
title: "FastAPI 入门：写一个带自动文档的待办 API，我终于明白它为什么快"
date: 2026-12-03T09:30:00+08:00
description: "从一行 Hello World 到一个能增删改查的待办 API：类型注解就是校验规则，写完接口文档自己就长出来了。"
categories:
  - 学习
tags:
  - Python
  - FastAPI
  - 后端
  - API
image: "/img/posts/learning-fastapi-intro/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我学 FastAPI 不是心血来潮。我的 WellTrack 健康小程序后端就是 FastAPI 写的，之前我只会调它给的接口，出了 422 报错还要翻半天文档。今天索性自己从零写一个，目标很小：一个待办事项 API，能增删改查，跑起来，还要能自己测。写完之后我最大的感受是——FastAPI 的"快"不是运行速度快，而是写代码的手速快：类型注解写一遍，校验、文档、报错提示全都有了。

## 先装起来：uv 一行搞定

我用 uv 管 Python 项目，装 FastAPI 加运行它的服务器只要一行：

```bash
uv pip install fastapi "uvicorn[standard]"
```

`uvicorn` 是跑 FastAPI 的服务器，`[standard]` 会顺带装上更快的网络库。装完先别急着写业务，用最小的例子确认环境没问题：

```python
# main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"hello": "world"}
```

启动它：

```bash
uvicorn main:app --reload
```

`main:app` 的意思是"main.py 文件里的 app 对象"，`--reload` 是改完代码自动重启，学习阶段必开。然后打开浏览器看两个地址：`http://127.0.0.1:8000/` 会返回 `{"hello": "world"}`；更重要的是 `http://127.0.0.1:8000/docs`——一个现成的交互式接口文档已经在那儿了，不用我写一行文档。这是我第一次觉得"文档自己长出来"不是一句广告词。

## 类型注解就是校验规则，这是 FastAPI 的核心手感

以前我写接口，校验参数要自己写一堆 `if`：这个字段是不是整数、那个字段是不是空字符串。FastAPI 把这件事交给了 Python 的类型注解。看这个例子：

```python
@app.get("/todos/{todo_id}")
def get_todo(todo_id: int):
    ...
```

`todo_id: int` 不只是一个提示，它就是规则。有人访问 `/todos/abc`，FastAPI 直接返回 422，根本进不到我的函数里。我实测过：`/todos/abc` 是 422，查询参数 `?done=maybe` 也是 422，空标题提交同样是 422。422 这个状态码的意思是"格式我懂了，但内容不合法"，以后在日志里看到它，第一反应应该是去查请求参数，而不是怀疑服务器挂了。

不过有一点得老实说：Pydantic（FastAPI 背后的校验库）会"尽力理解"你。我实测提交 `"done": "yes"`，它没报错，而是把字符串 `"yes"` 转成了布尔值 `True`，照样返回 201。这算贴心，也算陷阱——别指望它替你挡下所有不靠谱的输入，真正的业务规则（比如标题长度）还是得自己写清楚。

## 实战：一个能增删改查的待办 API

光讲概念记不住，我直接写了一个完整可跑的待办 API。数据先存在内存列表里，够学习用，后面再接数据库。代码我本地实际跑通过，测试结果在下一节。

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI(title="我的待办 API")


class TodoIn(BaseModel):
    title: str = Field(min_length=1, max_length=50)
    done: bool = False


class Todo(TodoIn):
    id: int


todos: list[Todo] = []
next_id = 1


@app.get("/todos", response_model=list[Todo])
def list_todos(done: bool | None = None):
    if done is None:
        return todos
    return [t for t in todos if t.done == done]


@app.post("/todos", response_model=Todo, status_code=201)
def create_todo(payload: TodoIn):
    global next_id
    todo = Todo(id=next_id, **payload.model_dump())
    next_id += 1
    todos.append(todo)
    return todo


@app.get("/todos/{todo_id}", response_model=Todo)
def get_todo(todo_id: int):
    for t in todos:
        if t.id == todo_id:
            return t
    raise HTTPException(status_code=404, detail="待办不存在")


@app.patch("/todos/{todo_id}", response_model=Todo)
def update_todo(todo_id: int, payload: TodoIn):
    for t in todos:
        if t.id == todo_id:
            t.title = payload.title
            t.done = payload.done
            return t
    raise HTTPException(status_code=404, detail="待办不存在")


@app.delete("/todos/{todo_id}", status_code=204)
def delete_todo(todo_id: int):
    for t in todos:
        if t.id == todo_id:
            todos.remove(t)
            return
    raise HTTPException(status_code=404, detail="待办不存在")
```

这里有几个值得单独拎出来的点：

**第一，`TodoIn` 和 `Todo` 分开写。** 客户端新建待办时不需要传 `id`，`id` 是服务器给的。所以输入模型 `TodoIn` 只有标题和完成状态，输出模型 `Todo` 在它基础上加一个 `id`。这个拆分看着多余，实际上是在用类型把"谁负责什么"说清楚。

**第二，`Field(min_length=1, max_length=50)`。** 这就是前面说的业务规则：标题不能为空、不能超过 50 字。写在这里，校验、报错、文档三件事一次解决——打开 `/docs` 页面，这个限制会直接显示在接口说明里。

**第三，`response_model`。** 它声明了"这个接口返回什么形状"。哪怕函数内部多返回了字段，FastAPI 也只会按模型吐出去。这个习惯现在养成，以后接数据库、返回 ORM 对象时能少踩很多坑。

**第四，`HTTPException`。** 查不到的待办就抛一个 404，`detail` 里写人话。别学我以前的写法：返回 `{"error": "not found"}` 还配个 200 状态码——调用方根本分不清成功还是失败。

## 别每次都启动服务器：用 TestClient 测接口

写接口最烦的是"改一行、重启、打开浏览器、点一点"这个循环。FastAPI 自带 `TestClient`，不用启动服务器就能直接调接口，写测试跟写普通 Python 脚本一样。下面这段我本地跑过，7 组断言全部通过：

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

# 1. 空列表
r = client.get("/todos")
assert r.status_code == 200 and r.json() == [], r.text

# 2. 新建一条，返回 201 且带 id
r = client.post("/todos", json={"title": "学 FastAPI"})
assert r.status_code == 201, r.text
assert r.json() == {"id": 1, "title": "学 FastAPI", "done": False}, r.json()

# 3. 空标题被挡下：422
r = client.post("/todos", json={"title": ""})
assert r.status_code == 422, r.text

# 4. 查单条 + 查不到 404
assert client.get("/todos/1").json()["title"] == "学 FastAPI"
assert client.get("/todos/999").status_code == 404

# 5. 改成已完成，再用 ?done=true 过滤
r = client.patch("/todos/1", json={"title": "学 FastAPI", "done": True})
assert r.status_code == 200 and r.json()["done"] is True
assert len(client.get("/todos?done=true").json()) == 1
assert client.get("/todos?done=false").json() == []

# 6. 删除后列表为空
assert client.delete("/todos/1").status_code == 204
assert client.get("/todos").json() == []

# 7. 自动文档真的存在
assert client.get("/docs").status_code == 200
assert client.get("/openapi.json").status_code == 200

print("全部 7 组断言通过")
```

注意第 3 组断言：空标题返回 422，靠的是 `Field(min_length=1)`。这就是"写一次规则、处处生效"的具体样子——接口、测试、文档用的都是同一套定义。

## 三个我差点踩的坑

**坑一：`def` 还是 `async def`？** 新手教程里两种写法混着出现，很容易纠结。我的判断是：学习阶段全写普通 `def` 就行，FastAPI 会把它放到线程池里跑；只有当你要 `await` 别的异步库（比如异步数据库驱动）时才必须用 `async def`。千万别在普通 `def` 里写 `await`，会直接报语法错误。

**坑二：改了代码没生效。** 启动时没加 `--reload`，改完代码要手动停掉重跑。我第一次就是忘了加，调了半天以为接口写错了，结果是旧代码还在跑。学习阶段永远加 `--reload`。

**坑三：数据存在内存里，重启就丢。** 上面的 `todos` 是个全局列表，服务器一重启全没了。这对练手没问题，但千万别把它当真：下一步我打算接 SQLite + SQLModel，把数据真正落盘，顺便把 `next_id` 这种手工计数也交给数据库。

## 写完之后，我对 FastAPI 的判断

FastAPI 最打动我的地方不是性能数字，而是它把"写接口"这件事的重复劳动压缩到了最少：类型注解写一遍，校验有了、文档有了、报错提示有了。对比我以前用 Flask 写接口——校验自己写、文档自己写、出了问题先猜是前端传错了还是后端写错了——FastAPI 像是在接口层装了一个自动校对员。

当然它也不是万能。内存列表存数据的写法只能练手；Pydantic 的"尽力理解"有时候会把错误输入放进来；还有，自动文档再方便，也替代不了给调用方写清楚"这个字段到底是什么意思"。但作为入门的第一天，一个能跑、能测、带文档的待办 API，已经够我把它接到 WellTrack 后端的小功能上试试了。下一步：SQLite 落盘，然后试试它那个传说中的依赖注入。
