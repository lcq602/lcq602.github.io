---
title: "CORS 跨域排查：接口明明返回 200，浏览器却不让我读，我把预检请求看懂了"
date: 2026-12-25T09:30:00+08:00
description: "前后端联调时最迷惑的报错：Network 里是 200，控制台却一片红。记一次把同源策略、预检请求和带凭证跨域一次理清的排查。"
categories:
  - 学习
tags:
  - CORS
  - 前后端联调
  - FastAPI
  - 浏览器
image: "/img/posts/learning-cors-debugging/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

前后端联调时我最怕看到的不是 500，而是这种：打开 Network 面板，接口明明返回了 200，响应体里数据也好好的，可控制台一片红，`fetch` 直接抛错，页面什么都拿不到。第一次遇到时我对着后端日志查了半天——后端根本没报错，因为它确实把数据发出去了。拦下数据的，是浏览器。

## 先搞清楚：谁在拦，拦的是什么

浏览器的同源策略规定：协议、域名、端口三者只要有一个不同，就是跨域。前端跑在 `http://localhost:5173`，后端在 `http://localhost:8000`，端口不同，跨域了。

关键的一点是：CORS 拦的不是请求发出去，而是**响应被前端代码读到**。简单请求会真的发到后端、后端也真的处理了，只是浏览器看完响应头，发现里面没有「允许这个来源读」的声明，就把响应扣下，不交给 JavaScript。所以才会出现「Network 里 200、代码里报错」这种自相矛盾的场面。理解了这一点，就不会再去后端日志里找不存在的错误了。

## 预检请求：那个莫名其妙的 OPTIONS

更迷惑的是另一种情况：Network 里先出现一个 `OPTIONS` 请求，紧接着才是真正的请求，或者真正的请求根本没发出来。

这是预检（preflight）。当请求满足某些条件时——比如用了 `PUT`/`DELETE` 方法，或者带了 `Content-Type: application/json`、自定义请求头——浏览器会先发一个 OPTIONS 请求探路，问后端：「我接下来要发一个带 JSON 的 POST，来源是 localhost:5173，你允许吗？」后端答对了，才发真正的请求；答不对，真正的请求连门都出不去。

这也解释了一个经典现象：用 Postman 或 curl 调接口一切正常，一到浏览器就挂。因为 curl 不受同源策略管辖，也不会发预检。**「curl 通、浏览器不通」基本就是 CORS 的身份证。**

## 后端怎么正确放行

以我常用的 FastAPI 为例，官方中间件几行就能配好：

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],  # 写具体来源，不要图省事写 *
    allow_credentials=True,                    # 允许带 Cookie
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/api/todos")
def list_todos():
    return [{"id": 1, "title": "搞懂 CORS", "done": False}]
```

前端正常发请求即可；如果要带 Cookie，`fetch` 里必须加 `credentials: "include"`：

```javascript
const res = await fetch("http://localhost:8000/api/todos", {
  credentials: "include", // 不加这行，Cookie 根本不会发出去
});
const todos = await res.json();
console.log(todos);
```

## 三个我踩过的坑

**坑一：`allow_origins=["*"]` 加 `allow_credentials=True`。** 这是最常见的「明明配了还报错」。带凭证时浏览器明确禁止用通配符 `*` 放行——想想也合理，允许任意网站带着你的 Cookie 读响应，等于把登录态敞开送人。必须把来源写具体。

**坑二：来源写错一位。** `http://localhost:5173` 和 `http://127.0.0.1:5173` 在浏览器眼里是两个不同的来源；末尾多加一个斜杠 `http://localhost:5173/` 也不匹配。排查时直接看控制台报错里写的 Origin，复制粘贴进配置，比自己打可靠。

**坑三：只给 GET 配了跨域，忘了预检。** 如果是自己手写响应头（比如在 Workers 或 Nginx 里），很容易只给实际请求加 `Access-Control-Allow-Origin`，却忘了 OPTIONS 预检也要回同样的头，还要回 `Access-Control-Allow-Methods` 和 `Access-Control-Allow-Headers`。用框架中间件就没这个问题，它会把预检一起处理掉——这也是我建议能用中间件就别手写的原因。

## 我的排查顺序

现在再遇到跨域报错，我的顺序固定了：先看控制台报错里写的 Origin 是什么；再看 Network 里有没有 OPTIONS、它返回了什么头；然后核对后端配置里来源是否逐字一致、带凭证时是不是误用了 `*`。三步走完，基本都能定位，不再像第一次那样对着后端日志干瞪眼。

最后留一句判断：CORS 不是后端「没配好」的锅，也不是浏览器的 bug，它是浏览器替用户守的一道门——防止任意网站偷偷拿你的登录态去读别的站的数据。理解了它在防什么，配置时就不会只想着「全放行 `*` 图省事」了。开发环境放宽一点没关系，上线前把来源收紧到自己的域名，这一步我给自己记在清单上了。
