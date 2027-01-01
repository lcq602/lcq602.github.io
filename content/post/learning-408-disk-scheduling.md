---
title: "408 考研：磁盘调度——SSTF 为什么会饿死远处请求，我把磁头移动距离算了一遍"
date: 2027-01-01T09:30:00+08:00
description: "用同一组磁道请求算清 FCFS、SSTF、SCAN 和 C-SCAN 的移动距离，顺便想明白最短寻道为什么不等于最公平。"
categories:
  - 学习
tags:
  - 408考研
  - 操作系统
  - 磁盘调度
image: "/img/posts/learning-408-disk-scheduling/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

新年第一天，我把操作系统里一直背不顺的磁盘调度重新算了一遍。以前我只记结论：FCFS 公平但慢，SSTF 快但可能饥饿，SCAN 像电梯。这次我强迫自己拿同一组数，把每种算法的磁头总移动距离都算出来，结论才算真的落到纸上。

## 先把题目钉死

假设磁盘有 200 个磁道，编号 0～199，磁头当前在 53 号磁道，请求队列依次是：

```text
98, 183, 37, 122, 14, 124, 65, 67
```

我只比较寻道距离，不算旋转延迟和传输时间。考试里最容易丢分的地方，往往不是算法本身，而是初始位置、移动方向、要不要走到磁盘尽头这三个条件没看清。

## FCFS：公平，但磁头像在折返跑

先来先服务不挑请求，按到达顺序走：53 → 98 → 183 → 37 → 122 → 14 → 124 → 65 → 67。

逐段相加是 45 + 85 + 146 + 85 + 108 + 110 + 59 + 2 = **640**。它最大的优点是简单、不会让某个请求无限等下去；缺点也肉眼可见，磁头在盘面上来回横跳。请求越随机，这种浪费越明显。

## SSTF：每次都选最近的

最短寻道时间优先的思路很贪心：站在当前位置，哪个请求离得近先去哪个。

从 53 出发，最近的是 65（距离 12），然后 67；到了 67，下一个最近的不是 98（距离 31），而是 37（距离 30），这一步我手算时差点选错。完整顺序是 65、67、37、14、98、122、124、183，总距离只有 **236**，不到 FCFS 的一半。

但它的毛病也藏在这里：如果 60 号磁道附近不断有新请求进来，磁头就会一直在附近打转，183 那种远处请求可能被一再推迟，这就是饥饿。SSTF 优化的是眼前这一步，不是每个请求的等待时间。这一点和进程调度里的短作业优先很像，快是真快，饿也是真饿。

## SCAN 和 C-SCAN：给磁头定个方向

SCAN 是电梯算法：先朝一个方向走，沿途顺路处理请求，走到尽头再掉头。假设磁头先向磁道号增大的方向移动，顺序是 65、67、98、122、124、183，走到 199 后掉头，再处理 37、14，总距离 **331**。

C-SCAN 则是单向循环：向大号方向走到 199 后，直接跳回 0，再继续向大号方向处理 14、37，总距离 **382**。它比 SCAN 多走了那段回跳的路，换来的是各磁道等待时间更均匀——不会出现刚被磁头扫过、就得等它走完一个来回的情况。

顺带记一个变体 LOOK：和 SCAN 一样来回扫，但不走到物理尽头，走到该方向最远的请求就掉头。本题里 LOOK 的总距离是 **299**，比 SCAN 少走 183 到 199 再回来的那段空路。考试如果只说 SCAN，我默认它走到尽头；题目里出现 LOOK 或 C-LOOK，就不能再把 0 和 199 算进去了。

## 用代码复核一遍

手算最怕加错，我把四种算法写成 Python 复核。代码不长，核心就是维护当前磁头位置，逐段累加距离：

```python
requests = [98, 183, 37, 122, 14, 124, 65, 67]
start = 53

def total_distance(order, start=start):
    cur, total = start, 0
    for track in order:
        total += abs(track - cur)
        cur = track
    return total

def sstf(reqs, start=start):
    cur, rest, order = start, list(reqs), []
    while rest:
        nxt = min(rest, key=lambda x: abs(x - cur))
        order.append(nxt)
        rest.remove(nxt)
        cur = nxt
    return order

up = sorted(x for x in requests if x >= start)
down = sorted((x for x in requests if x < start), reverse=True)

print("FCFS  ", requests, total_distance(requests))
print("SSTF  ", sstf(requests), total_distance(sstf(requests)))
print("SCAN  ", up + [199] + down, total_distance(up + [199] + down))
print("C-SCAN", up + [199, 0] + sorted(down),
      total_distance(up + [199, 0] + sorted(down)))
```

运行结果和手算一致：FCFS 640、SSTF 236、SCAN 331、C-SCAN 382。写代码时我特意把 SCAN 的 199 和 C-SCAN 的 199、0 显式写进顺序里，因为这正是考试里最容易漏算的两段路。

## 我给自己留的判断

这组数说明一件事：总移动距离最短的 SSTF，不一定是系统里最好的选择，它把代价转嫁给了远处请求的等待时间。SCAN 用多走一点路，换来方向上的可预期和不饥饿；C-SCAN 再多走一点，换等待更均匀。

以后做这类题，我先圈三个条件：磁头初始位置、初始移动方向、是否走到尽头。条件圈对了，剩下的就是老老实实排序和加法，别在算法名字上纠结。
