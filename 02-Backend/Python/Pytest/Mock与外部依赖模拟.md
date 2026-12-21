---
tags: [pytest, mock, monkeypatch, 外部依赖, 环境隔离]
category: 02-Backend/Python/Pytest
created: 2026-07-29
updated: 2026-11-03
status: 🟡 学习中
source: Mock与外部依赖模拟.md
---
# Mock与外部依赖模拟

## 📌 一句话总结
> Pytest 生态用 `mocker`（pytest-mock）、`monkeypatch` 与 `freezegun`/`pyfakefs` 等专用库组成分层武器库：用 `mocker` 构造可断言的 Mock、用 `monkeypatch` 做存根与环境隔离、用专用库驯服时间/随机数/文件系统，在自动清理的前提下消除网络、数据库、文件、环境变量、时间、随机数等外部依赖带来的不确定性。

## 🧭 内容导航
- [一、pytest-mock 与 mocker](#一pytest-mock-与-mocker)
- [二、monkeypatch 动态替换](#二monkeypatch-动态替换)
- [三、环境变量、时间与随机数](#三环境变量时间与随机数)
- [四、外部依赖模拟策略](#四外部依赖模拟策略)
- [⚠️ 易错点与限制](#️-易错点与限制)
- [✅ 最佳实践](#-最佳实践)
- [🔗 关联笔记](#-关联笔记)

## 一、pytest-mock 与 mocker

### 为什么是 `pytest-mock`？它解决了什么痛点？

`pytest-mock` 并非要替代 `unittest.mock`，而是为它在 `pytest` 生态中提供了一个更自然、更“Pythonic”的接口。它是一个围绕 `unittest.mock` 的**轻量级包装器（thin-wrapper）**，核心是提供一个 `mocker` fixture，让 Mock 的创建和管理与 `pytest` 的风格无缝融合。

直接使用 `unittest.mock` 时，常见的两种方式都有其不便之处：

*   **`with` 上下文管理器**：当需要模拟多个对象时，会导致代码陷入多层嵌套，破坏测试的流畅性。
*   **`@patch` 装饰器**：虽然避免了嵌套，但会导致测试函数参数增多且顺序与装饰器相反，容易出错。同时，它与 `pytest` 的 fixture 和参数化功能配合不佳。

`pytest-mock` 通过 `mocker` fixture 解决了这些问题，带来以下核心价值：

1.  **自动清理，确保隔离**：`mocker.patch()` 创建的补丁在测试结束后会被**自动撤销（automatically undone）**，无需手动 `stop()`，从根本上避免了 Mock 污染。
2.  **更简洁的语法**：`mocker.patch()` 直接返回 Mock 对象，减少了样板代码。
3.  **增强的断言错误报告**：当 `mock.assert_called_with()` 等断言失败时，`pytest-mock` 会利用 `pytest` 的先进断言机制，生成更清晰、更具可读性的差异报告。
4.  **额外的实用工具**：提供了 `mocker.spy` 和 `mocker.stub` 等便捷功能。
5.  **完整的类型注解**：`pytest-mock` 提供了完整的类型注解，便于静态类型检查。

### `mocker` Fixture：核心 API 使用指南

`mocker` fixture 的 API 设计与 `unittest.mock` 高度一致，学习成本极低。

#### 1. 基础补丁 (`mocker.patch`)

这是最常用的方法，用于替换指定路径的对象。

```python
# myapp/services.py
import requests

def get_cat_facts():
    response = requests.get("https://catfact.ninja/fact")
    return response.json()['fact']
```

```python
# test_services.py
import pytest
from myapp.services import get_cat_facts

def test_get_cat_facts(mocker):
    # 1. 创建补丁，替换 'myapp.services.requests.get'
    #    注意：要 patch 的是对象被**使用**的地方，而非定义的地方
    mock_get = mocker.patch('myapp.services.requests.get')

    # 2. 配置 Mock 对象的行为
    mock_response = mocker.Mock()
    mock_response.json.return_value = {'fact': 'Cats sleep a lot.'}
    mock_get.return_value = mock_response

    # 3. 执行测试
    result = get_cat_facts()

    # 4. 断言
    assert result == 'Cats sleep a lot.'
    mock_get.assert_called_once_with("https://catfact.ninja/fact")
```

#### 2. 补丁对象方法 (`mocker.patch.object`)

当需要替换一个对象的特定方法时，使用此方法更安全、更精确。

```python
class UserRepository:
    def save(self, user):
        # ... 保存用户到数据库
        pass

def create_user(repo, name):
    repo.save({"name": name})
```

```python
def test_create_user(mocker):
    mock_repo = mocker.Mock(spec=UserRepository)
    # 使用 patch.object 替换 UserRepository.save 方法
    mock_save = mocker.patch.object(UserRepository, 'save')

    create_user(mock_repo, 'Alice')

    mock_save.assert_called_once_with({"name": "Alice"})
```

#### 3. 配置返回值 (`return_value`) 和副作用 (`side_effect`)

*   **`return_value`**: 指定 Mock 对象被调用时返回的值。
*   **`side_effect`**: 可以指定一个异常、一个可迭代对象（每次调用返回下一个值）或一个函数。

```python
def test_api_retry(mocker):
    # 模拟前两次调用失败，第三次成功
    mock_fetch = mocker.patch(
        'myapp.api.fetch',
        side_effect=[ConnectionError(), ConnectionError(), {'data': 'ok'}]
    )

    result = fetch_with_retry()  # 假设这个函数会重试
    assert result == {'data': 'ok'}
    assert mock_fetch.call_count == 3
```

#### 4. 间谍 (`mocker.spy`)

与 `mocker.patch` 完全替换原方法不同，`mocker.spy` 会**保留原方法的原始逻辑**，同时允许你追踪它的调用信息。

```python
# myapp/tax.py
def calculate_tax(amount):
    return amount * 0.1
```

```python
def test_tax_calculation(mocker):
    # 在 calculate_tax 上创建一个 spy
    spy = mocker.spy(myapp.tax, 'calculate_tax')

    result = process_order(amount=1000)  # 假设这个函数内部调用了 calculate_tax

    # 验证 calculate_tax 被正确调用，且原始逻辑被执行
    spy.assert_called_once_with(1000)
    assert spy.spy_return == 100.0  # 原始函数的返回值
    assert result == 1100.0
```

#### 5. 桩 (`mocker.stub`)

`mocker.stub` 创建一个可以接受任何参数的 Mock 对象，主要用于测试回调函数等场景。

```python
def test_callback(mocker):
    callback = mocker.stub(name="my_callback")
    # 将这个 stub 传递给某个函数，该函数会调用它
    some_function(callback)
    callback.assert_called_once_with(1, 2, 3)
```

### `pytest-mock` 与 `unittest.mock` 的对比

| 特性 | `unittest.mock` (直接使用) | `pytest-mock` (通过 `mocker`) |
| :--- | :--- | :--- |
| **清理机制** | 需手动管理（`patch.stop`）或依赖上下文/装饰器 | **自动清理**，随测试结束而结束 |
| **语法简洁性** | 多层装饰器或 `with` 嵌套，较繁琐 | 扁平化，所有补丁在函数内顺序执行 |
| **与 Pytest 集成** | 需处理装饰器顺序与 fixture 参数的冲突 | 原生支持，`mocker` 就是一个 fixture |
| **错误报告** | 标准输出，信息有限 | **增强输出**，提供参数差异的详细比较 |
| **额外工具** | 无 | 提供 `spy`, `stub` 等便捷工具 |
| **类型注解** | 有限 | **完全类型注解**，支持 `mypy` |

### 高级配置与集成

*   **使用独立的 `mock` 包**：若需要使用比 Python 内置版本更新的 `mock` 包，可在 `pytest.ini` 中配置：
    ```ini
    [pytest]
    mock_use_standalone_module = true
    ```
*   **禁用增强的错误报告**：如果增强的报告导致问题，可以关闭：
    ```ini
    [pytest]
    mock_traceback_monkeypatch = false
    ```

### 常见陷阱

1.  **补丁的位置 ("Where to patch")**：这是最常见的错误。应该 patch 对象**被使用的地方**，而不是它**被定义的地方**。
2.  **`mocker` 与 `monkeypatch` 的抉择**：
    *   **`monkeypatch`**：适合替换简单的属性、环境变量等。
    *   **`mocker` (`pytest-mock`)**：适合创建功能完整的 Mock 对象，特别是需要模拟行为、验证调用时。
3.  **为 Mock 指定 `spec`**：使用 `mocker.Mock(spec=SomeClass)` 或 `autospec=True`，可以让 Mock 拥有与真实对象相同的接口，避免因拼写错误导致的测试通过但生产失败的问题。

### 安装

```bash
pip install pytest-mock
```

## 二、monkeypatch 动态替换

`monkeypatch` 是 PyTest 内置的“外科手术刀”——它允许你在**运行时**安全地替换任何 Python 对象的属性、方法、环境变量甚至内置函数，并在测试结束后**自动完美复原**。它是实现**测试隔离**和**消除外部依赖**最直接、最强大的工具。

与 `unittest.mock` 的**声明式**风格（通过装饰器或上下文管理器）不同，`monkeypatch` 是**命令式**的——你可以在测试函数或 Fixture 的任意时刻动态决策替换策略，极其灵活。

### 1. 核心方法速查表（按场景分类）

| 方法 | 作用 | 典型场景 |
| :--- | :--- | :--- |
| **`monkeypatch.setattr(obj, name, value)`** | 替换对象属性/方法（最常用） | Mock `requests.get`、替换 `datetime.now`、替换类内部方法 |
| **`monkeypatch.setenv(name, value)`** | 设置环境变量（自动恢复） | 切换 `APP_MODE`、`API_KEY`、数据库连接串 |
| **`monkeypatch.setitem(dict, key, value)`** | 修改字典项（如 `os.environ`、`sys.modules`） | 模拟模块不存在、修改配置字典 |
| **`monkeypatch.delattr(obj, name)`** | 删除属性（模拟缺失场景） | 测试降级逻辑，如检测不到GPU时切回CPU |
| **`monkeypatch.chdir(path)`** | 临时切换当前工作目录 | 测试文件读写逻辑，避免污染项目根目录 |
| **`monkeypatch.syspath_prepend(path)`** | 临时将路径添加到 `sys.path` | 动态导入测试辅助模块 |

### 2. 实战场景一：替换时间/随机数（打破不确定性）

**场景**：测试一个依赖当前日期进行折扣计算的函数。直接测试会导致每天结果不同。

```python
import datetime
import pytest

def get_discount():
    # 每周三打8折
    return 0.8 if datetime.datetime.now().weekday() == 2 else 1.0

def test_wednesday_discount(monkeypatch):
    # 定义一个固定的“假周三”时刻（2024-01-03 是周三）
    class FakeDateTime:
        @classmethod
        def now(cls):
            return datetime.datetime(2024, 1, 3, 10, 0, 0)

    # 动态替换 datetime.datetime 的 now 方法
    monkeypatch.setattr(datetime.datetime, "now", FakeDateTime.now)

    assert get_discount() == 0.8  # 永远稳定
```

### 3. 实战场景二：替换文件系统操作（避免IO副作用）

**场景**：测试 `os.path.exists` 和文件读取，但不想真实创建文件。

```python
import os
import json

def load_config():
    if os.path.exists("config.json"):
        with open("config.json") as f:
            return json.load(f)
    return {"default": "value"}

def test_load_config_file_not_exists(monkeypatch):
    # 让 os.path.exists 永远返回 False（即使文件真实存在）
    monkeypatch.setattr(os.path, "exists", lambda path: False)

    result = load_config()
    assert result == {"default": "value"}

def test_load_config_file_exists(monkeypatch):
    # 让 open 返回模拟的文件对象（而非真实文件）
    mock_file_content = '{"key": "mocked"}'

    class MockFile:
        def read(self):
            return mock_file_content
        def __enter__(self):
            return self
        def __exit__(self, *args):
            pass

    # 替换内置的 open 函数！(极其强大)
    monkeypatch.setattr("builtins.open", lambda *args, **kwargs: MockFile())
    # 同时让 exists 返回 True
    monkeypatch.setattr(os.path, "exists", lambda path: True)

    result = load_config()
    assert result == {"key": "mocked"}
```

### 4. 实战场景三：替换第三方SDK（避免真实网络调用）

**场景**：测试支付服务，但不想真实调用支付宝/微信的API。

```python
import requests

class PaymentService:
    def charge(self, user_id, amount):
        resp = requests.post("https://api.payment.com/charge", json={"uid": user_id, "amount": amount})
        return resp.json()["status"]

def test_charge_success(monkeypatch):
    # 定义假的 requests.post
    def fake_post(*args, **kwargs):
        class MockResponse:
            def json(self):
                return {"status": "success", "txn_id": "123"}
        return MockResponse()

    monkeypatch.setattr(requests, "post", fake_post)

    service = PaymentService()
    assert service.charge(1, 100) == "success"
```

### 5. 高级技巧：替换类的方法（而非实例方法）

`monkeypatch.setattr` 既可以替换**实例方法**（需要传 `self`），也可以替换**类方法/静态方法**。当替换类方法时，必须确保替换的函数签名匹配。

```python
class Calculator:
    @classmethod
    def add(cls, x, y):
        return x + y

def test_class_method(monkeypatch):
    # 类方法第一个参数是 cls，必须保留
    def fake_add(cls, x, y):  # 签名必须一致
        return x * y  # 偷换为乘法

    monkeypatch.setattr(Calculator, "add", fake_add)
    assert Calculator.add(2, 3) == 6  # 实际执行了 2*3
```

### 6. `monkeypatch` vs `unittest.mock` / `pytest-mock`：何时用谁？

| 对比维度 | **`monkeypatch`（内置）** | **`unittest.mock` / `pytest-mock`（第三方）** |
| :--- | :--- | :--- |
| **核心能力** | 替换属性/方法/环境变量，**仅关注返回值** | 创建Mock对象，**可断言调用次数**（`assert_called_once`） |
| **编程风格** | **命令式**（在函数内动态替换） | **声明式**（装饰器/上下文管理器） |
| **签名检查** | 不检查，极易因签名不匹配导致 `TypeError` | 默认更宽容，`spec` 参数可开启检查 |
| **推荐场景** | 替换环境变量、`os` 模块、`datetime`、内置函数 | 替换复杂对象、需要验证“是否被调用”的交互测试 |
| **最佳实践** | 两者可**结合使用**：`monkeypatch` 改环境，`mocker`（pytest-mock）改复杂API | |

**组合实战（黄金搭档）**：
```python
def test_with_both(monkeypatch, mocker):
    # monkeypatch 改环境变量
    monkeypatch.setenv("API_VERSION", "v2")

    # mocker (pytest-mock) 替换 requests 并断言调用
    mock_get = mocker.patch("requests.get")
    mock_get.return_value.json.return_value = {"data": "test"}

    # 执行逻辑...
    mock_get.assert_called_once()  # 验证是否真调用了
```

### 7. 极易踩中的 3 个致命陷阱（签名与作用域）

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **TypeError: fake_function() takes 0 positional arguments but 1 was given** | 替换实例方法时，Python 自动传入 `self`，但你的假函数没定义 `self` 参数 | 假函数签名必须与目标函数**完全一致**。若不确定，用 `*args, **kwargs` 通配：`def fake(*args, **kwargs): ...` |
| **替换内置函数（如 `open`）导致其他测试失败** | 未使用 `monkeypatch` 的自动恢复机制，或错误地使用了 `setattr` 而非 `setattr("builtins", "open", ...)` | **必须**用 `monkeypatch.setattr("builtins.open", fake_open)`，且作用域限定在当前测试函数内 |
| **`monkeypatch.chdir` 导致后续文件路径断言失败** | 切换了工作目录，但硬编码了 `./data.txt` 之类的相对路径 | 使用 `tmp_path` 结合 `chdir`：`monkeypatch.chdir(tmp_path)`，让所有相对路径指向临时目录 |

### 8. 终极原则：区分“存根（Stub）”与“模拟（Mock）”

- **`monkeypatch` 擅长做“存根（Stub）”**：替换掉深层依赖，让被测函数只关注业务逻辑，返回固定值。
- **若需要验证“这个函数是否被调用了3次”、“参数是否正确”，请使用 `pytest-mock` 或 `unittest.mock`**，它们提供了 `assert_called_with` 等能力。

### 9. 诊断技巧：验证替换是否生效

在测试中临时打印对象类型，或使用 `pytest -s` 查看 `print` 输出：

```python
def test_debug(monkeypatch):
    monkeypatch.setattr(os, "getcwd", lambda: "/fake/path")
    print(os.getcwd())  # 输出 /fake/path
    # 测试结束后自动恢复
```

## 三、环境变量、时间与随机数

环境变量、系统时间、随机数生成器共同构成了测试中“不可控依赖”的铁三角。如果不能将它们驯服，测试就会变得随机失败（Flaky）或依赖特定运行环境。下面是一套从**内置工具**到**专用第三方库**的分层模拟策略。

### 1. 模拟环境变量：`monkeypatch` 的“主场”

环境变量是跨进程的全局状态，必须**隔离**。`monkeypatch` 提供了最安全、最简洁的操作。

#### 核心 API
```python
import os
import pytest

def test_env_variables(monkeypatch):
    # 1. 设置环境变量（测试结束后自动恢复原值或删除）
    monkeypatch.setenv("API_KEY", "test-secret-123")
    monkeypatch.setenv("APP_MODE", "debug")

    # 2. 删除环境变量（模拟未定义状态）
    monkeypatch.delenv("DATABASE_URL", raising=False)  # raising=False 防止变量不存在时报错

    # 3. 验证
    assert os.getenv("API_KEY") == "test-secret-123"
    assert os.getenv("DATABASE_URL") is None
```

#### 高阶技巧：`prepend` 和 `append` 修改 PATH 类变量
```python
def test_modify_path(monkeypatch):
    # 在 PATH 前面追加目录（不影响现有路径）
    monkeypatch.setenv("PATH", "/my/custom/bin", prepend=os.pathsep)
    assert os.getenv("PATH").startswith("/my/custom/bin")
```

**致命陷阱**：永远**不要**直接修改 `os.environ` 字典而不在 `teardown` 中恢复，因为环境变量是进程全局的，会污染后续测试。**必须**使用 `monkeypatch` 自动恢复机制。

### 2. 模拟系统时间：`freezegun` vs `monkeypatch`

模拟时间是测试**时效性逻辑**（如过期判断、定时任务、报表生成）的唯一可靠方式。有两种方案：

#### 方案一：专用库 `freezegun`（强烈推荐，工业标准）
`freezegun` 能够**全局冻结**所有 `datetime`、`time` 模块的调用，且支持时间旅行（Tick）。

```python
# 安装: pip install freezegun
from freezegun import freeze_time
import datetime
import pytest

# 1. 装饰器模式：冻结在特定时间
@freeze_time("2025-01-01 12:00:00")
def test_expired_token():
    token = generate_token(expire_minutes=30)
    # 此时 datetime.now() 始终返回 2025-01-01 12:00:00
    assert token.is_expired() is False

# 2. 上下文管理器模式（更灵活，可内嵌在测试中）
def test_with_time_travel():
    with freeze_time("2025-01-01 10:00:00") as frozen_time:
        # 执行逻辑...
        frozen_time.tick(delta=datetime.timedelta(minutes=10))  # 快进 10 分钟
        # 当前时间变为 10:10
        assert is_business_hours() is True
```

#### 方案二：手动 `monkeypatch`（轻量，无需第三方库）
如果不想引入额外依赖，可以手动替换 `datetime.datetime.now`。

```python
import datetime

def test_manual_freeze(monkeypatch):
    class FakeDateTime:
        @classmethod
        def now(cls):
            return datetime.datetime(2025, 1, 1, 12, 0, 0)

    # 注意：要 patch 被测模块中引用的位置
    monkeypatch.setattr("my_module.datetime.datetime", FakeDateTime)

    # 但注意：这会 patch 整个 datetime.datetime 类，可能导致其他方法（如 fromtimestamp）失效。
    # 更精准的做法是仅 patch now 方法，但 Python 的 C 扩展限制较多，故首选 freezegun。
```

**抉择建议**：在需要**断言时间差**或**连续 tick** 的场景，`freezegun` 是必选；若仅需一个固定的静态时间戳，用 `monkeypatch` 即可。

### 3. 模拟随机数种子：`random.seed` vs `mocker.patch`

随机数测试的目标是**保证每次运行得到相同的结果**，从而让测试稳定。有两种策略：

#### 策略一：固定种子（适用于使用 `random` 模块）
在测试或 fixture 中调用 `random.seed(42)`，保证伪随机序列一致。

```python
import random
import pytest

@pytest.fixture(autouse=True)
def set_random_seed():
    """所有测试自动使用固定种子"""
    random.seed(42)
    yield
    # 无需恢复，后续测试依然使用固定种子；若需完全隔离，可在此处 random.seed(None) 重置

def test_random_shuffle():
    data = [1, 2, 3, 4, 5]
    random.shuffle(data)
    # 每次运行，data 的顺序都是 [3, 5, 1, 4, 2] (固定)
    assert data == [3, 5, 1, 4, 2]
```

#### 策略二：Mock 具体随机函数（适用于只关心特定返回值）
若被测逻辑只调用了 `random.randint` 或 `random.choice`，直接 Mock 返回值比固定种子更精准。

```python
def test_random_choice(mocker):
    # 强制 random.choice 永远返回 "rock"
    mocker.patch("my_module.random.choice", return_value="rock")

    result = play_rps()  # 内部调用 random.choice(["rock","paper","scissors"])
    assert result == "rock"

def test_random_randint(mocker):
    # 强制 random.randint(1, 10) 永远返回 7
    mocker.patch("my_module.random.randint", return_value=7)
    assert roll_dice() == 7
```

#### 策略三：使用 `numpy.random` 时的处理
如果项目使用 NumPy，需要分别设置 `np.random.seed(42)`，因为它有自己的随机数生成器状态。

```python
import numpy as np

@pytest.fixture(autouse=True)
def set_numpy_seed():
    np.random.seed(42)
```

### 4. 组合实战：三剑合璧

假设我们测试一个**根据当前时间和随机数生成唯一邀请码**的函数：

```python
import os, random, datetime, hashlib

def generate_invite_code(user_id):
    salt = os.getenv("INVITE_SALT", "default_salt")
    seed = random.randint(1000, 9999)
    timestamp = datetime.datetime.now().strftime("%Y%m%d")
    raw = f"{user_id}-{salt}-{seed}-{timestamp}"
    return hashlib.md5(raw.encode()).hexdigest()[:8]
```

**完整测试（隔离全部三个依赖）**：
```python
from freezegun import freeze_time
import pytest

@freeze_time("2025-06-01 12:00:00")
def test_generate_invite_code(monkeypatch, mocker):
    # 1. 模拟环境变量
    monkeypatch.setenv("INVITE_SALT", "test_salt")

    # 2. 模拟随机数（固定返回 1234）
    mocker.patch("my_module.random.randint", return_value=1234)

    # 3. 执行（时间已被 freezegun 冻结）
    code = generate_invite_code(1001)

    # 4. 预期：基于固定输入计算 (1001-test_salt-1234-20250601)
    assert code == "d3b07384"  # 预先算好的 MD5 前缀
```

### 5. 极易踩中的 3 个致命陷阱

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **`freezegun` 未覆盖 `time.time()` 导致部分依赖时间戳的库行为异常** | `freezegun` 默认只 patch `datetime`，某些 C 扩展库直接调用 `time.time()`。 | 使用 `freeze_time(..., tick=True)` 让时间流逝，或同时 Mock `time.time`：`mocker.patch('time.time', return_value=... )` |
| **固定种子 `random.seed(42)` 后，多个测试互相影响** | 种子是全局状态，测试 A 修改了随机序列位置，测试 B 基于种子拿到的值变了 | 在 `conftest.py` 中使用 `autouse` fixture，并在 **yield 后执行 `random.seed(None)`** 重置状态，或每个测试单独设置种子 |
| **`monkeypatch.setenv` 后，`os.getenv` 获取不到值** | 在测试函数内修改环境变量，但被测模块在 **import 阶段**就已经读取了环境变量（全局变量），Patch 发生得太晚 | **延迟加载（Lazy Loading）**：在被测函数内部调用 `os.getenv`，而非模块顶层赋值；或在测试中 **重新导入** 被测模块（`importlib.reload`） |

### 6. 终极决策矩阵

| 控制对象 | 简单场景（推荐） | 复杂场景（跨多个时间点） | 完全隔离方案（无需第三方） |
| :--- | :--- | :--- | :--- |
| **环境变量** | `monkeypatch.setenv` | `monkeypatch.setenv` (多个变量) | 直接 `os.environ` 并手动恢复（不推荐） |
| **系统时间** | `freezegun` 装饰器 | `freezegun` 上下文 + `.tick()` | 手动 `monkeypatch` 替换 `datetime.now`（极易出错） |
| **随机数** | `mocker.patch('random.randint', return_value=x)` | `random.seed(42)` + 精确序列控制 | 实现自己的 `Random` 包装类并用 `monkeypatch` 替换 |

## 四、外部依赖模拟策略

模拟外部依赖是单元测试的基石。它的核心目标是确保**你的业务逻辑在隔离环境下正确运行**，而不因网络超时、数据库宕机或文件权限问题导致测试失败。PyTest 生态有三层武器库：**内置 `monkeypatch`**、**`pytest-mock` 插件**以及**专用的文件系统模拟库 `pyfakefs`**。下面按依赖类型（网络、数据库、文件系统）分别给出模拟策略。

### 1. 模拟网络请求（HTTP API）

最常见的场景是调用第三方 REST API。目标是**不发出真实请求**，直接返回预设响应。

#### 方法一：使用 `pytest-mock`（推荐）

```python
import requests
import pytest

# 被测函数：调用外部API获取天气
def get_weather(city):
    resp = requests.get(f"https://api.weather.com/{city}")
    return resp.json()["temp"]

def test_get_weather(mocker):
    # 1. Patch 'requests.get' 在调用处
    mock_get = mocker.patch("my_module.requests.get")

    # 2. 构造模拟响应
    mock_response = mocker.Mock()
    mock_response.json.return_value = {"temp": 25}
    mock_get.return_value = mock_response

    # 3. 执行并断言
    temp = get_weather("London")
    assert temp == 25
    mock_get.assert_called_once_with("https://api.weather.com/London")
```

#### 方法二：使用 `monkeypatch`（更轻量）

如果只需要替换一个函数，`monkeypatch` 也足够。

```python
def test_get_weather_monkey(monkeypatch):
    def fake_get(*args, **kwargs):
        class MockResp:
            def json(self):
                return {"temp": 25}
        return MockResp()

    monkeypatch.setattr("my_module.requests.get", fake_get)
    assert get_weather("Paris") == 25
```

**进阶：模拟异常情况**

```python
def test_get_weather_network_error(mocker):
    mocker.patch("my_module.requests.get", side_effect=ConnectionError("timeout"))
    with pytest.raises(ConnectionError):
        get_weather("Berlin")
```

### 2. 模拟数据库依赖

数据库依赖通常分为两层：**DAO（数据访问对象）层**和**上层业务逻辑**。有两种主流策略：

#### 策略一：模拟DAO层接口（推荐，纯单元测试）

直接模拟数据库访问对象，让业务逻辑不依赖真实数据库。

```python
# dao.py
class UserDAO:
    def find_by_id(self, uid):
        # 真实SQL查询
        pass

# service.py
def get_user_name(uid, user_dao):
    user = user_dao.find_by_id(uid)
    return user.name if user else None

# test_service.py
def test_get_user_name(mocker):
    mock_dao = mocker.Mock(spec=UserDAO)
    mock_user = mocker.Mock()
    mock_user.name = "Alice"
    mock_dao.find_by_id.return_value = mock_user

    result = get_user_name(1, mock_dao)
    assert result == "Alice"
    mock_dao.find_by_id.assert_called_once_with(1)
```

#### 策略二：使用内存数据库（如SQLite）进行集成测试

如果逻辑包含复杂SQL（如多表联查），模拟DAO层可能工作量过大。此时可切换到真实数据库（但为内存模式）。

```python
import sqlite3
import pytest

@pytest.fixture
def db_conn():
    conn = sqlite3.connect(":memory:")
    conn.execute("CREATE TABLE users (id INT, name TEXT)")
    conn.execute("INSERT INTO users VALUES (1, 'Alice')")
    yield conn
    conn.close()

def test_find_user(db_conn):
    # 使用真实SQLite，但数据仅在内存中，速度快且隔离
    cursor = db_conn.execute("SELECT name FROM users WHERE id=1")
    assert cursor.fetchone()[0] == "Alice"
```

**注意**：如果生产使用 PostgreSQL，内存 SQLite 可能无法完全模拟某些数据库特性（如 JSON 字段、存储过程）。此时可以考虑 **testcontainers** 启动真实数据库容器。

### 3. 模拟文件系统操作

文件操作分为**文件读写**和**路径/目录检查**。有三种方案：

#### 方案一：`tmp_path` + `monkeypatch.chdir`（避免污染项目目录）

```python
def test_write_report(tmp_path, monkeypatch):
    # 将当前工作目录切换到临时目录
    monkeypatch.chdir(tmp_path)

    # 被测函数内部会写 report.txt 到当前目录
    generate_report()  # 假设它在当前目录创建 report.txt

    # 验证
    assert (tmp_path / "report.txt").exists()
    assert (tmp_path / "report.txt").read_text() == "some content"
```

#### 方案二：`monkeypatch` 替换 `os.path` 方法（避免真实文件操作）

```python
def test_config_loader(monkeypatch):
    # 让 os.path.exists 永远返回 True
    monkeypatch.setattr(os.path, "exists", lambda p: True)

    # 模拟 open 读取内容
    def fake_open(*args, **kwargs):
        class MockFile:
            def read(self):
                return '{"key": "value"}'
            def __enter__(self):
                return self
            def __exit__(self, *args):
                pass
        return MockFile()
    monkeypatch.setattr("builtins.open", fake_open)

    config = load_config()  # 内部会读文件
    assert config["key"] == "value"
```

#### 方案三：使用 `pyfakefs`（重度文件操作测试的最佳选择）

`pyfakefs` 是一个**伪造整个文件系统**的第三方库，让所有文件操作（`os`、`pathlib`、`open`）都在虚拟文件系统上执行，无需 `monkeypatch` 逐个方法替换。

```python
# 安装: pip install pyfakefs
from pyfakefs.fake_filesystem_unittest import TestCase

def test_file_operations(fs):
    # fs 是 pyfakefs 提供的 fixture（需在 conftest.py 中注册）
    fs.create_file("/data/config.json", contents='{"env":"test"}')

    result = load_config_from_path("/data/config.json")
    assert result["env"] == "test"

    # 断言文件是否存在
    assert fs.exists("/data/config.json")
```

### 4. 对比总结：何时用哪种工具？

| 依赖类型 | 轻量方案（快速、简单） | 重量方案（真实环境模拟） |
| :--- | :--- | :--- |
| **网络请求** | `mocker.patch("module.requests.get")` | `responses` 或 `httmock` 库（可注册多个URL模式） |
| **数据库** | Mock DAO 接口（使用 `mocker.Mock`） | `sqlite3 :memory:` 或 `testcontainers` 启动真实容器 |
| **文件系统** | `tmp_path` + `monkeypatch.chdir` | `pyfakefs`（伪造完整文件系统，无需实际IO） |

### 5. 常见陷阱与最佳实践

1. **补丁位置错误**：必须 patch **被测模块中引用**的位置，而非定义处。例如，被测模块 `myapp.service` 中 `import requests`，则应 patch `myapp.service.requests.get`，而非 `requests.get`。
2. **过度模拟**：只模拟**外部边界**（网络、数据库、文件），内部函数或工具类应尽量保留真实逻辑，以免测试变成“模拟测试”而非“业务测试”。
3. **异常场景覆盖**：除正常响应外，务必模拟超时、HTTP 5xx、空数据等异常，确保代码有鲁棒的容错逻辑。
4. **确保清理**：无论用哪种工具，测试结束后依赖状态必须恢复。`mocker` 和 `monkeypatch` 自动清理，`pyfakefs` 会在 fixture 结束时重置虚拟文件系统。
5. **集成测试与单元测试分离**：使用标记（如 `@pytest.mark.integration`）区分单元测试（模拟所有外部依赖）和集成测试（使用真实依赖），在CI中分别执行。

## ⚠️ 易错点与限制

| 易错点 | 原因 | 正确做法 |
| :--- | :--- | :--- |
| **补丁打在定义处而非使用处** | Python 在导入时把名字绑定到模块命名空间，patch 原始定义处不会影响已导入的引用 | Patch 被测模块中的引用位置：`myapp.service.requests.get`，而非 `requests.get` |
| **替换实例方法时 `TypeError`** | Python 自动传入 `self`，假函数签名不匹配 | 假函数签名与目标完全一致，或用 `*args, **kwargs` 通配 |
| **替换内置 `open` 污染其他测试** | 未使用自动恢复机制，或 patch 路径写错 | 用 `monkeypatch.setattr("builtins.open", fake_open)`，作用域限定在当前测试 |
| **`chdir` 后相对路径断言失败** | 硬编码 `./data.txt` 等相对路径 | 使用 `monkeypatch.chdir(tmp_path)`，让相对路径指向临时目录 |
| **`setenv` 后 `os.getenv` 取不到值** | 被测模块在 import 阶段已读取环境变量，Patch 发生太晚 | 延迟加载（函数内读 `os.getenv`），或 `importlib.reload` 重新导入模块 |
| **`freezegun` 未覆盖 `time.time()`** | 默认只 patch `datetime`，部分 C 扩展库直接调用 `time.time()` | `freeze_time(..., tick=True)`，或同时 `mocker.patch('time.time', ...)` |
| **固定种子导致测试互相影响** | 种子是全局状态，前一个测试改变了随机序列位置 | `autouse` fixture 中设置种子，并在 `yield` 后 `random.seed(None)` 重置 |
| **NumPy 随机数未固定** | `numpy.random` 有独立的生成器状态 | 单独设置 `np.random.seed(42)` |
| **内存 SQLite 与生产数据库差异** | 无法完全模拟 PostgreSQL 的 JSON 字段、存储过程等特性 | 复杂场景使用 `testcontainers` 启动真实数据库容器 |
| **过度模拟** | 把内部逻辑也替换掉，测试退化为“模拟测试” | 只模拟外部边界（网络、数据库、文件） |
| **依赖状态未恢复** | 手工修改 `os.environ` 等全局状态 | 依赖 `mocker`/`monkeypatch` 的自动清理；`pyfakefs` 在 fixture 结束时重置 |

`monkeypatch` 不检查签名，极易因签名不匹配导致 `TypeError`；`unittest.mock`/`pytest-mock` 默认更宽容，`spec` 参数可开启检查。

## ✅ 最佳实践

1. **优先安装 `pytest-mock`**：核心价值是自动清理 + 简洁语法 + 增强报错，能让 Mock 代码更简洁、更健壮。
2. **按职责选工具**：`monkeypatch` 擅长“存根（Stub）”——替换深层依赖、返回固定值、改环境变量；需要验证调用次数与参数时使用 `pytest-mock`/`unittest.mock`。两者可结合：`monkeypatch` 改环境，`mocker` 改复杂 API。
3. **始终指定 `spec`**：`mocker.Mock(spec=SomeClass)` 或 `autospec=True`，避免拼写错误导致测试通过但生产失败。
4. **只模拟外部边界**：网络、数据库、文件、时间、随机数、环境变量；内部函数与工具类保留真实逻辑。
5. **覆盖异常场景**：除正常响应外，模拟超时、HTTP 5xx、空数据等，验证容错逻辑。
6. **环境变量延迟读取**：在被测函数内部调用 `os.getenv`，而非模块顶层赋值。
7. **时间优先 `freezegun`**：需要断言时间差或连续 tick 时必选；仅固定静态时间戳可用 `monkeypatch`。
8. **随机数按需选择**：只关心特定返回值用 `mocker.patch`；需要完整序列用 `random.seed`，并在 fixture 结束时重置。
9. **文件操作用 `tmp_path`**：配合 `monkeypatch.chdir(tmp_path)` 隔离工作目录；重度文件测试用 `pyfakefs`。
10. **分离单元测试与集成测试**：用 `@pytest.mark.integration` 等标记区分，在 CI 中分别执行。
11. **依赖自动清理**：依赖 `mocker`/`monkeypatch` 的自动恢复，避免 Mock 污染与全局状态泄漏。

## 🔗 关联笔记
- [[_MOC-pytest]]
- [[Fixture依赖、作用域与内置Fixture]]
- [[断言、异常与警告]]
- [[测试组织与并行执行]]
