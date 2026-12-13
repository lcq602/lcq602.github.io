---
title: "SQLite 入门：一个文件就是一个数据库，我拿它存待办清单"
date: 2026-12-13T09:35:00+08:00
description: "不用装服务、不用开端口，Python 自带的 sqlite3 就能建表、插入、更新和查询，顺便聊聊它适合什么、不适合什么。"
categories:
  - 学习
tags:
  - SQLite
  - 数据库
  - 开发实践
  - Python
image: "/img/posts/learning-sqlite-intro/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我以前给小工具存数据，第一反应永远是写个 JSON 文件。待办清单、配置、抓下来的记录，全塞进一个 `data.json`，读的时候 `json.load`，改完再整体写回去。数据少的时候确实省事，可一旦要「只查没做完的」「按时间排序」「改其中一条」，我就得自己写一堆遍历和过滤的代码，写着写着就开始怀疑：这不就是在手搓一个简陋版数据库吗？

后来我才认真看了一眼 SQLite。它的定位一句话就能说清：**一个文件就是一个完整的数据库**，不需要单独装服务、不需要开端口、不需要账号密码，程序直接打开那个 `.db` 文件就能读写。更方便的是，Python 标准库自带 `sqlite3` 模块，连 `pip install` 都省了。手机 App、浏览器、我平时用的 Cloudflare D1，底层其实都是它——它大概是世界上部署得最广的数据库，只是平时躲在文件里不露面。

## 用它存一个待办清单

下面这段代码我实际跑过：建表、插入三条待办、把其中一条标成已完成、最后查出还没做完的。

```python
import sqlite3

conn = sqlite3.connect("todo.db")          # 文件不存在就自动新建
conn.row_factory = sqlite3.Row             # 让查询结果能按列名取值
cur = conn.cursor()

cur.execute("""
CREATE TABLE IF NOT EXISTS todos (
    id    INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    done  INTEGER NOT NULL DEFAULT 0
)
""")

# 插入：用 ? 占位符传参，千万别自己拼字符串
cur.executemany(
    "INSERT INTO todos (title) VALUES (?)",
    [("背 50 个单词",), ("写今天的博客",), ("跑步 3 公里",)],
)
conn.commit()                              # 不 commit，数据不会真正落盘

# 把「写今天的博客」标成已完成
cur.execute("UPDATE todos SET done = 1 WHERE title = ?", ("写今天的博客",))
conn.commit()

# 查询还没做完的
for row in cur.execute("SELECT id, title FROM todos WHERE done = 0 ORDER BY id"):
    print(row["id"], row["title"])

conn.close()
```

运行输出：

```text
1 背 50 个单词
3 跑步 3 公里
```

跑完之后目录里会多一个 `todo.db`，只有 12 KB。把这个文件拷到另一台机器上，数据就跟着走了，备份就是复制一个文件——这是我觉得它最舒服的一点。

## 三个我一开始踩的点

**第一，`?` 占位符不是可选项。** 刚开始我图省事，想用 f-string 把标题拼进 SQL 里。问题是标题里只要带个单引号，语句就崩了；更糟的是，如果标题来自用户输入，拼字符串就是标准的 SQL 注入入口。用 `?` 传参，驱动会把值当作纯数据处理，不会当作 SQL 的一部分。这一条我现在写任何数据库代码都先想起来。

**第二，不 `commit` 就不落盘。** SQLite 默认开启事务，`INSERT`、`UPDATE` 执行完只是暂存在事务里，程序直接退出的话数据就没了。我第一次试的时候就忘了提交，查的时候表是空的，还以为是查询写错了。养成习惯：写完一批数据就 `conn.commit()`，或者用 `with conn:` 把一组操作包成一个事务，要么全成功、要么全回滚。

**第三，`IF NOT EXISTS` 只保证表不重复建，不保证数据不重复插。** 我把上面这段脚本连跑了两次，输出里就多出了第 4、6 条——三条待办被原样又插了一遍。这其实是好事，它提醒我：建表和灌种子数据是两回事，真要防重复，得靠唯一约束（`UNIQUE`）或者先查后插，而不是指望建表语句。

另外一个小技巧是 `conn.row_factory = sqlite3.Row`，加上之后查询结果能用 `row["title"]` 按列名取值，不用数下标 `row[1]`。表结构一改，数下标的代码最容易悄悄取错列，按名字取就稳得多。

## 它适合什么，不适合什么

我的判断是：**单机、单用户、数据量在几十万行以内**的场景，SQLite 几乎是默认答案。桌面工具的本地存储、手机 App 的离线数据、爬虫和脚本的结果落盘、小网站的后端——这些我都愿意直接用它，零运维成本，还自带事务和索引，比自己维护 JSON 文件可靠得多。

它的短板也很明确：**并发写入**。同一时刻只有一个写事务能进行，多个进程同时写会互相等锁（`database is locked` 这个报错我见过不止一次）；它也不适合多台服务器共享同一份数据的场景，那种情况老老实实上 MySQL 或 PostgreSQL。判断标准其实就一条：数据是不是只归一个程序、一个用户管。是，就用 SQLite；不是，再考虑上服务型数据库。

回头看，我以前手搓 JSON 过滤代码的那些下午，本质上是在重新发明一个更差的 SQLite。现在我的顺序反过来了：先想这份数据要不要查询、排序、局部更新，要的话直接建表，文件还是一个文件，只是这次有人帮我把活干对了。
