# deeplearning-from-scratch

学习《动手学深度学习》（Dive into Deep Learning）新版 [smolix/d2l-neu](https://github.com/smolix/d2l-neu) 的个人笔记与代码，使用 PyTorch，在纯 CPU 环境下运行。

## 环境

- Python 3.12（由 uv 管理）
- PyTorch 2.11.0 / torchvision 0.26.0（CPU 版，来自 `https://download.pytorch.org/whl/cpu`）
- `d2l` 库直接从 d2l-neu 的 GitHub 仓库安装，具体 commit 记录在 `uv.lock` 中

注意：PyPI 上的 `d2l` 包对应旧版书，本项目不使用它。

## 安装

先安装 [uv](https://docs.astral.sh/uv/)，然后在项目根目录执行：

```bash
uv sync
```

验证：

```bash
uv run python -c "import torch, d2l; print(torch.__version__, torch.cuda.is_available())"
# 期望输出：2.11.0+cpu False
```

## 使用

```bash
uv run jupyter lab        # 打开 notebook
uv run python xxx.py      # 运行脚本
uv add <包名>             # 添加依赖
```

把 d2l 更新到 d2l-neu 最新的 main：

```bash
uv lock --upgrade-package d2l && uv sync
```

在 VS Code 中，将 Python 解释器或 Jupyter kernel 选择为 `.venv/bin/python`。

## 说明

- 书中代码通过 `d2l.try_gpu()` 等函数选择设备，没有 GPU 时自动回退到 CPU。
- 后面的大模型章节在 CPU 上训练较慢，可以适当减小 epoch 数或数据规模。
- 目前只安装了基础依赖和 PyTorch。强化学习（gymnasium）、高斯过程（gpytorch）、超参数优化（syne-tune）和语言模型（transformers 等）章节的依赖尚未安装，需要时用 `uv add` 补充。

## License

[MIT](LICENSE)
