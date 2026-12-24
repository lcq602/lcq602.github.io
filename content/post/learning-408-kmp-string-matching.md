---
title: "408 考研：KMP 串匹配——next 数组到底在跳什么，我把回退一步步算清"
date: 2026-12-24T09:30:00+08:00
description: "朴素匹配失配就从头再来，KMP 却能让主串指针永不回退。拿模式串 ababaca 把前缀函数、next 和 nextval 三张表亲手算一遍，再用 C 代码验证。"
categories:
  - 学习
tags:
  - 408考研
  - 数据结构
  - KMP
  - C语言
image: "/img/posts/learning-408-kmp-string-matching/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

KMP 是我学数据结构时卡得最久的一个算法。不是代码长，而是教材一上来就甩出 next 数组，告诉我失配时 `j = next[j]`，却没说清楚这个数字到底从哪来。背下来能做题，但换个模式串我就心虚。今天我决定不背了：拿一个具体的模式串，从头把每一格算出来，算完再写 C 代码验证，看看我算的和程序跑的是不是一回事。

## 先看朴素匹配浪费在哪

问题是这样：在主串 `T = abababacaba` 里找模式串 `P = ababaca` 第一次出现的位置。

朴素匹配从 T 的第 0 位对齐 P，逐个比：`a b a b a` 都对上了，比到第 6 个字符，T 是 `b`，P 是 `c`，失配。朴素算法的做法是把 P 往右挪一位、从头再比。但仔细看已经比对过的前五个字符 `ababa`：它的后缀 `aba` 恰好等于 P 的前缀 `aba`。也就是说，P 其实不用挪一位一位地试，直接跳到让 `aba` 对齐的位置，也就是从 T 的第 2 位开始对齐，前面三个字符不用重比。

这就是 KMP 的全部思想：**失配时主串指针 i 不回退，只让模式串指针 j 回退到一个预先算好的位置**，回退多少取决于已经匹配的那一段自己和自己的重叠程度。预先算好的那张表，考研教材叫 next 数组，算法竞赛里常叫前缀函数 pi，两者是同一件事的两种记法。

## 前缀函数 pi：每一格都在问同一个问题

我先用 pi 的定义算，因为它最直白：`pi[i]` 是模式串前 `i+1` 个字符组成的子串中，最长的、既是真前缀又是真后缀的长度（真就是不等于整个子串本身）。

模式串 `P = a b a b a c a`，逐格来：

| 下标 i | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| 字符 | a | b | a | b | a | c | a |
| 子串 | a | ab | aba | abab | ababa | ababac | ababaca |
| pi[i] | 0 | 0 | 1 | 2 | 3 | 0 | 1 |

逐格验算一遍：`ab` 的真前缀有 `a`，真后缀有 `b`，不相等，pi=0。`aba` 的前缀 `a` 和后缀 `a` 相等，更长的 `ab` 对 `ba` 不等，pi=1。`abab`：`ab` 对 `ab` 相等，pi=2。`ababa`：`aba` 对 `aba` 相等，pi=3。`ababac`：后缀以 c 结尾，前缀里没有以 c 结尾的对应段，pi 直接掉回 0。`ababaca`：只有首尾的 `a` 对上，pi=1。

所以 pi = `0 0 1 2 3 0 1`。这张表的意思是：当我已经匹配了 k 个字符却在下一个字符失配时，不用清零重来——已经匹配部分的后缀里还藏着一段长度为 pi[k-1] 的前缀，直接从那里接着比就行。

回到刚才的例子：匹配了 `ababa`（k=5）后在 `b` 对 `c` 处失配，查 pi[4]=3，说明 `aba` 这段不用重比，让 P 的第 3 个字符（下标 3 的 `b`）去和 T 当前的 `b` 比——正好相等，继续往后，`c`、`a` 依次对上，匹配成功，起始位置是下标 2。整个过程 i 只往前走，没有回头。

## 考研的 next 和 nextval：同一张表，换个下标

408 教材用 1 起始的下标，next[j] 表示 P 的第 j 个字符失配时，j 应该回退到哪个位置。它和 pi 的关系是 `next[1] = 0`，`next[j] = pi[j-2] + 1`（j ≥ 2）。套到我们的例子：

| j | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| 字符 | a | b | a | b | a | c | a |
| next[j] | 0 | 1 | 1 | 2 | 3 | 4 | 1 |
| nextval[j] | 0 | 1 | 0 | 1 | 0 | 4 | 0 |

nextval 是 next 的优化版：如果回退到的那个字符和刚失配的字符相同，那这次回退注定还会失配，不如一步跳到底。比如 j=3 时字符是 `a`，next[3]=1，而 P 的第 1 个字符也是 `a`，既然主串当前字符已经和 `a` 不等了，回退过去还是比 `a`，纯属浪费，所以 nextval[3] 直接等于 nextval[1]=0。j=5、j=7 同理。j=6 时字符是 `c`，next[6]=4，第 4 个字符是 `b`，不一样，保留 4。

考试时我给自己定的顺序是：先算 pi（定义最不容易记混），再换算 next，最后逐格检查要不要修正成 nextval。直接背 next 的递推公式我试过，考场上很容易把下标错一位。

## C 代码验证

光手算不放心，我把算法写成 C 跑了一遍，核心就是两个 while 回退——建表和匹配用的是同一个回退逻辑，这一点想通之后代码就不用背了：

```c
#include <stdio.h>
#include <string.h>

// pi[i] = pattern[0..i] 的最长相等真前缀与真后缀长度
void build_pi(const char *p, int *pi) {
    int m = strlen(p);
    pi[0] = 0;
    for (int i = 1, k = 0; i < m; i++) {
        while (k > 0 && p[i] != p[k]) k = pi[k - 1];  // 回退，不清零
        if (p[i] == p[k]) k++;
        pi[i] = k;
    }
}

// 返回 pattern 在 text 中首次出现的下标，找不到返回 -1
int kmp_search(const char *text, const char *pattern) {
    int n = strlen(text), m = strlen(pattern);
    int pi[64];
    build_pi(pattern, pi);
    for (int i = 0, k = 0; i < n; i++) {
        while (k > 0 && text[i] != pattern[k]) k = pi[k - 1];
        if (text[i] == pattern[k]) k++;
        if (k == m) return i - m + 1;
    }
    return -1;
}

int main(void) {
    const char *pattern = "ababaca";
    int pi[64];
    build_pi(pattern, pi);
    printf("pattern = %s\npi      = ", pattern);
    for (int i = 0; pattern[i]; i++) printf("%d ", pi[i]);
    printf("\nindex   = %d\n", kmp_search("abababacaba", pattern));
    printf("index   = %d\n", kmp_search("abacaba", pattern));
    return 0;
}
```

编译运行，输出是：

```text
pattern = ababaca
pi      = 0 0 1 2 3 0 1
index   = 2
index   = -1
```

pi 和我手算的一格不差，`abababacaba` 里在下标 2 处找到，换成没有这个模式串的 `abacaba` 返回 -1。手算和程序对上，这一刻我才算真的放心。

最后记两个容易混的点。第一，复杂度：建表 O(m)、匹配 O(n)，合起来 O(n+m)，关键就是 i 永不回退、k 的回退总量也被增加总量 bound 住。第二，pi、next、nextval 三张表本质是同一份信息，区别只在下标约定和是否跳过注定失败的比较；做题时先看清题目用的是哪种定义，再动手算，别拿背的数字直接套。
