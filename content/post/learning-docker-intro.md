---
title: "Docker 入门：把 Python 小服务装进集装箱，换台机器一条命令跑起来"
date: 2026-12-17T09:35:00+08:00
description: "从一个零依赖的 Python 小服务开始，写 Dockerfile、构建镜像、映射端口，搞清镜像和容器的区别，以及 0.0.0.0 这个最容易踩的坑。"
categories:
  - 学习
tags:
  - Docker
  - 容器
  - 开发实践
  - Python
image: "/img/posts/learning-docker-intro/cover.jpg"
background_position: "center center"
background_brightness: 0.72
---

我以前部署小服务，最怕的不是写代码，是换机器。在自己电脑上跑得好好的，搬到服务器上就开始连环报错：Python 版本不对、某个库没装、装上了版本又冲突。每次都要对着报错一点点补环境，补完还说不清到底改了什么。后来我才理解 Docker 解决的正是这件事：**把程序和它需要的环境一起打包，搬到哪台机器都用同一份**。集装箱这个比喻被说烂了，但确实贴切——货物不用关心船长什么样，船也不用关心箱子里装的是什么。

先把两个词分清，后面就顺了。**镜像（image）**是打包好的模板，只读，像一份安装包加说明书；**容器（container）**是镜像跑起来的实例，可以启动、停止、删掉重来。同一个镜像能同时跑好几个容器，互不干扰。`Dockerfile` 则是写给 Docker 的打包说明书：用什么基础环境、拷哪些文件、启动时执行什么命令。

## 一个最小例子

我特意选了个零依赖的小服务，只用 Python 标准库，这样注意力全在 Docker 本身上。`app.py` 监听 8000 端口，返回一行带环境变量的问候：

```python
import os
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = f"hello from container, APP_NAME={os.getenv('APP_NAME', 'demo')}\n".encode()
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

if __name__ == "__main__":
    HTTPServer(("0.0.0.0", 8000), Handler).serve_forever()
```

这段我先在本地直接跑过，`APP_NAME=blog-demo python3 app.py` 之后 `curl http://127.0.0.1:8000/` 返回 `hello from container, APP_NAME=blog-demo`，服务本身没问题，再往容器里装。注意监听地址写的是 `0.0.0.0`，这是全篇最重要的一个细节，下面会说为什么。

然后是 `Dockerfile`，只有五行：

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY app.py .
EXPOSE 8000
CMD ["python", "app.py"]
```

逐行看：`FROM` 选基础镜像，`python:3.12-slim` 是官方的精简版，比完整版小很多，日常够用；`WORKDIR` 设定容器内的工作目录；`COPY` 把本地的 `app.py` 拷进镜像；`EXPOSE` 只是声明「这个容器打算用 8000 端口」，本身不做映射；`CMD` 是容器启动时执行的命令，写成数组形式能让进程直接收到停止信号，关容器时更干净。

构建和运行两条命令：

```bash
docker build -t blog-demo .
docker run --rm -p 8080:8000 -e APP_NAME=blog-demo blog-demo
```

`docker build -t blog-demo .` 按当前目录的 Dockerfile 构建镜像并打上名字 `blog-demo`。`docker run` 把镜像跑成容器：`--rm` 表示容器停了就自动删掉，不留垃圾；`-e APP_NAME=blog-demo` 把环境变量传进去，配置和代码就此分开，同一镜像换个名字不用重新构建；最关键的是 `-p 8080:8000`，把宿主机的 8080 端口映射到容器的 8000。这时在宿主机上 `curl http://127.0.0.1:8080/`，应该就能看到那行 `hello from container, APP_NAME=blog-demo`。

## 三个我一开始踩的点

**第一，监听 `127.0.0.1` 在容器里等于把自己关在门内。** 本地开发时绑 `127.0.0.1` 没问题，但容器有自己独立的网络空间，绑回环地址意味着只有容器内部能访问，端口映射进来也敲不开门。服务要绑 `0.0.0.0`（所有网卡），再靠 `-p` 决定对外暴露哪个端口。我第一次容器跑起来了却 curl 不通，查了半天，最后就是这一行。

**第二，`-p` 的顺序是「宿主机:容器」，别写反。** `-p 8080:8000` 是访问宿主机 8080 转到容器 8000。写反了要么连不上，要么和别的服务撞端口。还有个常见误会：`EXPOSE` 写了不等于端口通了，它只是文档性质的声明，真正的映射只发生在 `docker run -p`。

**第三，容器里写的数据，删掉容器就没了。** 容器是临时的，`--rm` 一停就清干净。日志、上传文件、SQLite 数据库这类要留的东西，得用卷（volume）挂到宿主机上，比如 `-v ./data:/app/data`，让数据住在容器外面。把「程序」和「数据」分开，是我觉得 Docker 最值得内化的一条习惯：镜像可以随时重建，数据必须有自己的家。

另外一个省时间的细节是构建缓存。Docker 按层缓存，`Dockerfile` 里靠前的指令没变就直接复用。真项目里我会把 `COPY requirements.txt` 和装依赖放在拷源码之前——代码天天改、依赖不常改，这样改一行代码不用重装全部依赖，构建能从几分钟变几秒。顺手再加一个 `.dockerignore`，把 `.git`、虚拟环境、缓存目录排除在构建上下文之外，免得把几百 MB 的垃圾塞进镜像。

## 它适合什么，不适合什么

我的判断是：**只要服务要离开自己的电脑，Docker 就值得用**。部署到服务器、给别人演示、CI 里跑测试，环境一致性能省掉大量「我这儿是好的」式扯皮。反过来，纯本地的小脚本、一次性的数据处理，套一层容器纯属自找麻烦，直接跑就行。还有一类情况要小心：带图形界面、要访问宿主机硬件的程序，容器化会处处别扭，先想清楚再动手。

回头看，我以前在服务器上手动补环境的那些晚上，本质上是在用肉身维护一份没写下来的环境清单。Dockerfile 把这份清单写成了代码，还能进 Git、能评审、能回滚。下一步我打算学 Docker Compose，把「应用 + 数据库」这种多容器组合也写成一个文件——毕竟真实项目里，集装箱从来不是单独出现的。
