# 代码与工具

本页汇总小组做实验、写证明时用到的环境、工具和代码仓库结构。

---

## 一、代码仓库结构

主仓库：https://github.com/xw-011-xw/decoupling

```
decoupling/
├── README.md           # 项目简介
├── docs/               # 非 Wiki 文档（设计稿、临时笔记）
├── experiments/        # 数值实验代码
│   ├── decoupling_numerics/   # Decoupling 常数数值验证
│   └── schrodinger/           # Schrödinger 方程模拟
├── proofs/             # 证明草稿（LaTeX）
│   ├── notes/                 # 组会草稿
│   └── drafts/                # 论文初稿
└── scripts/            # 杂项脚本
```

> 新成员克隆主仓库：`git clone git@github.com:xw-011-xw/decoupling.git`

---

## 二、开发环境

### Python（数值实验）
- **版本：** Python 3.11+
- **推荐环境管理：** `conda` 或 `uv`
- **核心依赖：**
  ```bash
  numpy scipy matplotlib jupyter
  ```
- **安装：**
  ```bash
  conda create -n decoupling python=3.11
  conda activate decoupling
  pip install numpy scipy matplotlib jupyter
  ```

### LaTeX（写证明 / 论文）
- **发行版：** macOS 用 MacTeX，Windows 用 MiKTeX
- **编辑器：** VS Code + LaTeX Workshop 插件，或 Overleaf
- **常用包：** `amsmath, amssymb, amsthm, mathrsfs, bm`
- **组内论文模板：** 见 `proofs/drafts/template.tex`（待补）

---

## 三、常用工具

| 工具 | 用途 | 备注 |
|---|---|---|
| **Git + GitHub** | 代码与版本管理 | 已配 SSH key |
| **Wiki**（本站） | 协作文档 | 本地克隆在 `~/decoupling-wiki` |
| **Overleaf** | 合写 LaTeX 论文 | 组内共享项目链接见群公告 |
| **Zotero** | 文献管理 | 浏览器已装连接器，见 [文献列表](Literature) |
| **腾讯会议** | 线上组会 | 周一晚固定会议号 |

---

## 四、代码规范（粗略版）

- Python：函数加 docstring，关键步骤写注释，不要把调试 print 提交上去
- LaTeX：提交前本地编译一次确认无 warning；不要用 `\def` 自定义已有命令
- Git commit 信息用中文短句，比如 `修复 decoupling_numerics 中的归一化 bug`

---

## 五、常见问题

**Q：clone 主仓库时 Permission denied？**
A：检查 SSH key 是否已加到 GitHub：`ssh -T git@github.com`，应返回 `Hi xw-011-xw!`。

**Q：Wiki 和主仓库有什么区别？**
A：见 [[Home]] 首页说明。简单说：代码进主仓库，文档进 Wiki。

**Q：想新加一个工具 / 环境怎么写进这页？**
A：直接在本地 `~/decoupling-wiki/Code-and-Tools.md` 改完 push，或者在网页上点 Edit。
