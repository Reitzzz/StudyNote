# 模块、包与 import

## 目录

- [1. 模块是什么](#1-模块是什么)
- [2. import 的常见写法](#2-import-的常见写法)
- [3. 程序入口](#3-程序入口)
- [4. 包与目录结构](#4-包与目录结构)
- [5. 导入路径与常见问题](#5-导入路径与常见问题)
- [6. 从入口追踪调用链](#6-从入口追踪调用链)
- [7. 读 AI 代码时重点检查](#7-读-ai-代码时重点检查)
- [8. 自测](#8-自测)

---

## 1. 模块是什么

一个 `.py` 文件就是一个模块。模块用于组织函数、类和常量，避免把整个程序放进一个文件。

例如 `price.py`：

```python
TAX_RATE = 0.06


def total_with_tax(price: float) -> float:
    return price * (1 + TAX_RATE)
```

另一个文件可以导入并使用它：

```python
import price

print(price.total_with_tax(100))
```

## 2. import 的常见写法

导入整个模块：

```python
import json

text = json.dumps({"ok": True})
```

只导入需要的名称：

```python
from pathlib import Path

current = Path.cwd()
```

使用别名：

```python
import datetime as dt

today = dt.date.today()
```

不建议使用星号导入：

```python
# 不推荐：名称来自哪里不清楚，还可能互相覆盖
from pathlib import *
```

## 3. 程序入口

Python 文件既可以被直接运行，也可以被其他模块导入。

```python
def main() -> None:
    print("程序启动")


if __name__ == "__main__":
    main()
```

当文件被直接运行时，`__name__` 等于 `"__main__"`；被导入时则是模块名。这样可以避免导入模块时意外启动程序。

可直接运行：

```powershell
python .\main.py
```

按模块运行：

```powershell
python -m package_name.main
```

在包项目中，`python -m` 通常比直接运行内部文件更可靠，因为它会按包结构解析导入。

## 4. 包与目录结构

包是一组模块组成的目录。常见结构：

```text
my_app/
├── main.py
├── app/
│   ├── __init__.py
│   ├── service.py
│   └── storage.py
└── tests/
    └── test_service.py
```

`main.py`：

```python
from app.service import run


def main() -> None:
    run()


if __name__ == "__main__":
    main()
```

`app/service.py`：

```python
from app.storage import load_items


def run() -> None:
    items = load_items()
    print(f"共 {len(items)} 项")
```

`app/storage.py`：

```python
def load_items() -> list[str]:
    return ["A", "B"]
```

## 5. 导入路径与常见问题

### 5.1 模块名冲突

不要把文件命名成 `json.py`、`typing.py`、`threading.py` 等标准库模块名，否则可能导入自己的文件而不是标准库。

### 5.2 循环导入

如果 `a.py` 导入 `b.py`，同时 `b.py` 又在顶层导入 `a.py`，可能产生循环导入错误。

优先解决方法：

* 把共同的数据结构放进第三个模块。
* 调整职责，让依赖只朝一个方向。
* 仅在确有必要时把导入移进函数；这通常只是局部缓解，不是首选架构。

### 5.3 导入时执行副作用

模块顶层代码会在第一次导入时运行：

```python
# 不推荐在模块顶层启动网络服务或写文件
print("模块被导入")
```

常量、函数和类适合放在模块顶层；启动服务、删除文件、迁移数据等动作应放在显式入口中。

## 6. 从入口追踪调用链

阅读陌生项目时，可以按下面顺序：

1. 找 `main.py`、`app.py`、`__main__.py` 或启动脚本。
2. 搜索 `if __name__ == "__main__"`。
3. 看入口调用了哪个 `main()`、`run()` 或框架启动函数。
4. 沿导入找到业务服务层。
5. 继续找到文件、数据库和网络写入点。

例如：

```text
main.py
  → app.service.run()
    → app.storage.load_items()
    → app.storage.save_items()
```

先理解主路径，再阅读工具函数。不要从文件列表第一个文件开始逐行扫完整个项目。

## 7. 读 AI 代码时重点检查

* 新模块是否真的需要，还是已有模块已经承担该职责？
* 导入方向是否清楚，是否出现循环导入？
* 是否在模块导入阶段执行了写文件、访问网络或启动线程？
* 导入名称是否遮蔽标准库或局部变量？
* 新入口是否仍然经过原有的校验、事务和错误处理？
* AI 是否复制了一份已有函数，造成两个实现逐渐分叉？

快速查看模块来自哪里：

```python
import json

print(json.__file__)
```

## 8. 自测

### 题目 1：模块的含义

一个小工具把解析、业务规则和数据库操作全部塞进 `main.py`。请判断 `.py` 文件在 Python 中扮演什么角色，以及按职责拆分能改善哪些边界。

<details>
<summary>点击查看答案</summary>

一个 `.py` 文件就是模块。按业务职责拆分模块能让导入关系、测试边界和副作用位置更清楚；但也不应把每个小函数都拆成单独文件。

</details>

### 题目 2：导入方式

同事分别使用模块导入、名称导入和星号导入。请说明前两种各自怎样调用目标函数，并判断第三种为何让代码来源难以追踪。

<details>
<summary>点击查看答案</summary>

前者使用 `json.loads()`，后者直接使用 `loads()`。星号导入会让名称来源不明，还可能覆盖当前模块名称。

</details>

### 题目 3：程序入口

分别设想“直接运行此文件”和“被测试文件导入”两条路径。请判断 `run_report()` 是否执行，以及决定分支的变量取值。

```python
def run_report():
    print("生成报表")

if __name__ == "__main__":
    run_report()
```

<details>
<summary>点击查看答案</summary>

直接运行时 `__name__` 等于 `"__main__"`，因此调用 `run_report()` 并打印“生成报表”；被导入时 `__name__` 是模块名，条件为假，不会意外生成报表。

</details>

### 题目 4：按模块运行

包内入口引用同包其他模块。请解释 `python -m package.main` 怎样建立正确导入上下文，以及直接运行内部文件为何可能失败。

<details>
<summary>点击查看答案</summary>

`-m` 按包结构定位模块，正确设置导入上下文。直接运行包内部文件可能让项目根目录不在模块搜索路径中，导致导入失败。

</details>

### 题目 5：包结构与依赖方向

依赖链原本是入口层调用业务层、业务层调用存储层；现在存储层反向导入业务层。请画出口头调用方向并判断潜在后果。

<details>
<summary>点击查看答案</summary>

通常不合理，会反转依赖并可能形成循环导入。共同类型可移到第三个更基础模块，或重新划分职责，让依赖保持单向。

</details>

### 题目 6：模块名冲突

日志功能突然导入了项目自己的同名文件。请根据诊断输出判断应观察什么路径，以及确认名称遮蔽后应怎样修正。

```python
import logging

print(logging.__file__)
```

<details>
<summary>点击查看答案</summary>

`logging.__file__` 显示实际导入文件路径；如果指向项目内的 `logging.py`，就是名称遮蔽。应把本地文件改成不冲突的名称并更新导入，不要修改搜索路径掩盖问题。

</details>

### 题目 7：导入副作用

假设测试只想导入一个函数，却因此自动迁移数据库并启动线程。请指出副作用是在什么时机发生的，以及动作应由哪一层显式触发。

<details>
<summary>点击查看答案</summary>

任何导入该模块的测试或工具都会触发写入和线程，难以控制且可能重复执行。应把动作放进显式函数，由程序入口决定何时调用。

</details>

### 题目 8：追踪调用链

面对几十个模块时，请选择“沿入口调用链向下追踪”或“先读完全部工具文件”，并用信息相关性解释选择。

<details>
<summary>点击查看答案</summary>

应沿入口的实际调用搜索函数定义和调用方，直到业务服务及数据边界。工具模块只在主路径引用到时再读，可避免被无关代码淹没。

</details>

### 题目 9：审查 AI 新模块

新建的 `helpers2.py` 复制了旧解析逻辑。请说明如何用定义与调用方搜索判断复用还是新建，并指出复制方案的长期成本。

<details>
<summary>点击查看答案</summary>

先搜索现有函数和全部调用方，判断能否直接复用或在唯一共享位置修复。复制会产生两个逐渐分叉的实现；只有职责确实不同且接口明确时才新建模块。

</details>
