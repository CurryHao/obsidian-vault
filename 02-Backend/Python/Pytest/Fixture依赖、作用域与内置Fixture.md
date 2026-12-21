---
tags: [pytest, fixture, 作用域, 工厂模式, 内置fixture]
category: 02-Backend/Python/Pytest
created: 2026-07-29
updated: 2026-11-03
status: 🟡 学习中
source: Fixture依赖、作用域与内置Fixture.md
---
# Fixture依赖、作用域与内置Fixture

## 📌 一句话总结
> Fixture 依赖与工厂模式解决“资源如何灵活组装”，作用域决定资源的生命周期与隔离性，内置 Fixture 则覆盖临时文件、标准输出、环境模拟和上下文自省四大高频场景。

## 🧭 内容导航
- [一、Fixture 相互依赖（直接注入）](#一fixture-相互依赖直接注入)
- [二、工厂模式（Factory as Fixture）](#二工厂模式factory-as-fixture)
- [三、内置作用域层级](#三内置作用域层级)
- [四、内置实用 Fixture](#四内置实用-fixture)
- [⚠️ 易错点与限制](#️-易错点与限制)
- [✅ 最佳实践](#-最佳实践)
- [🔗 关联笔记](#-关联笔记)

## 一、Fixture 相互依赖（直接注入）

这是最直观的用法：**一个 Fixture 可以像测试函数一样，在参数中声明另一个 Fixture**。`pytest` 会自动解析依赖关系，构建一个有向无环图（DAG），并保证**被依赖的 Fixture 先执行（深度优先）**。

```python
import pytest

# 1. 底层资源：数据库连接
@pytest.fixture(scope="session")
def db_engine():
    print("\n[Setup] 创建数据库引擎")
    yield "postgresql://localhost:5432/test"
    print("[Teardown] 关闭数据库引擎")

# 2. 中层资源：会话层事务（依赖 db_engine）
@pytest.fixture(scope="function")
def db_session(db_engine):  # ← 显式依赖
    print(f"   [Setup] 基于 {db_engine} 开启事务")
    yield {"conn": db_engine, "txn_id": 123}
    print("   [Teardown] 回滚事务")

# 3. 业务层资源：当前登录用户（依赖 db_session）
@pytest.fixture
def auth_user(db_session):  # ← 多层依赖
    print(f"      [Setup] 在事务 {db_session['txn_id']} 中创建用户")
    user = {"id": 1, "name": "Alice"}
    yield user
    print("      [Teardown] 删除测试用户")

# 测试函数：只需声明最顶层的 Fixture
def test_user_profile(auth_user):
    print(f"         [Test] 验证用户: {auth_user['name']}")
    assert auth_user["id"] == 1
```

**执行顺序（深度优先输出）：**

```text
[Setup] 创建数据库引擎          ← session级
   [Setup] 基于 ... 开启事务     ← function级（依赖引擎）
      [Setup] 在事务 123 中创建用户 ← function级（依赖事务）
         [Test] 验证用户: Alice
      [Teardown] 删除测试用户
   [Teardown] 回滚事务
[Teardown] 关闭数据库引擎
```

> **核心规则**：无论你声明了多少层，`pytest` 永远**先跑最底层（无依赖的），再跑上层**。Teardown 严格逆序执行。

### 终极架构参考（集成 `conftest.py`）

在实际工程中，可以这样组织（三层结构）：

- **`conftest.py`（根）**：定义 `db_engine`（session 级）、`db_session`（function 级）。
- **`conftest.py`（unit/）**：定义 `user_factory`（依赖根部的 `db_session`），并封装好清理逻辑。
- **`test_api.py`**：直接使用 `user_factory` 动态构造参数，聚焦业务断言。

这种分层让**基础资源（DB）**、**制造器（Factory）**和**测试逻辑（Assert）**三者分离，代码极其整洁。

## 二、工厂模式（Factory as Fixture）

直接注入的 Fixture 返回的是**固定对象**。但在真实测试中，我们需要**动态构造不同属性的对象**（比如每个测试要创建不同名字的用户）。此时，让 Fixture 返回一个**“工厂函数（可调用对象）”**，而非数据本身。

### 基础工厂模式（无状态）

```python
@pytest.fixture
def user_factory(db_session):  # 依赖数据库会话
    """返回一个用于动态创建用户的工厂函数"""
    def _create_user(name, age=18, role="free"):
        # 内部使用 db_session 执行插入
        user_id = db_session["conn"].insert(f"INSERT INTO users (name,age,role) VALUES ({name},{age},{role})")
        return {"id": user_id, "name": name, "age": age, "role": role}
    return _create_user

# 测试用例：灵活构造不同的输入
def test_premium_feature(user_factory):
    # Arrange - 动态创建特定用户
    adult_user = user_factory(name="Bob", age=30, role="premium")
    child_user = user_factory(name="Charlie", age=12)  # 使用默认 role="free"
    
    # Act & Assert
    assert adult_user["role"] == "premium"
    assert child_user["age"] == 12
```

### 高级工厂模式（带自动清理的终结器）

工厂每调用一次就生成一个新资源（如插入一条数据库记录）。如果不清理，会污染数据库。这时需要**在工厂内部注册终结器（Finalizer）**，让每个动态生成的对象在测试结束后自动销毁。

```python
import pytest

@pytest.fixture
def user_factory_with_cleanup(db_session):
    """工厂模式 + 自动清理动态创建的资源"""
    created_ids = []  # 闭包变量，记录本次测试中工厂创建的所有ID
    
    def _create_user(name, age):
        user_id = db_session["conn"].insert(f"INSERT INTO users (name,age) VALUES ({name},{age})")
        created_ids.append(user_id)
        return {"id": user_id, "name": name}
    
    yield _create_user  # 先交出工厂函数
    
    # --- 此处是 Fixture 的 Teardown 阶段 ---
    # 批量清理所有动态创建的用户（逆序删除）
    for uid in reversed(created_ids):
        db_session["conn"].delete(f"DELETE FROM users WHERE id={uid}")
        print(f"   [Cleanup] 删除动态用户 ID: {uid}")
```

**使用效果**：无论测试用例用工厂创建了 1 个还是 10 个用户，测试结束后都会被自动清理，无需手动操心。

### 进阶技巧：利用 `request` 对象实现“可配置工厂”

有时工厂需要根据测试的**标记（Marker）**或**参数化**调整行为。可以通过注入 `request` 对象来读取上下文：

```python
@pytest.fixture
def configurable_factory(request):
    default_age = request.node.get_closest_marker("default_age")
    default_age_value = default_age.args[0] if default_age else 18
    
    def _create_user(name, age=default_age_value):
        return {"name": name, "age": age}
    return _create_user

@pytest.mark.default_age(25)  # 自定义标记
def test_with_custom_default(configurable_factory):
    user = configurable_factory("Eve")
    assert user["age"] == 25  # 覆盖了默认的18
```

### 决策指南：何时用直接依赖，何时用工厂模式？

| 判断维度 | 直接依赖注入 | 工厂模式（返回函数） |
| :--- | :--- | :--- |
| **对象是否固定** | ✅ 固定值（如配置字典、单例连接） | ❌ 需在测试中动态定制（不同名字、年龄） |
| **构造逻辑复杂度** | 简单（`return` 字面量） | 复杂（需调用API、计算、入库） |
| **清理策略** | 单个对象，直接用 Fixture 的 `yield` 清理 | 多个对象（批量创建），需在工厂闭包内收集ID并批量清理 |
| **使用频率** | 每次测试只用一次 | 一个测试中可能创建多个不同的对象 |

## 三、内置作用域层级

正确选择作用域，能让测试套件在**速度**与**隔离性**之间取得平衡；选错了，则会导致测试污染或执行效率暴跌。以下按**生命周期时长**（从短到长）拆解四个层级。

### 作用域层级速查表

| 作用域 | 实例化次数 | 生命周期起始 | 生命周期结束 | 典型应用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **`function`**（默认） | **每个测试函数** 1次 | 测试函数执行前 | 测试函数执行后立即销毁 | 轻量级对象、可变数据构造、数据库事务（每个用例独立回滚） |
| **`class`** | **每个测试类** 1次 | 类中第一个测试方法前 | 类中最后一个测试方法后 | 类级别的Mock配置、类共享的测试数据夹具 |
| **`module`** | **每个测试模块（.py文件）** 1次 | 模块中第一个测试前 | 模块中最后一个测试后 | 模块级数据库连接池、加载大型配置文件 |
| **`session`** | **整个测试会话** 1次 | `pytest` 启动时 | `pytest` 退出时（所有测试结束） | 全局应用启动、外部容器（Docker/Database）生命周期、昂贵的API客户端 |

### 深入解读：每种作用域的战场

#### `function`（默认，最安全）

- **执行逻辑**：每个 `test_*` 函数都会触发该固件的 Setup 和 Teardown。
- **代码示例**：

```python
@pytest.fixture
def clean_counter():
    counter = {"count": 0}
    yield counter
    # 无需额外清理，但每个测试都会拿到新的 {count:0}
```

- **选择理由**：当你需要**绝对隔离**，避免任何可变状态跨测试泄漏时。

#### `class`（逻辑分组共享）

- **执行逻辑**：类中第一个方法前执行 Setup，最后一个方法后执行 Teardown。若类中存在参数化方法，依然只在类整体生命周期内执行一次。
- **代码示例**：

```python
@pytest.fixture(scope="class")
def class_db_connection():
    conn = create_db_conn()
    conn.execute("CREATE TABLE temp ...")  # 一次性建表
    yield conn
    conn.execute("DROP TABLE temp ...")    # 类结束后清理

class TestUserDB:
    def test_insert(self, class_db_connection):
        # 可以共用同一个连接
        assert class_db_connection.insert(...) 
```

- **适用陷阱**：类内多个测试方法会共享状态（如 `conn` 事务），若某个方法修改了数据，后续方法会看到修改，需谨慎。

#### `module`（文件级缓存）

- **执行逻辑**：该固件会在模块（.py 文件）中的**第一个测试执行前**完成 Setup，直到该模块中**最后一个测试执行完**才 Teardown。
- **典型场景**：加载一个几百 MB 的词库文件或 AI 模型。如果每个 `function` 都加载一次，测试会慢到无法接受；module 级加载一次，整个文件内的测试都可复用。
- **注意**：如果模块内有多个测试函数修改了该对象的内部状态，顺序依赖风险上升。

#### `session`（全局单例，最高效也最危险）

- **执行逻辑**：整个 `pytest` 进程生命周期内只执行一次。当执行 `pytest tests/` 扫描所有子目录时，session 级固件会在最开始被激活。
- **典型场景**：启动 Docker 测试容器、初始化整个测试数据库 Schema、创建全局 HTTP 会话池。

```python
@pytest.fixture(scope="session")
def global_docker_env():
    docker_client = start_docker_compose()  # 启动所有依赖
    wait_for_healthy()
    yield docker_client
    docker_client.down()  # 全部测试结束后销毁
```

- **致命红线**：session 级固件中**绝对不要**包含可变状态（如全局列表、累加器），因为所有测试共享此对象，会引发难复现的失败。

### 嵌套执行顺序的“栈”机制（极其重要）

当不同作用域的 `autouse` 固件混合时，执行顺序遵循 **Setup 顺序由外到内（大->小），Teardown 顺序由内到外（小->大）**，类似一个“洋葱模型”。

**执行顺序图解（以 session -> module -> function 为例）：**

```text
[Session Setup] 开始
   → [Module Setup] 开始
        → [Function Setup] 开始
             → [测试函数执行]
        → [Function Teardown] 结束
   → [Module Teardown] 结束
[Session Teardown] 结束
```

**具体代码验证（在 conftest.py 中）：**

```python
@pytest.fixture(scope="session", autouse=True)
def s():
    print("\nSession Start")
    yield
    print("Session End")

@pytest.fixture(scope="module", autouse=True)
def m():
    print("  Module Start")
    yield
    print("  Module End")

@pytest.fixture(autouse=True)
def f():
    print("    Func Start")
    yield
    print("    Func End")

# 执行任意测试，控制台输出会严格按上述缩进层级打印。
```

> **记忆口诀**：大先 setup，小先 teardown；后进先出（LIFO）。

### 决策矩阵：我该选哪个？

| 考量维度 | `function` | `class` | `module` | `session` |
| :--- | :--- | :--- | :--- | :--- |
| **执行速度** | 慢（重复setup/teardown开销大） | 中 | 快 | **极快** |
| **隔离性** | **极好**（完全独立） | 中（类内共享） | 差（模块内共享） | **极差**（全局共享） |
| **调试难度** | 低（失败容易复现） | 中 | 高（污染源难定位） | **极高**（极易踩坑） |
| **推荐默认值** | ✅ **90%场景首选** | 仅当类中方法需共享昂贵的连接时 | 加载静态配置/只读数据 | 仅用于启动/停止外部基础设施 |

## 四、内置实用 Fixture

这四个 Fixture 是 PyTest 官方提供的“瑞士军刀”，覆盖了测试中最常遇到的**临时文件、标准输出、环境模拟和上下文自省**四大场景。它们开箱即用，无需安装任何插件。

### 1. `tmp_path`：临时文件与目录管理（现代版）

- **作用**：为每个测试创建一个独立的临时目录，测试结束后自动清理。
- **类型**：返回 `pathlib.Path` 对象（Python 3.5+ 标准），比旧版的 `tmpdir`（返回 `py.path.local`）更现代、更类型友好。
- **作用域**：默认 `function`（每个测试独立）。

```python
def test_write_and_read(tmp_path):
    # Arrange：在临时目录下创建子目录和文件
    data_dir = tmp_path / "data"
    data_dir.mkdir()
    file_path = data_dir / "config.json"
    
    # Act：写入文件
    file_path.write_text('{"key": "value"}')
    
    # Assert：读取并验证
    content = file_path.read_text()
    assert content == '{"key": "value"}'
    assert file_path.exists() is True
    # 测试结束后，tmp_path 及其所有内容被自动删除
```

**陷阱与进阶**：

- **与 `tmp_path_factory` 的区别**：`tmp_path` 是函数级（每个测试独立）；`tmp_path_factory` 是 `session` 级，用于在 `session` 级 Fixture 中创建跨测试共享的临时目录。
- **切勿手动删除**：`pytest` 会自动清理，手动 `rmtree` 不仅多余，还可能因权限问题导致清理失败。

### 2. `capsys`：捕获标准输出与错误输出

- **作用**：捕获 `sys.stdout` 和 `sys.stderr` 的输出，用于断言打印内容或日志（非 `logging` 模块）。
- **方法**：`capsys.readouterr()` 返回 `(out, err)` 元组。

```python
def greet(name):
    print(f"Hello, {name}!")
    return True

def test_greet_output(capsys):
    # Act
    result = greet("Alice")
    
    # Assert：验证返回值
    assert result is True
    
    # Assert：验证打印内容（极其精准）
    captured = capsys.readouterr()
    assert captured.out == "Hello, Alice!\n"  # 注意 print 自带换行
    assert captured.err == ""
```

**极易踩中的陷阱**：

- **与 `-s` 参数冲突**：当你使用 `pytest -s`（关闭捕获）运行时，`capsys` 会失效，`readouterr()` 返回空字符串。**解决方法**：调试时不要用 `-s` 测试 `capsys` 逻辑，或者在配置文件中禁止同时使用。
- **多次调用会清空缓冲区**：`capsys.readouterr()` 是**消费型**的，第二次调用会返回空。务必在捕获完输出后立即断言。

### 3. `monkeypatch`：动态修改环境（Mock 的轻量级替代）

- **作用**：在运行时安全地修改对象、环境变量、字典项和属性，测试结束后**自动复原**，无需手动恢复。
- **它是 `unittest.mock` 的完美补充**：适合修改全局配置、环境变量、第三方库的不可控属性。

| 方法 | 用途 | 示例 |
| :--- | :--- | :--- |
| `monkeypatch.setattr(obj, name, value)` | 修改对象属性/方法 | `monkeypatch.setattr(os, "getcwd", lambda: "/fake")` |
| `monkeypatch.setenv(name, value)` | 设置环境变量 | `monkeypatch.setenv("API_KEY", "test-123")` |
| `monkeypatch.setitem(dict, key, value)` | 修改字典项 | `monkeypatch.setitem(os.environ, "PATH", "/new/path")` |
| `monkeypatch.delattr(obj, name)` | 删除属性 | 模拟属性不存在的情况 |

**实战：Mock 外部 API 调用**：

```python
import requests

def fetch_user_data(user_id):
    response = requests.get(f"https://api.example.com/users/{user_id}")
    return response.json()

def test_fetch_user_data(monkeypatch):
    # 定义一个假的 get 函数，替换 requests.get
    def mock_get(*args, **kwargs):
        class MockResponse:
            def json(self):
                return {"id": 1, "name": "Mocked User"}
        return MockResponse()
    
    monkeypatch.setattr(requests, "get", mock_get)
    
    # Act
    result = fetch_user_data(999)
    
    # Assert
    assert result["name"] == "Mocked User"
```

**核心优势**：与 `unittest.mock.patch` 装饰器不同，`monkeypatch` 是**命令式**的，可以在 Fixture 或测试函数中间动态决策，灵活性极高。

### 4. `request`：测试上下文自省（Fixtures 的“上帝视角”）

- **作用**：提供当前测试函数/类/模块的**元信息**，是构建高级 Fixture 的关键依赖。
- **常用属性**：

| 属性 | 描述 | 实战场景 |
| :--- | :--- | :--- |
| `request.param` | 获取参数化传入的当前参数值 | 实现 **`indirect=True`** 的参数化 Fixture |
| `request.node` | 当前测试节点对象 | 获取测试名称、标记、命令行参数 |
| `request.fixturename` | 当前 Fixture 的名称（自省） | 在 Fixture 内部打印日志时标识来源 |
| `request.config` | Pytest 配置对象 | 读取 `pyproject.toml` 中的自定义配置 |
| `request.cls` | 当前测试所属的类（若有） | 类级别 Fixture 中获取类属性 |
| `request.module` | 当前测试所属的模块 | 模块级 Fixture 中获取模块名 |

**经典用法：参数化 Fixture（`indirect=True`）**：

```python
import pytest

# 定义一个 Fixture，其行为依赖参数化传入的值
@pytest.fixture
def user_role(request):
    role = request.param  # 从参数化中取值
    if role == "admin":
        return {"permissions": ["read", "write", "delete"]}
    elif role == "guest":
        return {"permissions": ["read"]}
    else:
        return {"permissions": []}

# indirect=True 表示参数 'user_role' 的值会传给 Fixture，而非测试函数
@pytest.mark.parametrize("user_role", ["admin", "guest", "anonymous"], indirect=True)
def test_permissions(user_role):
    if user_role["permissions"]:
        assert "read" in user_role["permissions"]
    # 这个测试会分别用 admin/guest/anonymous 三种角色运行三次
```

### 5. 组合实战：四剑合璧

假设你在测试一个**读取环境变量并写入临时文件、同时打印日志**的函数：

```python
import os

def generate_report():
    env = os.getenv("APP_MODE", "prod")
    print(f"Generating report for {env} mode...")
    with open("report.txt", "w") as f:
        f.write(f"Mode: {env}")
    return "success"

def test_report_generation(tmp_path, capsys, monkeypatch, request):
    # 1. monkeypatch：将 APP_MODE 强制设为 test
    monkeypatch.setenv("APP_MODE", "test")
    
    # 2. 结合 tmp_path：修改当前工作目录到临时目录，防止污染项目根目录
    monkeypatch.chdir(tmp_path)  # 这也是 monkeypatch 的常用技巧！
    
    # 3. Act：执行被测函数（现在它会在临时目录下创建 report.txt）
    result = generate_report()
    
    # 4. 使用 capsys 验证打印日志
    captured = capsys.readouterr()
    assert captured.out == "Generating report for test mode...\n"
    
    # 5. 使用 tmp_path 验证文件内容
    report_file = tmp_path / "report.txt"
    assert report_file.read_text() == "Mode: test"
    
    # 6. 可选：使用 request.node 打印调试信息
    print(f"\n[Debug] Test {request.node.name} completed in {tmp_path}")
```

### 6. 选型建议

| 内置 Fixture | 一句话场景 | 替代方案（何时不用） |
| :--- | :--- | :--- |
| **`tmp_path`** | 测试文件读写、生成图片/报告 | 若只是构造内存对象（字典/列表），无需它 |
| **`capsys`** | 测试 `print()` 或命令行输出 | 测试 `logging` 模块时，使用 `caplog`（另一个内置 Fixture）更专业 |
| **`monkeypatch`** | 修改环境变量、Mock 单个函数属性 | 需要复杂行为验证（如断言调用次数）时，配合 `unittest.mock` 使用 |
| **`request`** | 高级 Fixture 编写、参数化注入、访问配置 | 普通测试函数无需使用，仅用于 Fixture 定义层 |

这些 Fixture 覆盖了 80% 的日常测试场景。

## ⚠️ 易错点与限制

### Fixture 依赖与工厂模式

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **工厂内使用 `session` 级 Fixture，导致状态累积** | 工厂函数引用了一个 `session` 级的可变对象（如列表），多次调用工厂追加数据，影响后续测试 | 工厂函数内部**每次调用时创建新容器**（如 `data = []`），而非引用外部闭包变量 |
| **直接依赖工厂函数而非工厂结果** | 测试参数写 `def test(user_factory):`，但忘记调用 `user_factory()`，直接把函数对象当数据用 | 记得加括号调用；或在工厂命名时加动词前缀（`make_user`）来提醒自己 |
| **嵌套工厂依赖死循环** | Fixture A 依赖 B，B 依赖 A（循环依赖），Pytest 抛出 `RecursionError` | 检查依赖图，提取公共底层资源（如数据库连接），让 A 和 B 都依赖底层 C，而非互相依赖 |

### 作用域层级

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **参数化 + session固件乱序** | 将 `@pytest.mark.parametrize` 与 `session` 级固件混用，参数化产生的多个测试会重复使用同一个全局对象，导致“先跑的参数污染后续参数” | 参数化场景下，**禁用 `session`**，必须降级为 `function` 确保每组参数独立 |
| **Module级固件修改内部列表** | `my_list.append(x)` 导致模块内测试B看到了测试A添加的数据 | 若必须共享，请在固件中**返回深拷贝**（`return data.copy()`）或将可变操作封装为不可变函数 |
| **Session级清理因异常未执行** | `yield` 后的 Teardown 代码若前面有异常抛出，依然会执行（这是 `yield` 的优势）。但若**进程被强制终止（SIGKILL）**，则清理无法执行 | 编写防御性代码：在 `yield` 外加 `try...finally` 包裹，或依赖外部编排工具确保资源回收 |

### 内置 Fixture

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **`capsys` 与 `-s` 参数冲突** | `pytest -s` 关闭捕获后，`capsys` 失效，`readouterr()` 返回空字符串 | 调试时不要用 `-s` 测试 `capsys` 逻辑，或在配置文件中禁止同时使用 |
| **`capsys.readouterr()` 多次调用返回空** | 它是**消费型**的，读取后清空缓冲区 | 捕获完输出后立即断言 |
| **手动删除 `tmp_path`** | `pytest` 会自动清理 | 不要手动 `rmtree`，避免多余操作及权限问题 |

## ✅ 最佳实践

1. **默认无脑选 `function`**：这是 `pytest` 官方推荐的默认值，能保证测试独立、可预测。
2. **只有当性能测试（Profile）明确显示 `function` 作用域导致整体耗时超过 5 秒时**，才考虑向上提升至 `module` 或 `session`。
3. **`session` 仅限 `conftest.py` 根目录使用**，且必须确保其返回值是**不可变的单例**（如只读的配置字典），绝不用作状态容器。
4. **工厂模式**：动态创建多个对象时返回工厂函数，并在闭包内收集创建的资源 ID，在 `yield` 之后逆序批量清理。
5. **分层组织**：基础资源（DB）放根部 `conftest.py`，制造器（Factory）放子目录 `conftest.py`，测试文件只聚焦业务断言。
6. **内置 Fixture 组合**：`monkeypatch.setenv` 模拟环境、`monkeypatch.chdir(tmp_path)` 隔离工作目录、`capsys` 验证输出、`tmp_path` 验证文件、`request.node` 输出调试信息。

## 🔗 关联笔记
- [[_MOC-pytest]]
- [[conftest、插件机制与Hook开发]]
- [[参数化与数据驱动]]
- [[Mock与外部依赖模拟]]
