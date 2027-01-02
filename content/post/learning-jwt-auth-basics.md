---
title: "JWT 入门：登录后发的那串 token，我不用任何库亲手签了一遍"
date: 2027-01-02T01:35:00+08:00
description: "JWT 不是加密，只是签名。我用 Python 标准库手写了签发与验签，篡改 payload 冒充管理员时被当场拦下，这才想明白它到底防的是什么。"
categories:
  - 学习
tags:
  - JWT
  - 鉴权
  - Python
  - Web 安全
image: "/img/posts/learning-jwt-auth-basics/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

以前我对 JWT 的理解停留在「登录成功后后端返回一串 token，前端存起来，每次请求带上」这个层面。真让我说清楚为什么别人不能自己伪造一个，我其实说不上来——payload 里明明写着用户 id，把 id 改成管理员的不就行了？

今天干脆不用任何库，只用 Python 标准库把签发和验签写了一遍。写完之后那个疑问就消失了，而且顺带纠正了我一个一直以来的误解：**JWT 不是加密的，它只是签了名。**

## 三段式：头、载荷、签名

一个 JWT 长这样，中间两个点把它切成三段：

```text
eyJhbGciOiAiSFMyNTYiLCAidHlwIjogIkpXVCJ9.eyJzdWIiOiA0MiwgImV4cCI6IDE3OTg4NTc1ODR9.YPo0jJenPuhu-EnPKyhpoH2fxZ7BrrNMA6Kv5Jx3Hds
```

第一段是 header，说明签名算法（HS256）；第二段是 payload，装着业务数据，比如 `sub`（用户 id）和 `exp`（过期时间戳）；第三段是签名。前两段都只是 Base64URL 编码，任何人都能解开看——我把第二段解出来就是 `{"sub": 42, "exp": ...}`，一览无余。所以**千万别往 payload 里塞密码、手机号这类敏感信息**，它防篡改，但不保密。

防篡改靠的是第三段：服务器拿一个只有自己知道的密钥，对「header.payload」这串文本算 HMAC-SHA256。验签时用同样的密钥重算一遍，对不上就拒绝。攻击者可以改 payload，但他没有密钥，算不出匹配的新签名。

## 手写签发与验签

```python
import base64, hashlib, hmac, json, time

SECRET = b"change-me-in-production"  # 真实项目放环境变量，别写死在代码里

def b64url(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()

def b64url_decode(s: str) -> bytes:
    return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))

def make_token(user_id: int, ttl_seconds: int = 3600) -> str:
    header = {"alg": "HS256", "typ": "JWT"}
    payload = {"sub": user_id, "exp": int(time.time()) + ttl_seconds}
    signing_input = f"{b64url(json.dumps(header).encode())}.{b64url(json.dumps(payload).encode())}"
    sig = hmac.new(SECRET, signing_input.encode(), hashlib.sha256).digest()
    return f"{signing_input}.{b64url(sig)}"

def verify_token(token: str) -> dict:
    header_b64, payload_b64, sig_b64 = token.split(".")
    signing_input = f"{header_b64}.{payload_b64}"
    expected = hmac.new(SECRET, signing_input.encode(), hashlib.sha256).digest()
    if not hmac.compare_digest(expected, b64url_decode(sig_b64)):
        raise ValueError("签名不对，token 被篡改过")
    payload = json.loads(b64url_decode(payload_b64))
    if payload["exp"] < time.time():
        raise ValueError("token 已过期")
    return payload

token = make_token(user_id=42)
print(token)
print(verify_token(token))  # {'sub': 42, 'exp': ...}

# 篡改 payload：把 sub 改成 1（冒充管理员），签名不变
h, p, s = token.split(".")
fake_payload = b64url(json.dumps({"sub": 1, "exp": 9999999999}).encode())
try:
    verify_token(f"{h}.{fake_payload}.{s}")
except ValueError as e:
    print("拦截成功：", e)
```

跑出来的结果正是预期：正常 token 验签通过拿到 `sub=42`；把 payload 换成管理员 id 后，签名对不上，直接被拦。几个细节是我写的时候才注意到的：

- Base64URL 和普通 Base64 的区别是把 `+`、`/` 换成 `-`、`_`，并且去掉末尾的 `=` 填充，这样 token 才能安全地放在 URL 和请求头里。解码时要把填充补回去，`b64url_decode` 里那行就是干这个的。
- 比较签名要用 `hmac.compare_digest`，不要用 `==`。`==` 是逐字节比、错了就提前返回，攻击者能靠响应时间一点点猜出正确签名（时序攻击）；`compare_digest` 是恒定时间的。
- 验签顺序是先验签名、再看过期。反过来做等于先信任了未验证的数据。

## JWT 和 Session 的取舍，我现在的看法

Session 是服务器存状态、给浏览器一个随机 id；JWT 是把状态塞进 token 本身，服务器不存。JWT 的好处是无状态——多台服务器不用共享 session 存储，任何一台拿密钥就能验。但代价也很实在：**签发出去的 token 没法主动吊销**。用户改了密码、管理员封了号，旧 token 在过期之前依然有效，想踢人下线只能额外维护黑名单，那又把状态加回来了。

所以我现在的判断是：过期时间别设太长（比如 15 分钟到 1 小时），再配一个能吊销的 refresh token 续期；如果就是单机小项目、需要随时踢人，传统 Session 反而更省心。JWT 不是「更先进的 Session」，它是用可吊销性换了无状态，适不适合得看场景。

还有一条底线：密钥强度决定一切。密钥要是 `123456` 这种弱口令，攻击者离线就能暴力撞出来，然后想签谁签谁。真实项目里密钥从环境变量读、足够长且随机，这一步没有讨价还价的余地。

下次再看到接口返回的那串 token，我至少知道它每一段在干什么、为什么改不得了。手写一遍的收获，比看十篇「JWT 原理图解」都实在。
