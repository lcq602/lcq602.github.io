---
title: "Python pathlib 入门：路径不再拼字符串，我把 os.path 的老代码全换了"
date: 2026-12-23T09:30:00+08:00
description: "以前拼路径靠 os.path.join 和字符串切割，换成 pathlib 之后，路径变成了能直接操作的对象，代码短了一截，坑也少了。"
categories:
  - 学习
tags:
  - Python
  - pathlib
  - 文件处理
image: "/img/posts/learning-python-pathlib/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我以前写 Python 处理文件，路径这块全是字符串功夫：`os.path.join(base, "data", name)` 拼一截，`os.path.splitext(name)[0]` 切一截，再 `os.path.exists(p)` 判断一下。能跑，但每次都要想一遍哪个函数在哪个模块里，`os.path` 还是 `os`。直到有次把一个小脚本从 Windows 挪到 Linux，路径里写死的反斜杠直接让我翻车，我才认真去学了标准库里的 `pathlib`。学完的感受很简单：路径本来就不是字符串，它是一个对象，早该这么用了。

## 拼路径：一个斜杠就够了

`pathlib` 的核心是 `Path` 类。拼路径不用函数，用 `/` 运算符，就像在文件管理器里一层层往下走：

```python
from pathlib import Path

base = Path("data") / "2026" / "notes"
file = base / "readme.md"
print(file)        # data/2026/notes/readme.md
print(file.name)   # readme.md
print(file.stem)   # readme
print(file.suffix) # .md
print(file.parent) # data/2026/notes
```

这段我本地跑过，输出和注释一致。几个属性记一遍就够用了：`name` 是完整文件名，`stem` 是去掉扩展名的部分，`suffix` 是扩展名（带点），`parent` 是上一级目录。以前要调三个 `os.path` 函数才能拿到的东西，现在点一下就出来，而且编辑器能自动补全，不用背函数名。

还有一个我很喜欢的细节：`Path` 会自动处理分隔符。在 Windows 上打印出来是反斜杠，在 Linux 上是正斜杠，你写的代码一个字都不用改。跨平台的坑，它替你填了。

## 找文件：glob 比 os.walk 好读得多

以前递归找文件，我得写 `os.walk` 三层循环，再在里面判断扩展名。现在一行 `rglob`：

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as tmp:
    root = Path(tmp)
    (root / "a.txt").write_text("hello", encoding="utf-8")
    (root / "b.md").write_text("# title", encoding="utf-8")
    sub = root / "sub"
    sub.mkdir()
    (sub / "c.txt").write_text("world", encoding="utf-8")

    txts = sorted(p.name for p in root.rglob("*.txt"))
    print(txts)  # ['a.txt', 'c.txt']
    print((root / "a.txt").read_text(encoding="utf-8"))  # hello
    print((root / "a.txt").stat().st_size)               # 5
```

`glob("*.txt")` 只找当前层，`rglob` 连子目录一起递归找。读写小文件也不用再写 `with open(...)` 三行，`read_text` / `write_text` 直接搞定，记得把 `encoding="utf-8"` 写上，不然在 Windows 上默认编码可能会咬你一口。`stat().st_size` 拿文件大小，`exists()`、`is_file()`、`is_dir()` 判断状态，都是方法，不用再去 `os.path` 里翻。

## 我现在的使用习惯

换过来之后，我给自己定了几条小规矩。第一，新代码一律 `from pathlib import Path`，路径变量从头到尾都是 `Path` 对象，只有在传给不认识它的旧库时才 `str(p)` 转一下——大多数现代库其实直接接受 `Path`。第二，项目根目录这样定位：`ROOT = Path(__file__).resolve().parent`，再往下拼，再也不依赖「从哪个目录启动脚本」，这个坑我踩过不止一次。第三，建目录用 `mkdir(parents=True, exist_ok=True)`，父目录不存在自动建、已存在也不报错，省掉一层判断。

当然 `os.path` 没被废弃，老代码也不用急着全改。但只要是新写的脚本，我已经想不出还用字符串拼路径的理由了。路径是对象，操作它的方法就长在它身上，这才是顺手的样子。
