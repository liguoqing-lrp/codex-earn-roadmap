# Day 3-5：Python 速通（不求精通，只求看懂）

> 目标：能看懂一段 50 行的 Python 脚本在做什么
> 时间：3 天，每天 3-5 小时
> 方法：用 Codex 写代码，你一行一行问"这行是什么意思"

---

## 为什么只学这 6 个东西？

因为你 90% 的外包单子只需要这些：

1. **变量和数据类型** — 存数据
2. **条件判断 (if/else)** — 做选择
3. **循环 (for/while)** — 重复做事
4. **函数 (def)** — 封装一段逻辑
5. **文件读写** — 读 Excel / 写结果
6. **列表和字典** — 存一堆数据

---

## Day 3：变量 + 条件 + 循环（2-3 小时）

### 1. 变量和数据类型

```python
# 数字
age = 25
price = 19.99

# 字符串（文字）
name = "张三"
greeting = f"你好，{name}"   # f-string，模板字符串

# 布尔值（真假）
is_paid = True
is_admin = False

# 打印（调试必用）
print(greeting)
print(f"年龄：{age}，价格：{price}")
```

### 2. 条件判断

```python
score = 85

if score >= 90:
    print("优秀")
elif score >= 60:
    print("及格")
else:
    print("不及格")
```

### 3. 循环

```python
# for 循环：遍历列表
fruits = ["苹果", "香蕉", "橘子"]
for fruit in fruits:
    print(f"水果：{fruit}")

# for + range：重复 N 次
for i in range(5):
    print(f"第 {i+1} 次")

# while 循环：满足条件就一直跑
count = 0
while count < 3:
    print(f"计数：{count}")
    count += 1
```

### Day 3 练习

让 Codex 帮你写代码，然后逐行解释：

```python
# 练习1：猜数字游戏（Codex 生成，你解释每一行）
# 练习2：打印九九乘法表
# 练习3：判断一个数是奇数还是偶数
```

---

## Day 4：函数 + 列表/字典（2-3 小时）

### 4. 函数

```python
# 定义函数
def calculate_total(price, quantity):
    """计算总价"""
    return price * quantity

# 调用函数
total = calculate_total(19.99, 3)
print(f"总价：{total}")

# 带默认参数的函数
def greet(name, language="中文"):
    if language == "中文":
        return f"你好，{name}！"
    else:
        return f"Hello, {name}!"
```

### 5. 列表和字典

```python
# 列表 — 有序的数据集合
tasks = ["写代码", "测试", "部署"]
tasks.append("写文档")       # 添加元素
print(tasks[0])              # 取第一个
print(len(tasks))            # 长度

# 字典 — 键值对
user = {
    "name": "张三",
    "age": 25,
    "vip": True
}
print(user["name"])
user["level"] = 5            # 添加新键值对

# 遍历字典
for key, value in user.items():
    print(f"{key}: {value}")
```

### Day 4 练习

```python
# 练习1：写一个函数，接收一个列表，返回最大值
# 练习2：用字典存联系人（姓名→电话），支持增删查
# 练习3：写一个简单的待办事项管理器（增删查改）
```

---

## Day 5：文件读写 + 综合串讲（3-4 小时）

### 6. 文件读写

```python
# 读取文本文件
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()
    print(content)

# 逐行读取
with open("data.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())

# 写入文件
with open("output.txt", "w", encoding="utf-8") as f:
    f.write("这是第一行\n")
    f.write("这是第二行\n")
```

### 综合练习：数据处理脚本

```python
# 场景：读取一个成绩单（每行格式：姓名,分数）
# 计算平均分、最高分，统计及格人数，输出到新文件

# Codex 写这段代码，你逐行解释
```

### Python 常见错误速查

| 错误信息 | 含义 | 解决方法 |
|----------|------|----------|
| `IndentationError` | 缩进错误 | Python 用空格缩进，检查对齐 |
| `NameError: name 'xxx' is not defined` | 变量没定义 | 检查拼写或是否忘了定义 |
| `TypeError` | 类型错误 | 比如把字符串和数字加在一起 |
| `FileNotFoundError` | 文件不存在 | 检查路径 |
| `KeyError` | 字典里没这个键 | 用 `.get()` 代替 `[]` |

---

## Day 5 验收标准

- [ ] 能写出：变量、if/else、for 循环、函数、文件读写
- [ ] 能看懂一段 50 行的 Python 脚本并解释每一行
- [ ] 完成综合练习：成绩单处理脚本

---

## 如何用 Codex 学 Python？

**核心方法**：让 Codex 写，你问。

```
提示词模板：
"用 Python 写一个 [功能描述]，只写代码，不要解释。"
→ Codex 写完后 →
"解释这段代码每一行在做什么，用大白话。"
```

---

## 下一步

完成 Python 速通后 → 进入 Day 6-7：第一个小工具项目！
