# Day 1-2：Git 基础操作速通

> 目标：用 git 把自己的代码推到 GitHub 上
> 时间：2 天，每天 3-5 小时

---

## 什么是 git？为什么需要它？

git 是一个**版本控制工具**。它帮你：
- 记录代码的每一次修改（像 Word 的修订记录）
- 多人协作不冲突
- 把代码上传到 GitHub 展示给别人看

类比：git 像是代码世界的「Ctrl+Z」超级版 + 「百度网盘」合体。

---

## 核心概念（3 分钟理解）

```
你的电脑（本地）                     GitHub（远程）
├── 工作目录（你写的代码）
├── 暂存区（git add，准备拍照）
├── 本地仓库（git commit，拍照存档）  ←── git push →  远程仓库
```

| 概念 | 大白话 |
|------|--------|
| `git init` | 在当前文件夹创建一个「时光机」|
| `git add` | 告诉 git：「这些文件我要存档」|
| `git commit` | 真的存档，附带一句说明 |
| `git push` | 把本地存档上传到 GitHub |
| `git clone` | 把 GitHub 上的项目下载到本地 |

---

## 实战：从零到 push 全流程

### Step 1：初始化一个本地项目

```powershell
mkdir my-first-project
cd my-first-project
git init                    # 初始化 git 仓库
```

你会看到 `Initialized empty Git repository in ...`，说明成功了。

### Step 2：写点代码，然后存档

```powershell
echo "print('Hello, git!')" > hello.py
git status                  # 查看 git 状态（最常用的命令）
git add hello.py            # 把文件加入暂存区
git commit -m "第一次提交：创建 hello.py"  # 存档
git status                  # 应该显示 clean
```

### Step 3：关联 GitHub 并 push

首先去 [github.com](https://github.com) 注册账号。然后：

```powershell
# 在 GitHub 上创建新仓库（比如叫 my-first-project），不要勾选 README
git remote add origin https://github.com/YOUR_USERNAME/my-first-project.git
git push -u origin master
```

> 第一次 push 需要登录 GitHub。推荐用 GitHub CLI (`gh`) 或 Personal Access Token。

### Step 4：修改代码，再存档再 push

```powershell
# 修改 hello.py
echo "name = input('你叫什么名字？')" >> hello.py
echo "print(f'你好, {name}!')" >> hello.py
git diff                    # 查看改动
git add hello.py
git commit -m "添加交互功能：询问名字并问好"
git push
```

---

## Fork + PR 流程（开源赏金的必备技能）

### Fork：把别人的仓库复制到你名下

在 GitHub 上打开别人的仓库，点击右上角 **Fork** 按钮。

### Clone → 修改 → commit → push → 开 PR

```powershell
git clone https://github.com/YOUR_USERNAME/别人的仓库名.git
cd 别人的仓库名
git checkout -b fix-bug-xxx    # 创建新分支（好习惯）
# ... 修改代码 ...
git add .
git commit -m "修复了 xxx 问题"
git push origin fix-bug-xxx
# 然后去 GitHub 网页上点「Compare & pull request」
```

---

## 常用命令速查

| 命令 | 用途 |
|------|------|
| `git status` | 查看当前状态（最常用）|
| `git add <file>` | 将文件加入暂存区 |
| `git add .` | 添加所有改动 |
| `git commit -m "说明"` | 提交存档 |
| `git push` | 推送到 GitHub |
| `git pull` | 拉取最新代码 |
| `git log` | 查看提交历史 |
| `git diff` | 查看改动内容 |
| `git checkout -b <分支名>` | 创建并切换分支 |
| `git branch` | 查看分支列表 |

---

## Day 1-2 验收标准

完成以下操作即为过关：

- [ ] 本地创建一个 git 项目，至少 commit 3 次
- [ ] push 到 GitHub 上
- [ ] fork 一个别人的仓库，clone 到本地
- [ ] 创建一个新分支，修改文件，push，开一个 PR

### 练习作业

1. 创建仓库 `codex-learning-log`，每天学习后 commit 一条记录
2. fork 一个练习仓库，提交一个修改 README 的 PR

---

## 下一步

完成 git 基础后 → 进入 [Day 3-5：Python 速通](day03-05-python-crash.md)
