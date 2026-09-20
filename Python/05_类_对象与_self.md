# 类、对象与 self

## 目录

- [1. 类与实例](#1-类与实例)
- [2. self](#2-self)
- [3. 实例属性与类属性](#3-实例属性与类属性)
- [4. dataclass](#4-dataclass)
- [5. 继承与组合](#5-继承与组合)
- [6. 属性与特殊方法](#6-属性与特殊方法)
- [7. 何时不应该创建类](#7-何时不应该创建类)
- [8. 读 AI 代码时重点检查](#8-读-ai-代码时重点检查)
- [9. 自测](#9-自测)

---

## 1. 类与实例

类描述一类对象的数据和行为，实例是根据类创建的具体对象。

```python
class User:
    def __init__(self, name: str, enabled: bool = True) -> None:
        self.name = name
        self.enabled = enabled

    def disable(self) -> None:
        self.enabled = False


user = User("Alice")
user.disable()
assert user.enabled is False
```

`__init__` 在实例创建后初始化对象状态。

## 2. self

实例方法的第一个参数通常命名为 `self`，表示当前实例：

```python
class Counter:
    def __init__(self) -> None:
        self.value = 0

    def increment(self) -> None:
        self.value += 1
```

调用 `counter.increment()` 时，Python 会把 `counter` 自动作为 `self` 传入。

```python
counter = Counter()
counter.increment()

# 与下面的显式形式效果相同
Counter.increment(counter)
```

`self` 不是关键字，但遵循这个名称能让所有 Python 开发者立即理解代码。

## 3. 实例属性与类属性

实例属性属于单个对象：

```python
first = User("Alice")
second = User("Bob")
first.enabled = False

assert second.enabled is True
```

类属性由所有实例共享：

```python
class Account:
    category = "standard"

    def __init__(self, name: str) -> None:
        self.name = name
```

不要把可变容器误放为类属性：

```python
class BadCart:
    items = []  # 所有实例共享，通常是错误
```

正确做法是在 `__init__` 中为每个实例创建：

```python
class Cart:
    def __init__(self) -> None:
        self.items: list[str] = []
```

## 4. dataclass

只需要保存数据并进行少量校验时，标准库 `dataclass` 能减少样板代码：

代码行前的 `@` 表示应用**装饰器**：`@dataclass` 会处理紧随其后的类，默认根据标注的字段生成 `__init__`、`__repr__`、`__eq__` 等初始化、显示和相等比较方法。这里先理解它会增强类即可，装饰器本身不在本套基础笔记中展开。

```python
from dataclasses import dataclass


@dataclass
class Product:
    name: str
    price_cents: int
    enabled: bool = True


product = Product("牛奶", 350)
print(product)  # Product(name='牛奶', price_cents=350, enabled=True)
```

不可变值对象可以使用 `frozen=True`：

```python
@dataclass(frozen=True)
class Point:
    x: float
    y: float
```

`frozen=True` 阻止常规的属性赋值和删除，并不会递归冻结属性内部的列表、字典等可变对象。

初始化后校验使用 `__post_init__`：

```python
@dataclass
class OrderLine:
    quantity: int

    def __post_init__(self) -> None:
        if self.quantity <= 0:
            raise ValueError("quantity 必须大于 0")
```

## 5. 继承与组合

### 5.1 继承

`raise NotImplementedError` 表示基类没有提供真实实现，子类应重写该方法；如果直接调用基类方法，程序会抛出异常。完整异常机制见 06 章。

```python
class Animal:
    def speak(self) -> str:
        raise NotImplementedError


class Dog(Animal):
    def speak(self) -> str:
        return "汪"
```

继承表达“子类是一种父类”。继承层次越深，理解和修改越困难。

### 5.2 组合

组合表达“一个对象使用另一个对象”：

```python
class FileStorage:
    def save(self, text: str) -> None:
        print(f"保存：{text}")


class ReportService:
    def __init__(self, storage: FileStorage) -> None:
        self.storage = storage

    def create(self, text: str) -> None:
        self.storage.save(text)
```

业务代码通常优先组合，因为依赖关系更直接，也更容易替换和测试。

## 6. 属性与特殊方法

`@property` 可以在保持属性访问形式的同时执行计算或校验：

```python
class Rectangle:
    def __init__(self, width: float, height: float) -> None:
        self.width = width
        self.height = height

    @property
    def area(self) -> float:
        return self.width * self.height


rectangle = Rectangle(10, 5)
assert rectangle.area == 50  # 按属性读取，不写 rectangle.area()
```

常见特殊方法：

* `__repr__`：面向开发者的对象表示。
* `__str__`：面向用户的文本表示。
* `__len__`：支持 `len(obj)`。
* `__enter__`、`__exit__`：支持 `with`。

不要为了显得“面向对象”而实现大量特殊方法，只实现真实调用方需要的行为。

## 7. 何时不应该创建类

如果逻辑没有需要长期保持的状态，一个普通函数通常更清楚：

```python
def normalize_phone(value: str) -> str:
    return value.replace(" ", "").replace("-", "")
```

以下情况常常不需要类：

* 只有一个静态方法。
* 只调用一次、没有状态的“Manager”“Helper”“Util”。
* 为一个实现创建接口、工厂和注册器，但没有第二种实现。
* 只是把函数换成方法，没有形成明确对象边界。

## 8. 读 AI 代码时重点检查

* 属性是实例独有还是意外变成类共享状态？
* 方法修改了哪些 `self` 属性？调用顺序是否有隐含要求？
* `dataclass` 中的列表或字典是否使用了安全的默认工厂？
* 子类是否真正满足父类约定？
* 是否可以用组合代替深继承？
* 新类是否只有一个调用方、一个方法且没有状态？

`dataclass` 的可变默认值应使用 `default_factory`：

```python
from dataclasses import dataclass, field


@dataclass
class Playlist:
    songs: list[str] = field(default_factory=list)


first = Playlist()
second = Playlist()
first.songs.append("song.mp3")
assert second.songs == []
```

## 9. 自测

### 题目 1：类与实例

把 `User` 看作蓝图，把 `User("Alice")` 看作具体数据对象。请区分类与实例，并说明初始化方法负责建立什么状态。

<details>
<summary>点击查看答案</summary>

类描述一类对象的数据和行为，实例是具体对象。`__init__` 初始化新实例状态；它不是普通的“返回用户”函数，通常返回 `None`。

</details>

### 题目 2：self

把 `counter.increment()` 展开成类方法调用的等价形式，说明实例是如何成为第一个参数的。

<details>
<summary>点击查看答案</summary>

通过实例调用方法时，Python 自动把该实例作为第一个参数传入，效果类似 `Counter.increment(counter)`。

</details>

### 题目 3：实例属性与类属性

创建两个购物车并只向第一个追加商品。根据属性定义位置，判断第二个购物车会不会也看到该商品，并解释原因。

```python
class Cart:
    items = []
```

<details>
<summary>点击查看答案</summary>

`items` 是所有实例共享的类属性，一个购物车追加商品会影响其他购物车。应在 `__init__` 中写 `self.items = []`。

</details>

### 题目 4：dataclass 基础

一个坐标对象主要保存字段并需要清晰显示。请判断 `dataclass` 是否合适；若加 `frozen=True`，哪些重新赋值会受限、哪些内部可变值仍需警惕？

<details>
<summary>点击查看答案</summary>

主要保存结构化数据、需要自动生成初始化和表示方法时适合。`frozen=True` 表示实例初始化后不允许常规的属性重新赋值，但不会冻结其中的可变对象；设计不可变值对象时也要检查字段类型。

</details>

### 题目 5：dataclass 可变默认值

创建两个 `UnsafePlaylist` 和两个 `Playlist`，只向第一份实例追加歌曲。请分别判断第二份是否变化，并从类属性与工厂函数解释差异。

```python
from dataclasses import dataclass, field


@dataclass
class UnsafePlaylist:
    songs = []


@dataclass
class Playlist:
    songs: list[str] = field(default_factory=list)
```

<details>
<summary>点击查看答案</summary>

`UnsafePlaylist.songs` 没有类型标注，不是 dataclass 字段，而是实例共享的普通类属性；`default_factory=list` 在每次创建 `Playlist` 时调用 `list()`，因此每个实例都有独立列表。

</details>

### 题目 6：继承与组合

报表服务需要借助文件存储完成保存。请用“是一种”与“使用一个”检验继承和组合，选择耦合更准确的关系。

<details>
<summary>点击查看答案</summary>

适合组合，因为 ReportService 不是一种 FileStorage，只是使用它。组合让依赖直接，也更容易替换为测试存储。

</details>

### 题目 7：property 与特殊方法

面积每次都能由宽高算出。请判断把它暴露为只读属性是否自然，并审查是否有必要顺手实现未被调用的特殊方法。

<details>
<summary>点击查看答案</summary>

面积由宽高计算，属性访问形式自然且无需保存重复状态。不应为了完整性实现无调用方需要的特殊方法，只实现真实行为。

</details>

### 题目 8：是否需要类

两种实现接受同样输入并产生同样输出。请找出类版本实际保存的实例状态；若没有，判断额外实例化是否带来价值。

```python
class PhoneNormalizer:
    def normalize(self, value: str) -> str:
        return value.replace(" ", "").replace("-", "")


def normalize_phone(value: str) -> str:
    return value.replace(" ", "").replace("-", "")
```

<details>
<summary>点击查看答案</summary>

创建 `PhoneNormalizer()` 实例后调用方法与直接调用函数可以得到相同结果，但需求没有要长期保存的实例状态，普通函数直接表达输入和输出；类只增加命名层级和样板代码。

</details>

### 题目 9：审查对象状态

对象只有严格按 `load → validate → save` 顺序调用才有效。请识别这种时间顺序依赖，并提出评审时必须验证的误用路径。

<details>
<summary>点击查看答案</summary>

这种隐式调用顺序容易误用。检查能否在构造或单个高层方法中建立有效状态，或让每一步返回明确新对象；至少要有状态校验和覆盖错误顺序的测试。

</details>

### 题目 10：NotImplementedError

分别调用基类和具体子类的 `export()`。请说明两条执行路径在哪里分开，以及哪一次返回内容、哪一次抛出异常。

```python
class Exporter:
    def export(self) -> str:
        raise NotImplementedError


class CsvExporter(Exporter):
    def export(self) -> str:
        return "CSV 内容"
```

<details>
<summary>点击查看答案</summary>

`Exporter().export()` 会抛出 `NotImplementedError`；`CsvExporter` 重写了该方法，因此 `CsvExporter().export()` 返回 `"CSV 内容"`。这表达“具体导出器必须提供导出行为”。

</details>
