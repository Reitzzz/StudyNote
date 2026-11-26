# 文件、路径与 JSON

## 目录

- [1. 使用 pathlib 表示路径](#1-使用-pathlib-表示路径)
- [2. 文本文件读写](#2-文本文件读写)
- [3. JSON](#3-json)
- [4. 安全写入](#4-安全写入)
- [5. 路径边界与用户输入](#5-路径边界与用户输入)
- [6. 读 AI 代码时重点检查](#6-读-ai-代码时重点检查)
- [7. 自测](#7-自测)

---

## 1. 使用 pathlib 表示路径

`pathlib.Path` 是现代 Python 处理路径的首选方式：

```python
from pathlib import Path

base_dir = Path(__file__).resolve().parent
config_path = base_dir / "data" / "config.json"
```

常用属性和方法：

```python
path = Path("data/config.json")

print(path.name)       # config.json
print(path.stem)       # config
print(path.suffix)     # .json
print(path.parent)     # data
print(path.exists())
print(path.is_file())
```

当前工作目录和脚本目录不是一回事：

```python
current_working_dir = Path.cwd()
script_dir = Path(__file__).resolve().parent
```

程序从不同目录启动时，依赖 `Path.cwd()` 拼接资源路径容易失效。与程序一起发布的资源通常应基于 `__file__` 或显式配置目录定位。

### 1.1 创建目录

```python
output_dir = Path("output")
output_dir.mkdir(parents=True, exist_ok=True)
```

### 1.2 遍历目录

```python
for path in Path("data").glob("*.json"):
    print(path)
```

递归匹配使用 `rglob()`：

```python
for path in Path("data").rglob("*.json"):
    print(path)
```

## 2. 文本文件读写

### 2.1 简单读取

```python
from pathlib import Path

text = Path("notes.txt").read_text(encoding="utf-8")
```

### 2.2 简单写入

```python
Path("notes.txt").write_text("你好\n", encoding="utf-8")
```

`write_text()` 会覆盖已有文件。追加内容要明确使用追加模式：

`with ... as file` 表示在一个受管理的资源范围内使用文件；离开缩进代码块时文件会自动关闭，即使中间发生异常。上下文管理器会在 08 章详细学习。

```python
with Path("notes.txt").open("a", encoding="utf-8") as file:
    file.write("新的一行\n")
```

### 2.3 二进制文件

图片、音频和压缩包使用字节：

```python
data = Path("image.png").read_bytes()
Path("image-copy.png").write_bytes(data)
```

不要把二进制文件当作 UTF-8 文本读取。

## 3. JSON

JSON 适合保存配置和结构化数据。Python 与 JSON 的常见对应关系：

| Python | JSON |
| --- | --- |
| `dict` | object |
| `list` | array |
| `str` | string |
| `int`、`float` | number |
| `True`、`False` | true、false |
| `None` | null |

### 3.1 字符串转换

```python
import json

data = {"name": "Alice", "enabled": True}
text = json.dumps(data, ensure_ascii=False, indent=2)
restored = json.loads(text)

assert restored == data
```

`ensure_ascii=False` 是让 非 ASCII 字符（如中文）直接显示，`indent=2` 便于人工查看。

### 3.2 文件读写

```python
import json
from pathlib import Path


def load_json(path: Path) -> dict:
    return json.loads(path.read_text(encoding="utf-8"))


def save_json(path: Path, data: dict) -> None:
    text = json.dumps(data, ensure_ascii=False, indent=2)
    path.write_text(text + "\n", encoding="utf-8")
```

JSON 解析成功不代表业务数据有效。仍需检查必填字段、类型和取值范围：

```python
def validate_config(data: dict) -> None:
    timeout = data.get("timeout_seconds")
    if not isinstance(timeout, int) or isinstance(timeout, bool) or timeout <= 0:
        raise ValueError("timeout_seconds 必须是正整数")
```

## 4. 安全写入

直接覆盖重要文件时，如果进程中途退出，可能只留下半个文件。基本的原子写入流程是：

1. 在目标文件同一目录写临时文件。
2. 刷新内容。
3. 使用 `os.replace()` 原子替换目标。

下面代码中的 `temporary_file.flush()` 先把 Python 缓冲区交给操作系统，`os.fsync()` 再要求操作系统把文件内容同步到底层存储，从而缩小崩溃时内容尚未真正写入的窗口。

其余关键调用按顺序理解：`NamedTemporaryFile(..., delete=False)` 创建关闭后仍保留的临时文件；`os.replace()` 用完整临时文件替换目标；若替换前失败，`finally` 中的 `unlink(missing_ok=True)` 清理仍存在的临时文件。

```python
import os
import tempfile
from pathlib import Path


def write_text_atomically(path: Path, text: str) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    temporary_path: Path | None = None

    try:
        with tempfile.NamedTemporaryFile(
            mode="w",
            encoding="utf-8",
            dir=path.parent,
            prefix=f".{path.name}.",
            suffix=".tmp",
            delete=False,
        ) as temporary_file:
            temporary_file.write(text)
            temporary_file.flush()
            os.fsync(temporary_file.fileno())
            temporary_path = Path(temporary_file.name)

        os.replace(temporary_path, path)
        temporary_path = None
    finally:
        if temporary_path is not None:
            temporary_path.unlink(missing_ok=True)
```

重要用户数据还应在覆盖前创建备份，并定期验证备份确实可以恢复。

## 5. 路径边界与用户输入

不能简单地把用户输入直接拼到可信目录：

```python
# 危险：用户可能传入 ../../其他目录/文件
target = base_dir / user_input
```

至少应解析路径并确认它仍位于允许目录：

```python
from pathlib import Path


def safe_child(base_dir: Path, relative_name: str) -> Path:
    base = base_dir.resolve()
    target = (base / relative_name).resolve()

    if not target.is_relative_to(base):
        raise ValueError("目标路径超出允许目录")
    return target
```

删除或递归移动前，应先输出并核对解析后的绝对路径。不要对根目录、用户主目录或未解析环境变量执行递归删除。

## 6. 读 AI 代码时重点检查

* 路径基于工作目录还是脚本目录？换启动方式后是否仍然正确？
* 写文件是追加还是覆盖？覆盖是否符合预期？
* 编码是否明确为 UTF-8？
* JSON 解析后是否校验字段和类型？
* 重要数据是否采用临时文件、原子替换和备份？
* 用户控制的路径是否可能逃出目标目录？
* 删除前是否解析并核对了绝对路径？
* 日志或配置文件中是否包含明文密钥？

最小 JSON 往返检查：

```python
import json

source = {"name": "测试", "items": [1, 2], "enabled": True}
encoded = json.dumps(source, ensure_ascii=False)
decoded = json.loads(encoded)
assert decoded == source
```

## 7. 自测

### 题目 1：脚本目录与工作目录

程序从快捷方式启动，当前目录与脚本目录不一致。请判断两个 `Path` 表达式各指向哪里，并选择随程序发布资源的稳定定位基准。

<details>
<summary>点击查看答案</summary>

前者是启动进程时的当前工作目录，后者是当前脚本所在目录。与程序一起发布的固定资源通常基于脚本目录；用户工作目录则应由配置或明确规则决定。

</details>

### 题目 2：路径组成

把路径 `data/config.json` 拆成文件名、无扩展名主体、扩展名和父目录，分别给出四个结果。

<details>
<summary>点击查看答案</summary>

分别是 `config.json`、`config`、`.json` 和 `data`。

</details>

### 题目 3：创建与遍历目录

假设父目录尚不存在而输出目录可能已存在。请解释两个创建参数怎样共同避免失败，再比较顶层匹配和递归匹配。

```python
output_dir = Path("output/reports")
output_dir.mkdir(parents=True, exist_ok=True)

top_level = list(output_dir.glob("*.json"))
all_levels = list(output_dir.rglob("*.json"))
```

<details>
<summary>点击查看答案</summary>

`parents=True` 允许一并创建缺失父目录，`exist_ok=True` 允许目录已经存在。`glob()` 按当前层模式匹配，`rglob()` 递归匹配子目录。

</details>

### 题目 4：文本写入语义

日志文件需要继续追加，配置文件则允许整体覆盖。请分别选择写入方式，并说明显式 UTF-8 对跨机器读取有什么作用。

<details>
<summary>点击查看答案</summary>

`write_text()` 默认覆盖目标；`"a"` 是追加。明确 UTF-8 可避免系统默认编码差异导致中文乱码或跨机器失败。

</details>

### 题目 5：文本与二进制

备份工具要复制 PNG。请判断把字节先按 UTF-8 解码会有什么风险，并选择正确的读写接口。

<details>
<summary>点击查看答案</summary>

使用 `read_bytes()` 和 `write_bytes()`。图片不是 UTF-8 文本，文本解码会失败或破坏内容。

</details>

### 题目 6：JSON 往返

配置包含中文且要便于人工审阅。请判断两个序列化参数分别改变字符表示还是排版，并说明反序列化使用哪个函数。

```python
text = json.dumps({"name": "测试"}, ensure_ascii=False, indent=2)
```

<details>
<summary>点击查看答案</summary>

`ensure_ascii=False` 让中文直接保留，而不是转成 Unicode 转义；`indent=2` 使用两空格缩进，便于人工查看。读取使用 `json.loads()`，文件仍应按 UTF-8 保存。

</details>

### 题目 7：JSON 业务校验

某 JSON 文本语法完全正确，但 `timeout_seconds` 是布尔值。请解释为什么解析成功仍不能通过业务校验。

<details>
<summary>点击查看答案</summary>

解析只证明 JSON 语法正确，不证明字段存在、类型正确或值在允许范围。还要验证它是正整数，并注意 `bool` 是 `int` 的子类。

</details>

### 题目 8：原子写入

程序写配置时可能突然断电。请按“临时文件写完 → 刷新 → 替换”解释旧文件为何不会轻易变成半截内容，以及临时文件为何应在同一目录。

<details>
<summary>点击查看答案</summary>

同一文件系统内替换才能提供可靠原子语义；先完整写入并刷新临时文件，可避免崩溃后只剩半个目标文件。重要数据还应保留可验证备份。

</details>

### 题目 9：路径逃逸

用户输入 `../secret.txt`。请沿拼接与解析过程说明它如何越过表面上的基目录，并指出最终应验证哪两个绝对路径的关系。

<details>
<summary>点击查看答案</summary>

输入可包含 `..` 或绝对路径。应对基目录和目标调用 `resolve()`，再用 `target.is_relative_to(base)` 验证解析后的目标仍在边界内。

</details>

### 题目 10：审查危险删除

删除函数接收来自外部的目录名。请在真正递归删除前列出路径边界、目标精确性、数据归属和可恢复性四类检查。

<details>
<summary>点击查看答案</summary>

解析并核对绝对路径、验证它严格位于允许根目录下且不是根本身、拒绝空值与宽泛目标、确认数据归属和恢复方式。不得直接相信未校验的用户输入或环境变量。

</details>
