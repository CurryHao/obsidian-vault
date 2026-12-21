---
tags: [pytest, 测试框架, unittest, 迁移]
category: 02-Backend/Python/Pytest
created: 2026-07-29
updated: 2026-11-03
status: 🟡 学习中
source: Pytest入门、框架对比与迁移.md
---
# Pytest入门、框架对比与迁移

## 📌 一句话总结
> `pytest` 以“约定优于配置”的自动发现和“Pythonic”的原生写法，取代了 `unittest` 的样板代码与隐式继承；对旧项目而言，兼容只是过渡手段，分阶段迁移才是最终目标。

## 🧭 内容导航
- [一、设计哲学：约定优于配置](#一设计哲学约定优于配置)
- [二、Pythonic 测试风格](#二pythonic-测试风格)
- [三、测试框架谱系对比](#三测试框架谱系对比)
- [四、unittest 兼容机制与局限](#四unittest-兼容机制与局限)
- [五、四步渐进式迁移策略](#五四步渐进式迁移策略)
- [六、迁移路线图与检查清单](#六迁移路线图与检查清单)
- [⚠️ 易错点与限制](#️-易错点与限制)
- [✅ 最佳实践](#-最佳实践)
- [🔗 关联笔记](#-关联笔记)

## 一、设计哲学：约定优于配置

如果说 `unittest` 是“Java 式”的严谨契约，那么 `pytest` 就是“Python 式”的灵动协议。可以从两个维度拆解：**框架如何发现你（约定）**，以及**你如何书写代码（风格）**。

在 `unittest` 或 `nose` 时代，常常需要手动创建 `TestSuite` 或配置加载路径。而 `pytest` 通过**文件系统扫描**和**命名模式匹配**，将配置量降到了极致。

| 约定项 | 具体规则 | 背后的好处 |
| :--- | :--- | :--- |
| **文件命名** | 测试文件必须以 `test_` 开头，或 `_test.py` 结尾 | 无需在配置文件中声明测试文件列表 |
| **测试函数/方法** | 函数以 `test_` 开头；类以 `Test` 开头（且**无** `__init__` 方法） | 自动收集，无需继承任何基类 |
| **测试目录** | 通常将测试代码放在项目根目录的 `tests/` 文件夹下 | 与业务代码 `src/` 或项目根目录物理隔离 |
| **共享固件** | 将跨文件的 `Fixture` 放在 **`conftest.py`** 中 | `pytest` 会自动发现该文件，无需显式 import |
| **插件加载** | 安装的第三方插件（如 `pytest-xdist`）默认生效 | 即插即用，无需在代码中手动注册 |

**核心逻辑**：你只需要**遵守命名规范**，`pytest` 就能自动构建出完整的测试依赖图（DAG），而无需你编写繁琐的“胶水代码”将测试组装起来。

## 二、Pythonic 测试风格

“Pythonic”在测试语境下，强调**可读性**、**显式优于隐式**和**减少样板代码（Boilerplate）**。最直观的感受是：写测试就像写普通的业务脚本，而不是套用设计模式。

### 1. 原生 assert 与智能重写（AST 改写）

这是 `pytest` 最革命性的设计。你不再需要记忆 `assertEqual`、`assertTrue`、`assertIn` 这些 API。

- **unittest 写法**：`self.assertIn(response.status, [200, 304])`
- **pytest 写法**：`assert response.status in (200, 304)`

更惊艳的是，当断言失败时，`pytest` 会利用 **AST（抽象语法树）重写**，将复杂的表达式拆解并展示中间变量值：

```python
def test_complex_data():
    result = {"name": "Alice", "age": 30}
    # 当失败时，pytest 会精准告诉你 result['age'] 实际是 30，而不是 25
    assert result["age"] == 25
```
*输出会显示：`E   assert 30 == 25`，一眼就知道是年龄不对，而不是收到模糊的 `AssertionError`。*

### 2. 扁平优于嵌套（函数优于类）

在 `unittest` 中，为了分组必须创建类。但在 `pytest` 中，**普通函数**是一等公民。

```python
# ✅ Pythonic 风格：扁平、直接、易读
def test_user_login():
    assert login("admin", "123") is True

def test_user_logout():
    assert logout("admin") is True
```
除非是为了逻辑分组或共享类级别的状态，否则 `pytest` 不强制使用类。这减少了 `self` 和 `super()` 的传递，让测试更干净。

### 3. 显式依赖注入（Fixture 作为函数参数）

这是“Pythonic”中最精髓的一点——**不通过继承获取能力，而是通过参数声明获取能力**。

在 `unittest` 中，你通过 `self.client`、`self.db` 来获取资源（隐式状态）。
在 `pytest` 中，你直接在函数签名中声明你需要什么：

```python
# conftest.py 中定义好的固件
@pytest.fixture
def database_connection():
    return create_db_conn()

# 测试函数明确声明依赖，不依赖父类
def test_insert_record(database_connection):
    #                 ↑ 依赖注入，显式且一目了然
    assert database_connection.insert({"id": 1}) == True
```
这种风格让测试的**输入输出**极度透明：`test_insert_record` 依赖于 `database_connection`，看一眼参数就知道前置条件。

### 4. 实战对比：相同的测试，不同的气质

假设我们要测试一个除法函数 `divide(a, b)`。

**unittest 风格（配置优先，隐式继承）**

```python
import unittest

class TestMath(unittest.TestCase):  # 必须继承
    def test_divide(self):
        self.assertEqual(divide(10, 2), 5)  # 必须查API
    def test_divide_by_zero(self):
        with self.assertRaises(ZeroDivisionError):  # 必须查API
            divide(10, 0)
```

**pytest 风格（约定优先，显式原生）**

```python
import pytest

# 无需继承，无需类
def test_divide():
    assert divide(10, 2) == 5  # 原生Python

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):  # 略微封装，但贴近with语法
        divide(10, 0)
```
`pytest` 的代码量更少，且几乎不需要查阅“断言方法表”，因为你本来就熟悉 Python 的 `assert` 和 `with` 语法。

### 5. 一个易混淆的“非 Pythonic”陷阱

**Q：既然函数这么香，为什么 `pytest` 还保留 `class`？**

**A：** 为了**组织作用域**。

- 如果在模块顶层写多个 `@pytest.fixture`，它们对所有函数可见（全局）。
- 如果在 `TestUserAPI` 类中定义一个 `client` 固件，它只对该类下的方法可见。这是利用**类的命名空间**做逻辑隔离，而不是为了复用继承关系。

**请记住口诀**：

> **用类来分组，而不是用类来继承；用参数来拿数据，而不是用 self 来背数据。**

## 三、测试框架谱系对比

当我们谈论 Python 的测试框架谱系时，`unittest`、`doctest` 和 `nose`（以及它的继任者 `nose2`）代表了从**内置标准工具**到**社区增强**再到**现代范式**的演进过程。

| 特性 | **unittest** | **doctest** | **nose / nose2** |
| :--- | :--- | :--- | :--- |
| **类型** | 内置标准库 | 内置标准库 | 第三方扩展库 |
| **设计风格** | xUnit风格，基于类继承 | 文档驱动，基于交互式示例 | unittest的“增强版” |
| **写法与断言** | 需继承`unittest.TestCase`，使用`self.assertEqual()`等方法 | 在文档字符串中编写`>>>`交互式示例 | 兼容unittest写法，也支持更自由的函数式测试 |
| **主要优势** | 零依赖，稳定可靠，是其他框架的基础 | 测试即文档，确保文档示例始终正确 | 自动发现测试，比unittest更方便 |
| **主要局限** | 样板代码较多，不够灵活 | 不适合复杂测试，会污染文档 | nose已停止维护；nose2相对小众 |
| **当前状态** | **仍在使用**，是Python的基石 | **仍在使用**，作为文档验证的补充 | **逐渐被pytest取代**，成为现代标准 |

### 1. unittest：Python 官方钦定的“标准答案”

`unittest` 是 Python 官方自带的单元测试框架，灵感来源于 Java 的 JUnit。它最大的优点就是**无需安装**，开箱即用，因此成为了许多大型项目和旧有代码库的基石。它的核心是 **xUnit 风格**，要求你通过继承 `unittest.TestCase` 类来创建测试用例。

### 2. doctest：藏在文档里的“活例子”

`doctest` 是另一个内置模块，它的理念很巧妙：**将写在文档字符串（docstring）里的交互式示例直接作为测试用例**。它非常适合用来验证文档中的示例代码是否仍然有效，起到了“**测试即文档，文档即测试**”的作用。但它不适合作为主要的测试框架，因为全面的测试用例会严重拖累文档的可读性。

### 3. nose：让 unittest“更好用”的尝试

`nose` 是一个**第三方扩展库**，旨在让基于 `unittest` 的测试**编写、发现和运行变得更简单**。它最大的贡献是**自动发现测试**，你不再需要手动创建测试套件（TestSuite），`nose` 能自动找到并运行测试。然而，`nose` 项目已经进入维护模式，官方推荐新项目使用其他替代方案。它的继任者 `nose2` 继承了这一理念，但在 `pytest` 的强势崛起下，影响力有限。

### 4. 深入对比：从“写一个测试”看差异

为了更直观地感受差异，用一个简单的加法函数测试来对比这三种框架：

- **unittest**：需要编写一个类，继承 `TestCase`，并使用特定的 `assert` 方法。
- **doctest**：测试代码直接写在函数的文档字符串里，看起来像在 Python 交互式终端里操作。
- **nose**：写法更自由，可以直接写一个以 `test` 开头的普通函数，使用 Python 原生的 `assert` 语句。这也是 `pytest` 所推崇的更简洁的风格。

```python
# ---------- 待测试的函数 ----------
def add(x, y):
    """A simple add function."""
    return x + y

# ========== 1. unittest 风格 ==========
import unittest

class TestAddFunction(unittest.TestCase):
    def test_add_positive(self):
        self.assertEqual(add(2, 3), 5)  # 使用特殊的assert方法

    def test_add_negative(self):
        self.assertEqual(add(-1, -1), -2)

# ========== 2. doctest 风格 ==========
def add(x, y):
    """
    A simple add function.

    >>> add(2, 3)
    5
    >>> add(-1, -1)
    -2
    """
    return x + y

# ========== 3. nose 风格 ==========
# nose 完全兼容上面的 unittest 风格
# 同时也支持更简洁的函数风格
def test_add_positive():
    assert add(2, 3) == 5  # 使用Python原生assert

def test_add_negative():
    assert add(-1, -1) == -2
```

### 5. 如何选择？

- 如果你的项目**极其简单**，或者你**不想引入任何外部依赖**，`unittest` 依然是一个可靠的选择。
- 如果你希望**确保文档中的示例代码永远正确**，那么 `doctest` 是一个极佳的辅助工具。
- 但对于**大多数现代 Python 项目**，社区的主流选择已经转向了 **`pytest`**。`pytest` 不仅兼容 `unittest` 和 `doctest` 的测试用例，还提供了更简洁的语法、强大的固件（Fixture）系统和丰富的插件生态。

## 四、unittest 兼容机制与局限

许多大型代码库都沉淀了海量的 `unittest` 用例，完全重写不现实，但固守旧制又无法享受 `pytest` 的现代生产力。核心观点是：**兼容是过渡手段，迁移是最终目标**。`pytest` 对 `unittest` 的兼容性非常优秀，但**“能跑”不等于“用得好”**。

### 1. 兼容机制：pytest 如何“托管” unittest 用例？

当你执行 `pytest` 时，它内部有一个专门的 **`unittest.TestCase` 执行器（`pytest_unittest` 插件）**。它的处理逻辑是：

- **收集阶段**：正常识别所有继承 `unittest.TestCase` 的类和方法。
- **执行阶段**：`pytest` 并**不重写**这些类内部的 `assert` 语句（退化回原生断言），但会**接管**其生命周期管理。
- **生命周期映射**（关键点）：
  - `setUp()` → 映射为 `pytest` 的 **function** 级别 setup
  - `tearDown()` → 映射为 function 级别 teardown
  - `setUpClass()` → 映射为 **class** 级别 setup
  - `tearDownClass()` → 映射为 class 级别 teardown
  - `setUpModule()` / `tearDownModule()` → 映射为 **module** 级别

这意味着，只要你执行 `pytest`，这些旧用例**完全零修改**就能跑起来，且执行顺序和生命周期得到正确保障。

### 2. 兼容期的致命伤：为什么“能跑”并不够？

在兼容模式下运行，你会损失 `pytest` 最精华的三大优势，这直接导致**迁移的必要性**：

| 丢失的能力 | 具体表现 | 带来的痛苦 |
| :--- | :--- | :--- |
| **断言自省（Introspection）** | 失败时只能看到 `AssertionError`，看不到变量具体值 | 调试大型旧用例时，必须手动加`print`或断点，效率骤降 |
| **Fixture 依赖注入** | 无法在测试方法参数中直接声明 `db_conn` 并使用 | 只能继续写臃肿的 `self.db = get_db()`，无法实现固件复用 |
| **参数化（Parametrize）** | `@pytest.mark.parametrize` **无法直接**作用于 `unittest.TestCase` 的方法上 | 若要测试多组数据，只能写多个方法或用`subTest`，代码冗余 |

> **特别注意**：如果你在 `unittest.TestCase` 内部尝试给方法加 `@pytest.mark.parametrize`，`pytest` 会收集到参数，但执行时会因为 `self` 传递混乱而报错或行为异常。**强烈建议不要在兼容模式下强行混合装饰器。**

### 3. 特殊兼容技巧：让 Fixture 临时注入 unittest 类

如果短期内无法拆掉类结构，但你又想让旧类使用 `pytest` 的强大固件，可以用 `@pytest.mark.usefixtures` 配合 `autouse`，但**不推荐**作为长期方案（因为无法直接传递给方法参数，需通过 `self` 属性访问，侵入性强）。

```python
import pytest

@pytest.fixture(autouse=True)
def inject_global_state(request):
    # 将固件挂载到 unittest.TestCase 实例上
    request.instance.db = create_db()
    yield
    request.instance.db.close()

# 旧类依然能通过 self.db 访问到
class TestOldStyle(unittest.TestCase):
    def test_query(self):
        self.assertIsNotNone(self.db)  # 可运行，但丧失了注入的显式性
```

## 五、四步渐进式迁移策略

不要一次性大面积重构，应采用“**新代码用新风格，旧代码分模块替换**”的绞杀者模式。

### 阶段一：替换运行器（零风险，立即生效）

- **操作**：不再使用 `python -m unittest`，直接改用 `pytest` 运行所有旧用例。
- **目的**：验证兼容性，同时享受 `pytest` 的彩色输出、`-x`（失败即停）和 `--lf`（只跑上次失败）等快捷选项。

```bash
python -m unittest
pytest
pytest -x
pytest --lf
```

### 阶段二：将 setUp/tearDown 拆解为独立 Fixture（核心重构）

这是**工作量最大但收益最高**的步骤。将类中的属性和资源抽取到 `conftest.py` 中。

- **旧代码（unittest）**：

```python
import unittest

class TestUserAPI(unittest.TestCase):
    def setUp(self):
        self.client = APIClient()
        self.user = self.client.create_user("test")
    
    def tearDown(self):
        self.client.delete_user(self.user.id)
    
    def test_update(self):
        self.user.name = "new"
        res = self.client.update(self.user)
        self.assertEqual(res.status, 200)
```

- **新代码（重构为纯函数 + Fixture）**：

```python
import pytest

# 放在 conftest.py 或当前文件中
@pytest.fixture
def api_client():
    client = APIClient()
    yield client  # 替代 tearDown，资源清理放在 yield 之后
    # 如果无需整体清理，可忽略

@pytest.fixture
def test_user(api_client):
    user = api_client.create_user("test")
    yield user
    api_client.delete_user(user.id)  # 自动清理

# 测试函数极简且干净
def test_update(api_client, test_user):  # 依赖注入
    test_user.name = "new"
    res = api_client.update(test_user)
    assert res.status == 200  # 享受原生断言与自省！
```

### 阶段三：拆解 setUpClass 为 Session/Module 级 Fixture

对于耗时的类级初始化（如数据库连接池），映射为作用域更大的固件：

```python
@pytest.fixture(scope="module")
def db_engine():
    engine = create_engine("sqlite:///:memory:")
    engine.init_tables()
    yield engine
    engine.drop_tables()
```

### 阶段四：拥抱参数化，废弃 subTest

- **旧写法**：`for data in test_cases: with self.subTest(data): ...`
- **新写法**：`@pytest.mark.parametrize("input,expected", [...])`

此时测试报告会为**每一组数据**生成独立的 `PASSED/FAILED` 条目，定位问题精准百倍。

```python
@pytest.mark.parametrize("input,expected", [...])
def test_something(input, expected):
    ...
```

## 六、迁移路线图与检查清单

### 1. 迁移路线图决策矩阵

| 项目规模 | 推荐策略 | 预期耗时 |
| :--- | :--- | :--- |
| **小型项目（< 50 个用例）** | 一次性全量迁移，直接重写为纯函数 | 1天 |
| **中型项目（50 - 500 个用例）** | 新需求用新风格，修改到的旧文件顺带重构（**童子军军规**） | 迭代2-3周 |
| **大型遗留系统（> 500 个用例）** | 仅在 `conftest.py` 抽离全局固件，**保持旧类不变**，仅享受 `pytest` 运行器的便利；待模块重构时再彻底改造 | 长期演进 |

### 2. 最后一张迁移清单（Cheatsheet）

- [ ] 将运行命令从 `unittest` 改为 `pytest`，检查通过率是否一致。
- [ ] 找一个简单的 `setUp` 方法，尝试将其替换为一个 `yield` 固件，并修改对应的测试函数（去掉类）。
- [ ] 确认 `pytest.ini` 中配置了 `testpaths = tests`，并遵守命名规范。
- [ ] 删除旧代码中的 `import unittest` 和 `(unittest.TestCase)`，使代码净重下降。
- [ ] 运行 `pytest --assert=plain` 对比一下重写前后的错误信息差异，亲自体验“自省”的爽感。

```ini
[pytest]
testpaths = tests
```

## ⚠️ 易错点与限制

- **`unittest.TestCase` 内不要混用 `@pytest.mark.parametrize`**：`pytest` 能收集到参数，但执行时会因 `self` 传递混乱而报错或行为异常；兼容模式下不要强行混合装饰器。
- **兼容模式会丢失断言自省**：`pytest` 不重写 `unittest.TestCase` 内部的 `assert`，失败时只有 `AssertionError`，看不到变量具体值。
- **兼容模式无法使用 Fixture 参数注入**：旧类只能通过 `self` 持有资源，无法在方法参数中声明 `db_conn`。
- **`autouse` + `request.instance` 只是临时方案**：虽能把固件挂到 `unittest.TestCase` 实例上，但侵入性强、丧失注入显式性，不推荐长期使用。
- **`@pytest.mark.usefixtures` 不能把固件值直接传给方法参数**：仍需通过 `self` 属性访问。
- **`nose` 已停止维护**，`nose2` 相对小众；新项目不应再选型 `nose` 系。
- **`doctest` 不适合复杂测试**：全面的测试用例会严重拖累文档可读性，只适合作为文档验证的补充。
- **`unittest` 样板代码较多、不够灵活**，但零依赖、稳定可靠，仍是旧项目和极简项目的可靠选择。
- **`pytest` 的类收集限制**：测试类以 `Test` 开头，且**不能有 `__init__` 方法**。
- **测试文件命名不符合约定就不会被收集**：必须以 `test_` 开头或 `_test.py` 结尾。
- **“能跑”不等于“用得好”**：只替换运行器只能获得运行层面的便利，无法获得断言自省、Fixture、参数化等核心收益。

## ✅ 最佳实践

- **遵守命名约定**：测试文件 `test_*.py` / `*_test.py`，测试函数 `test_*`，测试类 `Test*` 且无 `__init__`；用约定换取自动发现，减少配置。
- **测试目录物理隔离**：测试代码放在项目根目录的 `tests/` 下，与 `src/` 或业务代码分离。
- **共享固件放 `conftest.py`**：`pytest` 自动发现，无需显式 import。
- **优先写普通函数**：除非需要逻辑分组或共享类级状态，否则不建测试类。
- **用类只做作用域分组**：用类命名空间隔离固件，而不是用继承复用能力。
- **用参数声明依赖**：通过 Fixture 函数参数实现显式依赖注入，不用 `self` 背数据。
- **用 `yield` 固件做清理**：`yield` 前是 setup，`yield` 后是 teardown，替代 `setUp` / `tearDown`。
- **按生命周期选择作用域**：函数级对应 `setUp` / `tearDown`，类级对应 `setUpClass` / `tearDownClass`，模块级对应 `setUpModule` / `tearDownModule`；耗时初始化可用 `scope="module"` 等更大作用域。
- **参数化替代 `subTest`**：让每组数据生成独立的 `PASSED/FAILED` 条目，定位更精准。
- **渐进式迁移**：先换运行器验证兼容性，再拆 `setUp` / `tearDown`，再处理 `setUpClass`，最后拥抱参数化。
- **中型项目遵循童子军军规**：新需求用新风格，改到的旧文件顺带重构。
- **大型遗留系统先求稳**：仅在 `conftest.py` 抽离全局固件，保持旧类不变，待模块重构时彻底改造。
- **配置 `testpaths`**：在 `pytest.ini` 中设置 `testpaths = tests`。
- **用 `pytest --assert=plain` 做对比**：亲自体验重写前后错误信息的差异。
- **迁移完成后再删依赖**：确认通过率一致后，再删除 `import unittest` 和 `(unittest.TestCase)`。

## 🔗 关联笔记
- [[_MOC-pytest]]
- [[自动发现、命令行与执行顺序]]
- [[Fixture依赖、作用域与内置Fixture]]
- [[conftest、插件机制与Hook开发]]
