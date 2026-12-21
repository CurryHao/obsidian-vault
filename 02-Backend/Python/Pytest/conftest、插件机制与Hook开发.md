---
tags: [pytest, conftest, 插件, hook, 扩展]
category: 02-Backend/Python/Pytest
created: 2026-07-29
updated: 2026-11-03
status: 🟡 学习中
source: conftest、插件机制与Hook开发.md
---
# conftest、插件机制与Hook开发

## 📌 一句话总结
> `conftest.py` 是**本地插件（Local Plugin）**，靠**目录树**实现“向上可见、向下隔离”，靠**同名覆盖**与**scope**实现定义级/状态级隔离；外部插件靠 `pytest11` 入口点“装完即用”；而 Hook 函数是贯穿收集、执行、报告全链路的“经脉”，让你从测试收集到结果报告全链路定制。

## 🧭 内容导航
- [一、conftest.py 共享机制与作用域隔离](#一conftestpy-共享机制与作用域隔离)
- [二、插件发现、安装与管理](#二插件发现安装与管理)
- [三、Hook 函数类型与自定义插件开发](#三hook-函数类型与自定义插件开发)
- [⚠️ 易错点与限制](#️-易错点与限制)
- [✅ 最佳实践](#-最佳实践)
- [🔗 关联笔记](#-关联笔记)

## 一、conftest.py 共享机制与作用域隔离

`conftest.py` 的本质是一个**本地插件（Local Plugin）**。它的共享机制基于**目录树（Directory Tree）**，而隔离机制则依赖**作用域（Scope）叠加**和**名称覆盖（Override）**。可以从“可见性”与“生命周期”两个维度理清。

### 1. 共享机制：基于目录血缘的“可见性”规则

`pytest` 遵循 **“向上可见，向下隔离”** 的原则。具体来说：

- **向上继承**：当前目录下的测试文件，**可以自动发现**并注入当前目录及其**所有父级目录**（直到项目根目录）中的 `conftest.py` 定义的固件。
- **向下隔离**：父级 `conftest.py` **无法使用** 子级 `conftest.py` 中定义的固件。

**目录结构实战图解：**
```text
project/
├── conftest.py                # 全局固件（所有测试可见）
├── tests/
│   ├── conftest.py            # 测试根级固件（仅 tests/ 下可见）
│   ├── unit/
│   │   ├── conftest.py        # 单元测试专用固件（仅 unit/ 下可见）
│   │   └── test_math.py      # ✅ 可见：本目录 + tests/ + project/ 的 conftest
│   ├── integration/
│   │   └── test_db.py        # ✅ 可见：tests/ + project/ 的 conftest（不可见 unit/ 内的）
│   └── e2e/
│       └── test_flow.py      # ✅ 可见：tests/ + project/ 的 conftest
```

> **关键结论**：共享范围由 `conftest.py` 所在的**最近公共父目录**决定。越贴近根目录，共享范围越大；越贴近具体测试文件夹，隔离性越强。

### 2. 隔离机制：物理覆盖（Override）与逻辑作用域（Scope）的交织

`conftest.py` 提供了**两种隔离武器**，一种针对“定义”，一种针对“状态”：

#### 隔离武器一：同名覆盖（定义级隔离）

如果子目录中的 `conftest.py` 定义了一个**与父级同名**的固件（Fixture），子目录内的测试会**强制使用子级版本**，父级固件对该子目录“不可见”（被遮蔽）。

```python
# project/conftest.py
@pytest.fixture
def db_url():
    return "postgresql://prod:pass@global-db"   # 全局配置

# project/tests/unit/conftest.py
@pytest.fixture
def db_url():  # 同名！
    return "sqlite:///:memory:"                # 单元测试用轻量级SQLite

# project/tests/unit/test_model.py
def test_model(db_url):  
    # 此处拿到的永远是 "sqlite:///:memory:"，父级被完美隔离
    assert "sqlite" in db_url
```
这是实现**环境隔离（生产配置 vs 测试配置）**的标准手段。

#### 隔离武器二：作用域叠加（状态级隔离）

即使固件定义在顶层的 `conftest.py` 中，作用域（Scope）依然控制着状态的共享边界。

| 父级作用域 | 子级测试行为 | 隔离效果 |
| :--- | :--- | :--- |
| `scope="session"` | 所有子目录中的测试共享同一个对象实例 | **无隔离**（状态完全共享，容易污染） |
| `scope="function"` | 每个测试函数都获得一个新的独立对象 | **完全隔离**（即使定义在全局，也不影响） |

**一句话总结**：`conftest.py` 的位置决定“能否拿到”，`scope` 决定“拿到的对象是新的还是旧的”。若想实现物理隔离，优先用“同名覆盖”；若想实现运行态隔离，优先用 `scope="function"`。

### 3. 极易踩中的 3 个“隐性共享”陷阱

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **修改 session 级固件导致子测试失败** | 根 `conftest.py` 定义 `list` 或 `dict` 返回，子测试A执行 `append`，子测试B读到了脏数据 | 若必须 `session`，返回**不可变类型**（`tuple`）或**深拷贝副本**：`return data.copy()` |
| **`conftest.py` 中的导入 `ModuleNotFoundError`** | 在 `conftest.py` 顶部写 `from src import app`，但 `src` 未安装到虚拟环境 | 在 `conftest.py` 中**延迟导入**（在函数内部 `import`），或确保 `pip install -e .` |
| **子目录 `conftest` 未生效** | 该文件命名为 `conftest.pyc` 或 `conf_test.py`（拼写错误），或不在测试文件执行的起始目录下 | 名称必须**全小写**、**精确**为 `conftest.py`，并确保 `__init__.py` 不是必须的（`conftest` 不依赖包结构） |

### 4. 高级策略：`pytest_plugins` 与插件共享

如果想跨多个根 `conftest.py` 共享一套通用固件（如公司内部测试工具集），可以利用 `pytest_plugins` 变量：

```python
# common_test_lib/conftest_helpers.py （外部文件，非标准 conftest）
# 不能直接放入 conftest.py，但可作为“可导入插件”

# 在项目根目录的 conftest.py 中注册：
pytest_plugins = ["common_test_lib.conftest_helpers"]
```
这个用法适合大型企业级测试基建，但日常项目极少用到，知道即可。

### 5. 决策速查：该把 Fixture 放哪里？

| 判定条件 | 存放位置 | 示例 |
| :--- | :--- | :--- |
| 所有测试都需要（环境变量、全局DB Schema） | **项目根目录** `conftest.py` | `os.environ["TEST_MODE"] = "True"` |
| 某个子模块（如 `unit`）专用，不愿污染其他模块 | 子目录下的 **`unit/conftest.py`** | `@pytest.fixture` 制造本地Mock数据 |
| 仅在单个 `.py` 文件中使用 | 直接写在该**测试文件顶部**，不放入 `conftest` | 特定参数化构造器 |
| 需要覆盖父级配置（如单元测试改用内存DB） | 子目录 `conftest.py` + **同名函数** | 参见上文“隔离武器一” |

### 6. 终极验证命令

当怀疑 `conftest.py` 的隔离逻辑时，执行以下诊断命令：

```bash
# 1. 查看当前目录下所有可用的固件及其来源
pytest --fixtures -v

# 2. 查看特定测试文件会加载哪些 conftest
pytest --trace-config
```

## 二、插件发现、安装与管理

PyTest 的插件生态是其强大生命力的核心。它的插件发现和管理机制设计得非常巧妙，旨在实现“**零配置（Zero-configuration）**”的体验：**你只需要安装它，PyTest 就能自动发现并集成它，无需任何额外的激活步骤**。

### 1. 插件的三种形态

1.  **内置插件 (Builtin Plugins)**：随 PyTest 核心一起发布，提供基础功能，位于 `_pytest` 内部目录。
2.  **外部插件 (External Plugins)**：通过 `pip` 安装的第三方包，是最常见的插件形式。
3.  **`conftest.py` 插件**：项目本地的插件文件，用于共享 Fixture 和钩子函数。

### 2. 插件发现顺序：PyTest 启动时的“加载链”

PyTest 在启动时会按照一个严格的顺序来发现和加载插件。理解这个顺序对于诊断插件加载问题至关重要。

1.  **命令行预处理 (`-p no:name`)**：首先扫描命令行，如果存在 `-p no:插件名` 选项，则会**阻止**该插件加载。这个机制甚至可以对内置插件生效。
2.  **加载所有内置插件**：加载 PyTest 自身需要的所有内置插件。
3.  **加载命令行指定插件 (`-p name`)**：扫描命令行中的 `-p 插件名` 选项，并加载指定的插件。
4.  **通过 `setuptools entry points` 发现外部插件**：**这是大多数第三方插件被发现的途径**。PyTest 会扫描所有已安装包中注册的 `pytest11` 入口点。
5.  **加载环境变量 `PYTEST_PLUGINS` 指定的插件**。
6.  **加载 `conftest.py` 文件**：根据命令行参数推断测试路径，并从根目录开始逐级加载 `conftest.py` 文件。
7.  **处理 `pytest_plugins` 变量**：在加载 `conftest.py` 文件后，如果其中定义了 `pytest_plugins` 变量，则会递归加载其中指定的所有插件。

### 3. 插件的安装、使用与管理

#### (1) 安装与卸载

安装和卸载第三方 PyTest 插件与安装普通 Python 包无异，通过 `pip` 命令即可完成。

*   **安装**：`pip install pytest-插件名`
*   **卸载**：`pip uninstall pytest-插件名`

#### (2) 无需激活，自动生效

一旦通过 `pip` 成功安装，PyTest 在下次启动时就会通过上述的 **`setuptools entry points`** 机制自动发现并加载它。

#### (3) 在测试模块中要求（Require）插件

可以在测试模块或 `conftest.py` 文件中通过 `pytest_plugins` 变量来“要求”加载特定的插件。

```python
# 在测试文件或 conftest.py 中
pytest_plugins = ("myapp.testsupport.myplugin",)
```
当这个模块被加载时，`pytest_plugins` 中指定的插件也会被加载。

> **注意**：
> *   在**非根目录**的 `conftest.py` 中使用 `pytest_plugins` 变量已被标记为**废弃（deprecated）**。
> *   `pytest_plugins` 是一个**保留名称**，不应将其用作自定义插件模块的名字。

### 4. 如何发现和评估插件？

PyTest 生态拥有数量庞大的插件，以下是发现和评估它们的途径：

*   **官方插件列表**：PyTest 官网维护了一个**自动更新的插件列表**。它包含了所有在 PyPI 上名称以 `pytest-` 或 `pytest_` 开头的项目。**截至2026年7月，该列表收录了超过 1700 个插件**。
*   **PyPI 搜索**：也可以直接在 [PyPI](https://pypi.org) 上通过 `pytest-` 关键词进行搜索。
*   **社区推荐**：留意 PyTest 官方文档、博客文章或社区中提到的流行插件。
*   **质量评估**：官方插件列表声明其**并非经过严格审查的精选集合**。在将任何插件集成到项目前，**务必自行评估其质量**，例如检查其维护状态、测试覆盖率、文档完整性和社区活跃度。

### 5. 如何查看当前激活了哪些插件？

可以使用以下命令查看当前 PyTest 环境中已加载和激活的插件列表：

```bash
pytest --trace-config
```
这个命令会输出详细的配置信息，其中就包括所有已加载的插件列表。

## 三、Hook 函数类型与自定义插件开发

如果说 Fixture 和标记是 PyTest 的“招式”，那么 Hook 函数就是它的“经脉”。通过 Hook，可以拦截 PyTest 的执行生命周期，实现从**测试收集**到**结果报告**的全链路定制。下面按 **Hook 类型（生命周期分层）**、**本地插件（conftest.py） vs 安装包插件**、**实战开发一个插件**以及**调试技巧**四个维度展开。

### 1. Hook 函数的类型（生命周期分层）

PyTest 定义了**数百个** Hook 函数，按执行阶段可以分为六大类。理解它们出现的顺序，是开发插件的核心基础。

| 阶段 | 核心Hook | 触发时机 | 典型用途 |
| :--- | :--- | :--- | :--- |
| **启动初始化** | `pytest_addoption`<br>`pytest_configure` | PyTest启动时，收集测试之前 | 添加自定义命令行参数、注册标记、修改配置 |
| **测试收集** | `pytest_collect_file`<br>`pytest_generate_tests`<br>`pytest_collection_modifyitems` | 扫描测试文件和函数时 | 动态生成参数、修改测试顺序、添加/删除测试用例 |
| **测试运行（Setup）** | `pytest_runtest_setup` | 每个测试执行**前** | 根据标记动态跳过测试、注入环境变量 |
| **测试运行（Call）** | `pytest_runtest_call` | 执行测试函数本体时 | 拦截测试执行，添加超时或重试逻辑 |
| **测试运行（Teardown）** | `pytest_runtest_teardown` | 每个测试执行**后**（无论成败） | 清理资源、统计失败信息 |
| **结果报告** | `pytest_runtest_makereport`<br>`pytest_terminal_summary` | 测试执行完毕后，生成报告时 | 自定义输出格式、发送通知、生成HTML报告 |

### 2. 开发模式：本地插件（conftest.py）vs 安装包插件

入门阶段，**99%的自定义需求**只需在项目根目录的 `conftest.py` 中实现 Hook 即可（本地插件），无需打包。

| 维度 | **本地插件（conftest.py）** | **安装包插件（可复用）** |
| :--- | :--- | :--- |
| **存放位置** | 项目根目录或测试子目录下 | 独立的Python包，通过`pip`安装 |
| **加载方式** | PyTest自动发现（根据目录层级） | 通过`setuptools`的`pytest11`入口点注册 |
| **适用场景** | 项目特定的定制（如业务标记校验） | 跨项目通用（如公司内部测试基建） |
| **开发复杂度** | 低（即写即用） | 中（需配置`pyproject.toml`和打包） |

**入门建议**：先在 `conftest.py` 中开发，验证逻辑正确后，再考虑打包为通用插件。

### 3. 实战入门：开发一个“标记校验”插件

**需求**：强制要求所有 `integration` 标记的测试必须同时带上 `slow` 或 `smoke` 标记，否则在收集阶段直接报错阻止执行。

#### 步骤一：在 `conftest.py` 中实现 `pytest_collection_modifyitems`

```python
# conftest.py
import pytest

def pytest_collection_modifyitems(config, items):
    """
    在测试收集完成后、执行前调用。
    遍历所有收集到的测试项，检查标记规则。
    """
    for item in items:
        # 1. 检查测试是否带有 'integration' 标记
        if item.get_closest_marker("integration"):
            # 2. 检查是否同时携带了 'slow' 或 'smoke'
            has_slow = item.get_closest_marker("slow") is not None
            has_smoke = item.get_closest_marker("smoke") is not None
            
            if not (has_slow or has_smoke):
                # 3. 如果不符合规则，构造错误信息并抛出
                error_msg = (
                    f"测试 '{item.name}' 标记了 'integration'，"
                    f"但未同时标记 'slow' 或 'smoke'。"
                    f"位置: {item.fspath}:{item. lineno if hasattr(item, 'lineno') else '?'}"
                )
                # 在收集阶段失败，PyTest将不会执行任何测试
                raise pytest.CollectError(error_msg)
```

**效果**：若有人写了 `@pytest.mark.integration` 但忘了加 `slow`/`smoke`，执行 `pytest` 会立即报错并停止，而非等到测试失败时才发现。

### 4. 进阶实战：添加自定义命令行参数（`pytest_addoption`）

通过自定义命令行参数，可以让插件的执行行为受外部控制。

**需求**：新增一个 `--demo-mode` 参数，当开启时，跳过所有 `slow` 标记的测试。

```python
# conftest.py
import pytest

def pytest_addoption(parser):
    # 添加自定义命令行选项
    parser.addoption(
        "--demo-mode", 
        action="store_true", 
        default=False, 
        help="快速演示模式：跳过所有 slow 标记的测试"
    )

def pytest_collection_modifyitems(config, items):
    # 获取命令行参数值
    if config.getoption("--demo-mode"):
        skip_slow = pytest.mark.skip(reason="演示模式下跳过慢速测试")
        for item in items:
            if item.get_closest_marker("slow"):
                item.add_marker(skip_slow)
```

**用法**：`pytest --demo-mode tests/`，所有 `slow` 测试被自动标记为跳过。

### 5. 第三个实战：自定义测试报告摘要（`pytest_terminal_summary`）

**需求**：在测试结束后，额外输出一句“测试完成！总耗时 X 秒”。

```python
# conftest.py
import time

def pytest_terminal_summary(terminalreporter, exitstatus, config):
    # terminalreporter 可以控制终端输出
    total_seconds = time.time() - terminalreporter._sessionstarttime
    terminalreporter.write_sep("=", f"🏁 测试完成！总耗时 {total_seconds:.2f} 秒", yellow=True)
```

### 6. 如何打包为可安装的插件（进阶参考）

当 Hook 逻辑需要跨项目复用时，可打包为外部插件：

1.  **目录结构**：

```text
    pytest_myplugin/
    ├── src/
    │   └── pytest_myplugin.py      # 包含Hook实现
    ├── pyproject.toml
    └── README.md
```

2.  **`pyproject.toml` 中注册入口点**：

```toml
[project.entry-points.pytest11]
myplugin = "pytest_myplugin"  # 命名空间，PyTest会通过它加载
```

3.  **用户安装**：`pip install -e .` 即可生效。

### 7. 极易踩中的 3 个开发陷阱

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **Hook 函数签名错误（`TypeError`）** | PyTest调用时传入的参数数量或名称与Hook定义不匹配。例如 `pytest_collection_modifyitems(config, items)` 少写了 `config`。 | 查阅官方文档，**严格复制**签名。可以使用 `*args, **kwargs` 作为通配，但不推荐（会失去自省）。 |
| **在 `conftest.py` 中使用 `pytest_plugins` 变量报错** | 在非根目录的 `conftest.py` 中使用 `pytest_plugins` 已被废弃。 | 若需加载其他插件模块，请在**根目录的 `conftest.py`** 中定义该变量，或直接在测试文件中 `import`。 |
| **Hook 中修改 `items` 列表导致收集计数错乱** | 直接 `items.append` 或 `items.pop` 未正确处理迭代器。 | 若需删除，**反向迭代**或使用 `items[:] = new_list` 整体替换；若需添加，确保新项具有正确的父节点信息（较复杂，不建议入门阶段做）。 |

### 8. 诊断技巧：查看哪些 Hook 被触发了

```bash
# 开启调试模式，打印详细的Hook执行日志
pytest --trace-config

# 查看当前环境中所有可用的Hook函数（包括插件的）
pytest --help | grep "pytest_"
```

### 9. 核心 Hook 速查表（入门必备）

| Hook | 最常用参数 | 核心用途 |
| :--- | :--- | :--- |
| `pytest_addoption` | `parser` | 添加自定义命令行参数 |
| `pytest_configure` | `config` | 注册自定义标记、添加动态配置 |
| `pytest_collection_modifyitems` | `config, items` | **最常用**：修改/过滤/排序测试用例 |
| `pytest_runtest_setup` | `item` | 测试执行前的准备工作，可调用 `pytest.skip()` |
| `pytest_runtest_makereport` | `item, call` | 获取测试执行结果（Pass/Fail/Skip），用于自定义报告 |
| `pytest_terminal_summary` | `terminalreporter` | 在终端输出额外信息（统计、通知） |

## ⚠️ 易错点与限制

### conftest 共享与隔离

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **修改 session 级固件导致子测试失败** | 根 `conftest.py` 定义 `list` 或 `dict` 返回，子测试A执行 `append`，子测试B读到了脏数据 | 若必须 `session`，返回**不可变类型**（`tuple`）或**深拷贝副本**：`return data.copy()` |
| **`conftest.py` 中的导入 `ModuleNotFoundError`** | 在 `conftest.py` 顶部写 `from src import app`，但 `src` 未安装到虚拟环境 | 在 `conftest.py` 中**延迟导入**（在函数内部 `import`），或确保 `pip install -e .` |
| **子目录 `conftest` 未生效** | 该文件命名为 `conftest.pyc` 或 `conf_test.py`（拼写错误），或不在测试文件执行的起始目录下 | 名称必须**全小写**、**精确**为 `conftest.py`，并确保 `__init__.py` 不是必须的（`conftest` 不依赖包结构） |
| **父级 `conftest.py` 想用子级固件** | 可见性规则是“向上可见，向下隔离” | 把固件上移到两者最近公共父目录，或在该子目录内自行定义 |
| **`session` 作用域误以为有隔离** | `conftest.py` 的位置只决定“能否拿到”，状态共享边界由 `scope` 决定；`session` 下所有子目录共享同一实例 | 需要运行态隔离时用 `scope="function"` |

### 插件加载与管理

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **插件装了但没生效** | 未通过 `pytest11` 入口点注册（手写脚本直接丢进项目目录），或加载被 `-p no:name` 阻止 | 确认包已在 `pyproject.toml` 注册 `[project.entry-points.pytest11]`，或显式 `-p 插件名`；用 `pytest --trace-config` 核对 |
| **非根目录 `conftest.py` 使用 `pytest_plugins` 报错** | 该用法已被标记为**废弃（deprecated）** | 在**根目录的 `conftest.py`** 中定义该变量，或直接在测试文件中 `import` |
| **自定义插件模块命名冲突** | `pytest_plugins` 是**保留名称** | 不要将 `pytest_plugins` 用作自定义插件模块的名字 |
| **误把官方插件列表当“精选”** | 官方列表声明其**并非经过严格审查的精选集合** | 集成前自行评估维护状态、测试覆盖率、文档完整性和社区活跃度 |

### Hook 开发

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **Hook 函数签名错误（`TypeError`）** | PyTest调用时传入的参数数量或名称与Hook定义不匹配。例如 `pytest_collection_modifyitems(config, items)` 少写了 `config`。 | 查阅官方文档，**严格复制**签名。可以使用 `*args, **kwargs` 作为通配，但不推荐（会失去自省）。 |
| **Hook 中修改 `items` 列表导致收集计数错乱** | 直接 `items.append` 或 `items.pop` 未正确处理迭代器。 | 若需删除，**反向迭代**或使用 `items[:] = new_list` 整体替换；若需添加，确保新项具有正确的父节点信息（较复杂，不建议入门阶段做）。 |
| **`pytest_collection_modifyitems` 中直接抛普通异常** | 收集阶段需要抛出收集类错误才能“阻止执行” | 使用 `raise pytest.CollectError(...)` 让 PyTest 在收集阶段失败，从而不执行任何测试 |
| **`config.getoption("--demo-mode")` 取值报错** | 参数未在 `pytest_addoption` 中注册，或名称不一致 | 先 `parser.addoption("--demo-mode", ...)` 注册，再在 Hook 中用同名参数取值 |

## ✅ 最佳实践

1.  **先本地、后打包**：99% 的自定义需求在项目根目录 `conftest.py` 中实现 Hook 即可；验证逻辑正确后，再考虑打包为通用插件。
2.  **按“最近公共父目录”放置 Fixture**：所有测试都要用的放项目根目录；子模块专用的放子目录；仅单文件使用的直接写在测试文件顶部。
3.  **环境隔离优先用“同名覆盖”**：子目录 `conftest.py` 用同名 fixture 覆盖父级，是实现“生产配置 vs 测试配置”的标准手段。
4.  **运行态隔离优先用 `scope="function"`**：需要每个测试拿到全新对象时，不要依赖目录层级。
5.  **`session` 固件返回不可变对象或副本**：避免跨测试的状态污染（`tuple` / `data.copy()`）。
6.  **Hook 签名严格照抄官方文档**：不推荐用 `*args, **kwargs` 通配，会失去自省能力。
7.  **删除 items 用整体替换**：`items[:] = new_list` 或反向迭代，避免收集计数错乱。
8.  **插件“装完即用”依赖 `pytest11` 入口点**：外部插件必须在 `pyproject.toml` 注册，否则不会被自动发现。
9.  **诊断三件套**：`pytest --fixtures -v` 查固件来源、`pytest --trace-config` 查 conftest / 插件 / Hook 加载、`pytest --help | grep "pytest_"` 查可用 Hook。
10. **集成第三方插件前先评估质量**：官方列表不是精选集合，需看维护状态、测试覆盖率、文档完整性与社区活跃度。
11. **需要跨项目复用时再打包**：`pip install -e .` 安装后即生效，无需额外激活步骤。

## 🔗 关联笔记
- [[_MOC-pytest]]
- [[Fixture依赖、作用域与内置Fixture]]
- [[自动发现、命令行与执行顺序]]
- [[测试组织与并行执行]]
- [[断言、异常与警告]]
- [[标记系统与条件执行]]
