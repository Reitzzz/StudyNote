# 容器：list、dict、set 与 tuple

## 目录

- [1. 如何选择容器](#1-如何选择容器)
- [2. list 列表](#2-list-列表)
- [3. dict 字典](#3-dict-字典)
- [4. set 集合](#4-set-集合)
- [5. tuple 元组](#5-tuple-元组)
- [6. 推导式](#6-推导式)
- [7. 可变对象与拷贝](#7-可变对象与拷贝)
- [8. 读 AI 代码时重点检查](#8-读-ai-代码时重点检查)
- [9. 自测](#9-自测)

---

## 1. 如何选择容器

| 类型 | 是否有序 | 能否重复 | 是否可变 | 典型用途 | 简要概念 |
| --- | --- | --- | --- | --- | --- |
| `list` | 是 | 是 | 是 | 一组按顺序排列的项目 | 数组 |
| `dict` | 是 | 键不可重复，值可重复 | 是 | 用键查找值、表达结构化记录 | 键值对 |
| `set` | 不依赖顺序 | 否 | 是 | 去重、快速成员判断、集合运算 | 集合 |
| `tuple` | 是 | 是 | 否 | 固定组合、不可变返回值 | 只读数组 |

Python 3.7 起，字典保持插入顺序是语言保证。但如果业务依赖排序，应明确排序，不要把插入顺序误当成业务规则。

## 2. list 列表

### 2.1 创建与访问

```python
names = ["Alice", "Bob", "Carol"]

print(names[0])    # 第一个
print(names[-1])   # 最后一个
print(names[1:3])  # 索引 1 到 2
```

索引越界会抛出 `IndexError`。不确定是否有元素时先判断：

```python
if names:
    print(names[0])
```
    Python 变量保存的是对象的引用。给两个变量赋值时，并不会自动复制对象；如果两个变量指向同一个可变对象，修改其中一个变量，另一个变量也会看到变化。

    ### 7.1 直接赋值：两个变量指向同一个对象


### 2.2 增删改

```python
items = ["A", "B"]
items.append("C")        # 追加单个元素
    assert alias is original
items.extend(["D", "E"])  # 逐项追加
items[0] = "AA"          # 替换索引 0 的元素
    这里的 `alias = original` 只是给同一个列表增加了一个名字，并没有创建新列表。`is` 用来判断两个变量是否指向同一个对象；因此 `alias is original` 的结果是 `True`。

    ### 7.2 浅拷贝：只复制最外层容器

    浅拷贝会创建一个新的外层列表或字典，因此直接修改外层结构不会影响原对象：
last = items.pop()       # 删除并返回末尾元素，空列表时抛出 IndexError
```

`append()` 把传入对象整体作为一个元素加入列表；`extend()` 会遍历传入的可迭代对象，把其中的元素逐个加入列表。

例如，给列表追加另一个列表：

    assert copied == ["A", "B", "C"]
    assert copied is not original
```python
first = ["A"]
    但是，浅拷贝不会继续复制内部的嵌套对象。下面的两个列表虽然是不同的外层列表，但它们的第一个元素仍然是同一个字典：
print(first)  # ["A", ["B", "C"]]

second = ["A"]
second.extend(["B", "C"])
print(second)  # ["A", "B", "C"]
```

    assert copied[0] is original[0]
两者的区别在于列表嵌套层级：`append()` 把传入的列表当成一个整体，所以结果中出现了嵌套列表；`extend()` 把列表中的元素分别取出并追加，因此结果仍是一层列表。

    可以把浅拷贝想成“只复制文件夹，不复制文件夹里面的文件”：外层列表独立了，内部字典、列表等对象仍然共享。

    ### 7.3 深拷贝：递归复制嵌套对象

    深拷贝会递归复制嵌套结构，修改副本内部的对象不会影响原对象：

letters.extend(("B", "C"))
assert letters == ["A", "B", "C"]

word = ["A"]
word.extend("BC")
assert word == ["A", "B", "C"]
```

可以记成：`append()` 是“整个放进去”，`extend()` 是“拆开逐个放进去”。如果希望把另一个列表作为一个整体保存，使用 `append()`；如果希望合并两个列表中的元素，使用 `extend()`。
    assert copied[0] is not original[0]

### 2.3 查找与排序
    浅拷贝和深拷贝的区别可以总结为：

    | 操作 | 外层容器 | 嵌套对象 | 适合场景 |
    | --- | --- | --- | --- |
    | 直接赋值 `alias = original` | 共享 | 共享 | 明确希望多个变量操作同一份数据 |
    | 浅拷贝 `original.copy()` | 新建 | 共享 | 只需要独立修改外层结构 |
    | 深拷贝 `copy.deepcopy(original)` | 新建 | 递归新建 | 需要完全独立的嵌套数据 |

    只有确实需要完全独立的嵌套结构时才使用 `copy.deepcopy()`。深拷贝可能占用更多内存和时间，而且有些对象并不适合或不能被深拷贝。数据模型更清晰时，通常优先明确数据所有权，避免到处复制。

    例如，函数接收列表后，如果函数只读取数据，可以不拷贝；如果函数需要修改数据但不能影响调用方，至少要根据嵌套层级选择浅拷贝或深拷贝：

    ```python
    def add_tag(tags):
        result = tags.copy()       # 只修改列表外层时，浅拷贝就够了
        result.append("python")
        return result


    def rename_user(users):
        result = copy.deepcopy(users)  # 要修改内部字典，使用深拷贝
        result[0]["name"] = "Bob"
        return result
    ```


```python
numbers = [3, 1, 2]

print(2 in numbers)       # True
print(numbers.index(1))   # 1，表示值 1 所在的索引

sorted_numbers = sorted(numbers)
assert numbers == [3, 1, 2]
assert sorted_numbers == [1, 2, 3]
```

`sorted()` 返回新列表；`list.sort()` 原地修改并返回 `None`：

```python
numbers.sort()
assert numbers == [1, 2, 3]
```

## 3. dict 字典

字典用于通过键找到值：

```python
user = {
    "name": "Alice",
    "age": 18,
    "enabled": True,
}
```

### 3.1 读取

```python
print(user["name"])
print(user.get("email"))              # 不存在时返回 None
print(user.get("email", "未填写"))   # 自定义默认值
```

`user["email"]` 在键不存在时抛出 `KeyError`；`get()` 适合缺失是正常情况的字段。

### 3.2 写入与删除

```python
user["email"] = "alice@example.com"
user["age"] = 19
removed = user.pop("email", None)
```

### 3.3 遍历

```python
for key, value in user.items():
    print(key, value)
```

只遍历键使用 `for key in user`，只遍历值使用 `user.values()`。

### 3.4 合并

```python
defaults = {"theme": "light", "language": "zh-CN"}
custom = {"theme": "dark"}
settings = defaults | custom

assert settings == {"theme": "dark", "language": "zh-CN"}
```

右侧相同键会覆盖左侧。涉及安全配置时，要明确哪些字段允许覆盖。

## 4. set 集合

```python
tags = {"python", "sqlite", "python"}
assert tags == {"python", "sqlite"}
```

空集合必须写成 `set()`；`{}` 是空字典。

常用操作：

```python
allowed = {"read", "write"}
requested = {"write", "delete"}

print(requested & allowed)  # 交集：共同元素
print(requested - allowed)  # 差集：未获允许的元素
print(requested | allowed)  # 并集
```

集合适合去重和成员判断，但不要依赖其显示顺序。

保留原顺序去重可以使用字典：

```python
items = ["A", "B", "A", "C"]
unique_items = list(dict.fromkeys(items))
assert unique_items == ["A", "B", "C"]
```

## 5. tuple 元组

```python
point = (120.1, 30.2)
longitude, latitude = point
```

单元素元组必须保留逗号：

```python
single = (1,)
not_tuple = (1)  # 没有逗号，这只是整数 1
```

元组本身不可增加、删除或替换元素。但元组中如果包含列表，列表内部仍可变化。

## 6. 推导式

列表推导式适合简单映射与过滤：

```python
numbers = [1, 2, 3, 4]
squares_of_even = [number * number for number in numbers if number % 2 == 0]
assert squares_of_even == [4, 16]
```

字典与集合也有推导式：

```python
names = ["Alice", "Bob"]
lengths = {name: len(name) for name in names}
first_letters = {name[0] for name in names}
```

含多层循环、复杂条件或副作用的推导式应改为普通循环。

## 7. 可变对象与拷贝

两个变量可以指向同一个列表：

```python
original = ["A", "B"]
alias = original
alias.append("C")

assert original == ["A", "B", "C"]
```

浅拷贝创建新的外层容器：

```python
original = ["A", "B"]
copied = original.copy()
copied.append("C")

assert original == ["A", "B"]
```

嵌套对象仍然共享：

```python
original = [{"name": "Alice"}]
copied = original.copy()
copied[0]["name"] = "Bob"

assert original[0]["name"] == "Bob"
```

只有确实需要完全独立的嵌套结构时才使用 `copy.deepcopy()`。数据模型更清晰时，通常不需要到处深拷贝。

下面对嵌套列表和字典进行深拷贝，修改副本不再影响原数据：

```python
import copy

original = [{"name": "Alice"}]
copied = copy.deepcopy(original)
copied[0]["name"] = "Bob"

assert original[0]["name"] == "Alice"
assert copied[0]["name"] == "Bob"
```

## 8. 读 AI 代码时重点检查

* 函数是否原地修改了调用方传入的列表或字典？
* `sort()`、`append()` 等原地方法是否被错误地当作返回新值？
* 字典键缺失是错误还是正常情况？应使用 `[]` 还是 `get()`？
* 合并字典时，哪一侧具有覆盖优先级？
* 是否错误依赖集合顺序？
* 浅拷贝是否足够，嵌套对象是否仍然共享？
* 为了去重是否破坏了原有顺序？
* 是否在遍历列表时删除其中的元素，导致后续元素被跳过？

典型错误：

```python
numbers = [3, 1, 2]
result = numbers.sort()
assert result is None
```

如果需要新列表，应使用：

```python
numbers = [3, 1, 2]
result = sorted(numbers)
assert result == [1, 2, 3]
assert numbers == [3, 1, 2]
```

## 9. 自测

### 题目 1：选择容器

为“排队播放”“按商品编号取商品”“消除重复标签”“保存固定 RGB 三元组”选择最合适的四种容器，并逐项给出选择依据。

<details>
<summary>点击查看答案</summary>

依次为 `list`、`dict`、`set`、`tuple`。选择依据是顺序、键查找、唯一性和是否需要固定不可变组合。

</details>

### 题目 2：列表索引与切片

在三元素列表上分别求最后一个元素和中间切片；随后把同样的索引操作放到空列表上，判断哪一步会失败。

<details>
<summary>点击查看答案</summary>

分别是 `"C"` 和 `["B", "C"]`。空列表取 `[0]` 抛出 `IndexError`，不确定是否有值时应先判断列表是否为空。

</details>

### 题目 3：append 与 extend

分别追踪 `first` 和 `second` 的嵌套层级。哪一个把整个列表当成单个元素，哪一个逐项加入？

```python
first = ["A"]
first.append(["B", "C"])

second = ["A"]
second.extend(["B", "C"])
```

<details>
<summary>点击查看答案</summary>

`first` 是 `['A', ['B', 'C']]`，追加了一个列表元素；`second` 是 `['A', 'B', 'C']`，逐项扩展。

</details>

### 题目 4：sorted 与 sort

不运行代码，分别确定两组 `numbers` 与 `result`。重点判断排序结果存放在哪里，以及原输入是否还保留原顺序。

```python
numbers_a = [3, 1, 2]
result_a = numbers_a.sort()

numbers_b = [3, 1, 2]
result_b = sorted(numbers_b)
```

<details>
<summary>点击查看答案</summary>

`numbers_a` 变成 `[1, 2, 3]`，`result_a` 是 `None`；`numbers_b` 仍是 `[3, 1, 2]`，`result_b` 是 `[1, 2, 3]`。`sort()` 原地修改，`sorted()` 返回新列表。

</details>

### 题目 5：字典读取和覆盖

配置中 `name` 是必填项、`nickname` 是可选项。请为两者选择 `[]` 或 `get()`；再判断合并默认配置与用户配置时哪侧赢得重复键。

<details>
<summary>点击查看答案</summary>

必填字段通常用 `[]`，缺失时立即暴露 `KeyError`；可选字段才适合 `get()`。字典合并时右侧 `custom` 覆盖左侧 `defaults`。

</details>

### 题目 6：字典遍历

把 `items()` 产生的内容拆开看：每轮循环接收到哪一对值，插入顺序会怎样反映在输出中？

```python
user = {"name": "Alice", "enabled": True}

for key, value in user.items():
    print(key, value)
```

<details>
<summary>点击查看答案</summary>

`user.items()` 逐项产生“键、值”二元组，循环把二元组拆给 `key` 和 `value`。两轮分别对应 `name/Alice` 与 `enabled/True`，顺序按字典插入顺序。

</details>

### 题目 7：集合与保序去重

两种写法都能去重，但报表要求保留首次出现次序。请判断只有哪一种能明确满足要求，并解释另一种缺少什么保证。

```python
items = ["A", "B", "A", "C"]
first = list(set(items))
second = list(dict.fromkeys(items))
```

<details>
<summary>点击查看答案</summary>

`second` 明确保留首次出现顺序，结果是 `["A", "B", "C"]`；集合不提供业务可依赖的原顺序，因此 `first` 只能保证去重，不能保证原排列。

</details>

### 题目 8：tuple 与可变成员

一个元组中保存着列表。请区分“不能替换元组位置”和“不能改变列表内容”这两个约束，判断后者是否成立。

<details>
<summary>点击查看答案</summary>

不是。元组不能替换元素引用，但若某元素是列表，仍可修改该列表内容。不可变只约束元组自身结构。

</details>

### 题目 9：推导式

按照“取值 → 条件过滤 → 表达式计算”的顺序解释推导式，列出结果，并指出复杂到什么程度时应退回普通循环。

```python
result = [number * number for number in range(1, 6) if number % 2 == 0]
```

<details>
<summary>点击查看答案</summary>

`range` 依次提供 1–5，`if` 只保留偶数 2 和 4，最左侧表达式计算平方，因此结果是 `[4, 16]`。出现多层循环、复杂条件、副作用或难以一眼看懂时，应使用普通循环。

</details>

### 题目 10：浅拷贝审查

先判断修改副本内部字典后原对象是否变化；再比较深拷贝版本的两个结果，说明差异来自哪一层对象仍被共享。

```python
original = [{"name": "A"}]
copied = original.copy()
copied[0]["name"] = "B"
```

<details>
<summary>点击查看答案</summary>

浅拷贝时，`original[0]["name"]` 也变成 `"B"`，因为只复制了外层列表，内部字典仍共享。若先 `import copy` 并改用深拷贝，原字典的值仍是 `"A"`，副本的值变成 `"B"`。是否需要深拷贝应根据数据所有权决定，不能机械添加。

</details>
