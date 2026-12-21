---
title: "WebSocket 心跳与断线重连：连接明明没断，消息却再也收不到了"
date: 2026-12-21T09:35:00+08:00
description: "半开连接为什么最难查，以及我给长连接补上应用层心跳、指数退避加抖动的重连后，参数到底该怎么选。"
categories:
  - 学习
tags:
  - WebSocket
  - 开发实践
  - 网络编程
image: "/img/posts/learning-websocket-heartbeat-reconnect/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我做消息转发服务时踩过一个很阴间的坑：客户端显示连接正常，服务端也觉得这条连接还活着，但消息就是推不过去。刷新一下立刻恢复，日志里却什么错误都没有。后来才知道，这叫半开连接（half-open connection）——中间某一层已经把连接悄悄掐了，两端却都还蒙在鼓里。

## 为什么连接会"假死"

WebSocket 是长连接，长时间没数据时，中间的 NAT 网关、反向代理、云厂商的负载均衡都可能因为空闲超时把映射关系清掉。它们清理时不会礼貌地通知两端，于是 TCP 层面看起来一切正常，实际上包已经发不到对面了。更麻烦的是，`onclose` 事件不会触发，你的代码以为自己还连着，实际上早就聋了。

对付假死只有一招：心跳。定时发一个小包探活，对方回了才算真活着；超时没回，就主动把连接关掉，走重连流程。

这里有个细节我一开始也搞错了：WebSocket 协议层确实有 ping/pong 帧，但浏览器端的 JavaScript API 根本不暴露它，你没法在网页里发协议层 ping。所以浏览器客户端只能做应用层心跳：发一条 `{"type":"ping"}`，服务端回一条 `{"type":"pong"}`。服务端是自己写的，这点配合不难。

参数我现在的选法是：每 25 秒发一次 ping，超过 60 秒没收到任何消息（不只是 pong，正常业务消息也算活着）就判定假死、主动关闭。25 秒这个数字不是拍脑袋——很多 NAT 和代理的空闲超时在 60 秒上下，心跳间隔必须明显小于它，留出余量；但也别太密，移动端频繁唤醒网络模块很费电。

## 断了之后怎么重连：别一窝蜂

重连最容易写错的地方，是所有客户端用同一个固定间隔重试。假设服务端重启了一次，几千个客户端同时断开，又同时在 5 秒后重连，刚起来的服务瞬间被打爆，然后大家再一起等 5 秒、一起冲——这叫惊群效应。

标准解法是两件套：指数退避（越失败等得越久）加随机抖动（把重试时刻打散）。我先用 Python 把这个等待时间的计算单独写出来验证了一遍：

```python
import random

def backoff_delay(attempt: int, base: float = 1.0, cap: float = 30.0,
                  rng: random.Random | None = None) -> float:
    """第 attempt 次重连前等多久：指数退避 + 全抖动。"""
    rng = rng or random
    ceiling = min(cap, base * 2 ** attempt)   # 1, 2, 4, 8, ... 最多 30 秒
    return rng.uniform(0, ceiling)            # 在 [0, ceiling] 里随机取

if __name__ == "__main__":
    rng = random.Random(0)  # 固定种子，方便复现
    for attempt in range(7):
        print(f"第 {attempt + 1} 次重连，等待 {backoff_delay(attempt, rng=rng):.2f} 秒")
```

实际运行输出：

```text
第 1 次重连，等待 0.84 秒
第 2 次重连，等待 1.52 秒
第 3 次重连，等待 1.68 秒
第 4 次重连，等待 2.07 秒
第 5 次重连，等待 8.18 秒
第 6 次重连，等待 12.15 秒
第 7 次重连，等待 23.51 秒
```

注意等待时间不是严格递增的，这正是抖动的作用：上限在涨，但每个客户端实际等多久各不相同，重连请求就被摊平了。上限封顶 30 秒也很重要，不然退避到后面一次等几分钟，用户早就以为应用死了。

## 把心跳和重连拼进客户端

把上面的思路翻译成浏览器端的 JavaScript，大概是这个骨架：

```javascript
class ReconnectingSocket {
  constructor(url, onMessage) {
    this.url = url;
    this.onMessage = onMessage;
    this.attempt = 0;          // 连续失败次数，成功后清零
    this.lastSeen = 0;         // 最近一次收到任何消息的时间
    this.connect();
  }

  connect() {
    const ws = new WebSocket(this.url);
    this.ws = ws;

    ws.onopen = () => {
      this.attempt = 0;
      this.lastSeen = Date.now();
      this.heartbeat = setInterval(() => {
        if (Date.now() - this.lastSeen > 60_000) {
          ws.close();          // 判定假死，主动关闭触发重连
          return;
        }
        ws.send(JSON.stringify({ type: "ping" }));
      }, 25_000);
    };

    ws.onmessage = (event) => {
      this.lastSeen = Date.now();
      const msg = JSON.parse(event.data);
      if (msg.type !== "pong") this.onMessage(msg);
    };

    ws.onclose = (event) => {
      clearInterval(this.heartbeat);
      if (event.code === 1000) return;   // 正常关闭，不重连
      const ceiling = Math.min(30_000, 1000 * 2 ** this.attempt++);
      setTimeout(() => this.connect(), Math.random() * ceiling);
    };
  }
}
```

几个我特意保留的判断：第一，连接成功后 `attempt` 必须清零，否则一次长时间故障后，后续偶发断线也要等很久；第二，关闭码 1000 是正常关闭（比如用户主动退出），不该重连，鉴权失败这类错误同理，重连一百次也不会变对；第三，心跳判定看的是"最近一次收到任何消息"，业务消息本身就是最好的存活证明，没必要只认 pong。

## 还差最后一块：断线期间的消息

心跳和重连只解决了"连接恢复"，没解决"断线那几十秒里的消息"。我的做法是给每条消息一个递增序号，客户端重连时带上自己最后收到的序号，服务端把缺的那段补发过来。这样重连对上层就是透明的，不会出现"连上了但漏了三条"的隐蔽 bug。这部分和具体的存储实现绑得很紧，今天先记到这里。

回头看，WebSocket 本身的 API 就那么几个，难的全在连接的生命周期管理上：假死要靠心跳探，重连要退避加抖动，漏消息要靠序号补发。把这三件事补齐，长连接才算真的能用。
