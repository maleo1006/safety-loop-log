---
tags:
  - Conda
  - Python环境
  - 虚拟环境
  - RAG
  - pip
  - safety-loop
---
# Conda 环境：先确认你在用哪个 python.exe

> Java 那边跑得好好的，一切到 Safety-RAG 就全是环境问题：终端能跑、IDEA 说找不到模块；`pytest` 报 `No module named 'app'`；装没装 torch、装的是不是 CPU 版，全靠猜。
>
> 这篇把踩过的都写下来。

## 一、Java 项目好好的，为什么非得单独建个 Python 环境

| 混着装的后果 | 具体长什么样 |
|---|---|
| 版本冲突 | 项目 A 要 3.10 的旧依赖，项目 B 要 3.11 的新依赖，装一个坏一个 |
| 升级牵连 | 为了 B 升级某个库，A 第二天跑不起来了 |
| 迁移不可复现 | 换电脑重装，永远装不出一样的环境 |
| 系统 Python 被占用 | 系统那套 Python 还被别的程序用着，你改了它，别的东西坏了 |

**一个项目一个环境，这不是洁癖，是隔离事故面。**

## 二、Python、pip、Conda、虚拟环境，谁管谁

| 名词 | 是什么 | 管什么 |
|---|---|---|
| Python | 语言 + 解释器 | 跑代码 |
| pip | 包管理工具 | 装 / 卸 Python 包 |
| Conda | 环境和包管理工具 | 管 Python 版本、建环境、装包（也能装非 Python 依赖） |
| 虚拟环境 | 隔离出来的一套运行时 | 让某个项目的依赖自成一摊 |

关键区别：**pip 只会在当前解释器里装包，Conda 连"用哪个 Python"一起管。**

## 三、为什么不直接用系统 Python

因为最常见的翻车方式是"一把梭"：

```bash
pip install fastapi
pip install FlagEmbedding
pip install torch
pip install pymupdf
```

装完是能跑，但过一阵你就不知道哪个包是谁的、哪个版本是谁要的、卸哪个会连带炸掉什么。site-packages 变成垃圾桶。

```text
系统 Python（别动）
   ├── safety-rag-py311   ← 这个项目专用
   └── 以后别的项目再来一个
```

## 四、建一个指定 Python 版本的环境

```bash
# 先确认 Conda 能用
conda --version
conda env list

# 按路径建（推荐）
conda create -p D:\env\miniconda3\envs\safety-rag-py311 python=3.11

# 想按名字建就换 -n，环境会落到 Conda 默认的 envs 目录
conda create -n safety-rag-py311 python=3.11
```

| 写法 | 环境在哪 | 适合什么时候 |
|---|---|---|
| `-p 完整路径` | 我说了算 | 想放到别的盘、别的目录 |
| `-n 名字` | Conda 的 `envs` 目录下 | 不在意位置，图省事 |

建完别急着装包，先验一遍：

```bash
python -V
python -c "import sys; print(sys.executable)"
```

本机实际输出：

```text
Python 3.11.18
D:\env\miniconda3\envs\safety-rag-py311\python.exe
```

> **别只看提示符前面有没有环境名，要看 `sys.executable`。** 名字可以骗人，路径不会。

## 五、装了 Conda，PowerShell 里却说"conda 不是命令"

第一次装完就遇到：安装时没勾"加入 PATH"，或者勾了但终端没重开。后来确认它在：

```text
D:\env\miniconda3\condabin\conda.bat
```

| 症状 | 原因 | 处理 |
|---|---|---|
| `conda` 不认识 | `condabin` 不在 PATH | 加 PATH，或者重开终端 |
| `conda activate` 没反应 | shell hook 没初始化 | `conda init powershell` 后**重开**终端 |
| 激活了但包装到别处 | 提示符变了，解释器没变 | 用 `sys.executable` 核实 |

最省事的办法其实是第三条：**干脆不激活**，直接用环境的 python 全路径：

```powershell
& "D:\env\miniconda3\envs\safety-rag-py311\python.exe" -m pytest -q
& "D:\env\miniconda3\envs\safety-rag-py311\python.exe" -m uvicorn app.main:app --port 8001
```

IDEA 本质上也这么干——它不激活环境，只记一个解释器路径。
## 六、pip 和 Conda 别在同一批核心依赖上反复覆盖

| 场景 | 用哪个 | 命令 |
|---|---|---|
| 装 Python 包 | pip（多半） | `python -m pip install 包名` |
| 确认装到哪去了 | pip | `python -m pip --version` |
| 看当前环境有什么 | conda / pip | `conda list`、`python -m pip list` |

**推荐 `python -m pip` 而不是裸 `pip`**：前者明确用"当前这个解释器"的 pip；后者用 PATH 里排在前面的那个 pip，PATH 一乱包装到别的环境去了，于是就出现"我明明装了"。

一个环境里 conda 和 pip 混用不是不行，但规则是：**先 conda 装能装的，再用 pip 补缺的，别来回覆盖同一批核心依赖。**
## 七、依赖怎么交给别人，也交给三个月后的自己

| 文件 | 内容 | 干嘛用 |
|---|---|---|
| `requirements.txt` | 直接依赖（fastapi、FlagEmbedding、pymupdf、psycopg、pgvector、langchain-postgres 等） | 给人读的清单 |
| `requirements-lock.txt` | 锁定的完整版本 | 复现用，防止"我这能跑" |
| `environment.yml` | `name: safety-rag-py311` + `python=3.11` + `channels: conda-forge` | 重建环境骨架 |
| `.env.example` | 配置模板（端口、数据库 URL、LLM / Embedding / Rerank 三套 key） | 告诉别人要填什么 |
| `.env` | 真实配置 | **进 .gitignore，不进仓库** |

```bash
python -m pip freeze > requirements-lock.txt
python -m pip install -r requirements-lock.txt
conda env export > environment.yml
conda env create -f environment.yml
```

`environment.yml` 里带本机绝对路径、平台相关包是常事，迁移时要清一遍。**整个 `envs` 目录绝对不能提交到 Git**——几百 MB 到几 GB 的二进制，提交上去仓库就废了。

## 八、命令速查

| 想干什么 | 命令 |
|---|---|
| 看 Conda 版本 | `conda --version` |
| 看所有环境 | `conda env list` |
| 按路径建环境 | `conda create -p D:\env\miniconda3\envs\safety-rag-py311 python=3.11` |
| 激活（已 init 时） | `conda activate safety-rag-py311` |
| 退出 | `conda deactivate` |
| 删环境 | `conda env remove -p D:\env\miniconda3\envs\safety-rag-py311` |
| 看 Python 版本 | `python -V` |
| 看解释器真实路径 | `python -c "import sys; print(sys.executable)"` |
| 看装了哪些包 | `conda list` / `python -m pip list` |
| 装包 | `python -m pip install 包名` |
| 导出依赖 | `python -m pip freeze > requirements-lock.txt` |
| 跑测试 | `python -m pytest -q` |
| 起服务 | `python -m uvicorn app.main:app --port 8001` |





