# Day 6-7：第一个小工具 — 批量文件重命名

> 目标：用 Codex 生成完整工具，你能解释每一行，push 到 GitHub
> 时间：2 天

---

## 项目描述

写一个 Python 脚本，批量重命名文件夹里的文件。

**功能要求**：
- 读取指定文件夹下所有文件
- 按规则重命名（加前缀、加序号、替换文字、改扩展名）
- 支持「预览模式」— 先显示会怎么改，确认后再执行
- 支持撤销（把文件改回原名）

---

## Day 6：用 Codex 生成代码 + 逐行理解（3-4 小时）

### 第一步：写提示词

```
用 Python 写一个批量文件重命名工具：
1. 接收一个文件夹路径
2. 列出该文件夹下所有文件
3. 支持以下重命名模式：
   - 添加前缀：比如所有文件加 "IMG_" 前缀
   - 添加序号：比如 "photo_001.jpg", "photo_002.jpg"
   - 替换文字：把文件名中的某个词替换成另一个词
   - 改扩展名：比如 .jpeg → .jpg
4. 先预览改动，用户确认后再执行
5. 记录原名和新名的对应关系，支持撤销

写成一个完整的 Python 脚本，带命令行参数。
```

### 第二步：把代码跑起来

```powershell
cd D:\虚拟c盘\man\projects\01-file-renamer
# 创建测试文件夹
mkdir test_files
# 创建一些测试文件
echo "test1" > test_files/a.txt
echo "test2" > test_files/b.txt
echo "test3" > test_files/c.txt

# 运行脚本（根据实际脚本名调整）
python rename.py test_files --prefix "BAK_"
```

### 第三步：逐行理解

用 Codex 解释每一行代码，确保你能说出：
- 每个函数干什么
- 每个变量存什么数据
- 程序执行顺序

---

## Day 7：完善 + 写 README + push（3-4 小时）

### 完善代码

- 加注释（用 Codex 帮你写）
- 加错误处理：文件夹不存在怎么办？权限不够怎么办？
- 加彩色输出或进度提示

### 写 README.md

README 模板：

```markdown
# 批量文件重命名工具

一个 Python 命令行工具，支持批量重命名文件。

## 功能

- 添加前缀/后缀
- 按序号重命名
- 替换文件名中的文字
- 修改文件扩展名
- 预览模式 + 撤销支持

## 安装

需要 Python 3.8+

## 使用方法

python rename.py <文件夹路径> [选项]

### 示例

# 添加前缀
python rename.py ./photos --prefix "IMG_"

# 按序号重命名
python rename.py ./photos --number --format "photo_{:03d}"

# 替换文字
python rename.py ./docs --replace "草稿" "终稿"

## 许可证

MIT
```

### push 到 GitHub

```powershell
cd D:\虚拟c盘\man\projects\01-file-renamer
git init
git add .
git commit -m "完成批量文件重命名工具 v1.0"
git remote add origin https://github.com/YOUR_USERNAME/file-renamer.git
git push -u origin master
```

---

## 验收标准

- [ ] 脚本能正常运行，4 种模式都能用
- [ ] 能解释每一行代码
- [ ] 有 README.md
- [ ] 已 push 到 GitHub
- [ ] 在小红书发一条："零基础 Day 7，AI 帮我写出了第一个能用的工具！"

---

## 下一步

完成第一个项目后 → 进入 Day 8-12：第 2、3 个作品项目
