# The End of Software Engineering

《The End of Software Engineering: How AI Agents Are Fundamentally Restructuring the Software Paradigm》课程分享材料，包含可编辑源文件、网页幻灯片和 PDF 版本。

## 直接阅读

推荐直接下载 PDF，无需安装开发环境：

- [下载 PDF：agentic-software.pdf](./agentic-software.pdf?raw=true)
- [网页幻灯片：dist/index.html](./dist/index.html)
- [Markdown 源文件：agentic-software.md](./agentic-software.md)

> GitHub 页面通常不能直接运行完整的 Reveal.js 网页幻灯片。查看网页版时，建议克隆仓库后在本地启动静态文件服务器。

## 内容概览

这份 22 页的分享围绕一个核心问题展开：

> 当 AI Agent 接管越来越多执行，软件工程的价值会向哪里迁移？

主要内容包括：

1. 论文对软件工程范式变化的核心判断
2. 代码、运行时 Agent 与工程约束之间的关系
3. Agent 在孤立任务与持续演化中的能力差异
4. 为什么软件工程不会结束
5. 判断力与旧成长阶梯的断裂
6. 需求分析、上下文管理、多 Agent 协同与可观测性
7. 新的工程师画像与开放问题

论文观点与个人判断通过 `PAPER` / `MY TAKE` 标签区分。

## 查看网页版

在仓库根目录执行：

```bash
cd agentic-software-sharing
python3 -m http.server 8000
```

然后打开：

```text
http://localhost:8000/dist/index.html
```

## 目录结构

```text
agentic-software-sharing/
├── README.md
├── agentic-software.md
├── agentic-software.pdf
└── dist/
    ├── index.html
    └── static/
```

## 重新生成

网页版使用本地 `jyyslide-md` 主题生成。修改 Markdown 后，在 `jyyslide-md` 项目中执行：

```bash
poetry run python main.py /path/to/agentic-software-sharing/agentic-software.md
```

PDF 可通过网页版打印导出。

## 相关链接

- [返回仓库主页](../README.md)
- [jyyslide-md 项目](https://github.com/zweix123/jyyslide-md)
