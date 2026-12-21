---
tags: [pytest, coverage, 质量门禁, CI, GitHub Actions]
category: 02-Backend/Python/Pytest
created: 2026-07-29
updated: 2026-11-03
status: 🟡 学习中
source: 覆盖率、质量门禁与CI.md
---
# 覆盖率、质量门禁与CI

## 📌 一句话总结
> `pytest-cov` 负责统计覆盖率并生成多格式报告，`exclude` 与 `fail_under` 决定“测什么、必须测到多少”，`diff-cover` 把门禁精确到每次变更，再配合 GitHub Actions / GitLab CI / Jenkins 模板，构成从本地开发到 CI/CD 的完整质量保障链路。

## 🧭 内容导航
- [一、pytest-cov 配置与报告](#一pytest-cov-配置与报告)
- [二、排除代码与覆盖率阈值](#二排除代码与覆盖率阈值)
- [三、增量覆盖率与质量门禁](#三增量覆盖率与质量门禁)
- [四、主流 CI 平台配置模板](#四主流-ci-平台配置模板)
- [⚠️ 易错点与限制](#-易错点与限制)
- [✅ 最佳实践](#-最佳实践)
- [🔗 关联笔记](#-关联笔记)

## 一、pytest-cov 配置与报告

### ⚙️ 核心配置：从测量到报告

`pytest-cov` 的配置主要通过命令行选项和配置文件两种方式进行。

#### 1. 命令行选项：最直接的控制方式

最基础的用法是 `--cov` 指定要测量的代码，`--cov-report` 指定报告格式。

**常用选项速查表：**

| 选项 | 说明 | 示例 |
| :--- | :--- | :--- |
| `--cov=SOURCE` | 指定要测量的源码路径或包名（可重复使用） | `--cov=src` 或 `--cov=mypackage` |
| `--cov` | 启用覆盖率测量，但不指定源码（将使用 `.coveragerc` 等配置文件中的设置） | `--cov` |
| `--cov-report=TYPE` | **指定报告格式**（可重复使用以生成多种报告） | `--cov-report=html` |
| `--cov-branch` | **启用分支覆盖率**（测量 if/else 等分支的覆盖情况） | `--cov-branch` |
| `--cov-fail-under=MIN` | 设定**覆盖率门禁**，低于设定百分比则测试失败 | `--cov-fail-under=90` |
| `--cov-append` | **追加**本次覆盖率数据到已有数据，而非覆盖 | `--cov-append` |
| `--cov-config=PATH` | 指定覆盖率配置文件路径 | `--cov-config=.coveragerc` |
| `--no-cov` | **禁用**覆盖率测量（调试时有用） | `--no-cov` |
| `--no-cov-on-fail` | 如果测试失败，**不生成**覆盖率报告 | `--no-cov-on-fail` |

> **注意**：当使用 `--cov=something` 指定了源码路径时，会覆盖配置文件中的 `source` 设置。

#### 2. 配置文件：精细控制的推荐方式

对于更精细的控制（如忽略特定文件、调整输出目录），推荐使用 `coverage.py` 的配置文件。`pytest-cov` 默认会读取 `.coveragerc` 文件，也支持 `pyproject.toml`、`setup.cfg` 或 `tox.ini`。

**`.coveragerc` 示例：**

```ini
[run]
# 指定要测量的源码目录
source = src
# 启用分支覆盖率
branch = True
# 忽略的目录或文件
omit =
    */tests/*
    */migrations/*
    */__pycache__/*

[report]
# 设置覆盖率门禁
fail_under = 90
# 设置覆盖率百分比精度
precision = 2
# 在报告中排除的文件
exclude_lines =
    pragma: no cover
    def __repr__
    raise NotImplementedError
    if __name__ == .__main__.:

[html]
# HTML 报告的输出目录
directory = htmlcov

[xml]
# XML 报告的输出文件
output = coverage.xml
```

### 📊 多模式报告生成

`pytest-cov` 真正的强大之处在于支持**在一次测试运行中生成多种格式的报告**。

#### 报告类型一览

| 报告格式 (`--cov-report`) | 说明 | 典型用途 | 默认输出位置 |
| :--- | :--- | :--- | :--- |
| `term` | 终端输出简洁的覆盖率表格 | 本地开发快速查看 | `stdout` |
| `term-missing` | 终端输出表格，并**列出未覆盖的行号** | **本地开发调试，快速定位未测试代码** | `stdout` |
| `term:skip-covered` | 终端输出时，**隐藏**100%覆盖的文件 | 精简终端输出，聚焦薄弱环节 | `stdout` |
| `html` | 生成带行号高亮的**交互式 HTML 报告** | **本地深度分析**，逐行查看覆盖情况 | `htmlcov/` 目录 |
| `xml` | 生成 Cobertura 兼容的 XML 报告 | **CI/CD 集成**（如 Jenkins, GitLab） | `coverage.xml` 文件 |
| `json` | 生成结构化的 JSON 报告 | 程序化处理或前端展示 | `coverage.json` 文件 |
| `lcov` | 生成 LCOV 格式报告 | 与 `genhtml` 等工具集成 | `coverage.lcov` 文件 |
| `annotate` | 为每个源文件生成带注释（`> ` 未覆盖，`! ` 已覆盖）的副本 | 简单的文本化分析 | 源文件同目录下生成 `.cover` 后缀文件 |
| `markdown` | 生成 Markdown 格式报告 | 在 GitHub 等平台的 PR 评论中展示 | 指定 `.md` 文件 |
| `markdown-append` | 以**追加**模式写入 Markdown 报告 | 在 CI 中合并多次运行的报告 | 指定 `.md` 文件 |

#### 实战示例：一次运行，多种报告

```bash
# 一次运行，同时生成 terminal, HTML, XML, JSON 和 Markdown 报告
pytest \
  --cov=src \
  --cov-branch \
  --cov-report=term-missing:skip-covered \
  --cov-report=html:reports/html \
  --cov-report=xml:reports/coverage.xml \
  --cov-report=json:reports/coverage.json \
  --cov-report=markdown:reports/coverage.md \
  tests/
```

这条命令会：
*   **终端** (`term-missing:skip-covered`)：显示包含缺失行号、并隐藏100%覆盖文件的表格。
*   **HTML** (`html:reports/html`)：将详细的 HTML 报告输出到 `reports/html` 目录。
*   **XML** (`xml:reports/coverage.xml`)、**JSON** (`json:reports/coverage.json`)、**Markdown** (`markdown:reports/coverage.md`)：分别生成用于 CI/CD、程序化处理和 PR 评论的报告。

> **关键点**：一旦使用了任何 `--cov-report` 选项，默认的 `term` 报告就不会自动生成。

### 🔧 高级配置：与其他插件协同

#### 1. 与 `pytest-xdist` 并行测试

`pytest-cov` 与 `pytest-xdist` 协同良好，支持并行测试和跨环境覆盖率合并。

*   **`load` 模式**：测试任务被分发到多个 worker，最终汇总所有 worker 的覆盖率。
    ```bash
    pytest --cov=src -n auto tests/
    ```
*   **`each` 模式**：每个 worker 都运行全部测试，适用于在不同 Python 环境或平台上运行，并合并覆盖率。
    ```bash
    pytest --cov=src --dist each --tx popen//python=python3.8 --tx popen//python=python3.9 tests/
    ```

#### 2. 与 `tox` 多环境测试

在 `tox` 中，默认每个环境都会擦除之前的覆盖率数据。为了合并多个 `tox` 环境的覆盖率，需要：

1.  **每个环境追加数据**：在 `tox.ini` 的每个测试环境命令中添加 `--cov-append`。
2.  **单独生成报告**：创建一个专门的 `report` 环境，不运行测试，只用来合并并生成最终报告。

**`tox.ini` 简化示例：**
```ini
[testenv]
# 在 py3.8 和 py3.9 环境中，都追加覆盖率数据
commands =
    pytest --cov=src --cov-append {posargs}

[testenv:report]
# 这个环境不运行测试，只生成最终报告
skip_install = true
deps = pytest-cov
commands =
    pytest --cov=src --cov-report=html --cov-report=xml
```

## 二、排除代码与覆盖率阈值

> 排除（Exclude）决定“测什么”，阈值（Threshold）决定“必须测到多少”。两者配合，才能生成可信且可执行的覆盖率报告。

### 1. 排除代码：让报告聚焦于“真正需要测试的代码”

覆盖率报告的价值在于**揭露风险**，而非惩罚框架代码或迁移脚本。排除策略分为**静态配置（基于文件/行号）**和**动态标记（基于代码注释）**两种。

#### 策略一：`.coveragerc` / `pyproject.toml` 静态排除（推荐）

在配置文件中通过 `omit` 和 `exclude_lines` 精准剔除无需测量的部分。

```toml
# pyproject.toml (推荐)
[tool.coverage.run]
# 1. 排除整个目录或文件（omit）
omit = [
    "*/tests/*",               # 排除测试文件自身
    "*/migrations/*",          # Django/ORM迁移脚本
    "*/__pycache__/*",         # 缓存
    "*/setup.py",              # 安装脚本
    "src/legacy/deprecated.py",# 废弃模块（计划删除）
]

# 2. 排除特定代码行（不计算在覆盖率内）
[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",        # 手动标记
    "if __name__ == .__main__.:", # 命令行入口
    "raise NotImplementedError", # 占位符
    "if TYPE_CHECKING:",        # 类型检查（运行时无影响）
    "@abstractmethod",          # 抽象方法（由子类实现）
]
```

**`pragma: no cover` 的精准用法**：
在代码中显式标记不需要测试的行，适合“防御性代码”或“极难触发的错误分支”。

```python
def safe_divide(a, b):
    if b == 0:
        return None  # pragma: no cover  # 明确标记不可达或无需测试
    return a / b
```

> **关键原则**：`pragma: no cover` 应视为“特殊情况”，而非逃避测试的捷径。在 Code Review 中应审查其必要性。

#### 策略二：`pytest-cov` 命令行临时排除

适合在调试或特定场景下快速调整，不修改配置文件。

```bash
# 忽略整个目录
pytest --cov=src --cov-omit="src/legacy/*"

# 忽略多个路径
pytest --cov=src --cov-omit="src/migrations/*,src/deprecated/*"
```

### 2. 覆盖率阈值设定：CI 门禁的核心指标

阈值是质量门禁的数值化体现。`pytest-cov` 支持**总体阈值**和**单文件阈值**，并可在 CI 中强制阻断合并。

#### 基础用法：全局阈值（`--cov-fail-under`）

```bash
# 总体覆盖率低于 85% 则测试失败（CI阻断）
pytest --cov=src --cov-fail-under=85
```

#### 进阶用法：`.coveragerc` 中设定细粒度阈值

```toml
# pyproject.toml
[tool.coverage.report]
# 全局门禁
fail_under = 85

# 按文件/模块设定不同阈值（覆盖全局）
[tool.coverage.report.optional_headers]
"src/core/*" = 95   # 核心模块要求更高
"src/ui/*" = 70     # UI层可适当放宽
```

#### 组合策略：`--cov-fail-under` + `--cov-report=term-missing`

在 CI 中，既要有门禁，又要提供可操作的缺失行列表，帮助开发者快速定位未覆盖代码。

```bash
# 设置80%门禁，并显示缺失行号（便于修复）
pytest --cov=src --cov-fail-under=80 --cov-report=term-missing
```

### 3. 阈值衰减策略（给遗留项目的缓刑期）

对于缺乏测试的遗留项目，**一次性要求 90% 覆盖率**会直接导致 CI 全线飘红，团队必然抵触。应使用**“渐进式提升”**策略。

#### 策略：利用 `fail_under` 的分阶段推进

| 阶段 | 目标阈值 | 时间窗口 | 执行策略 |
| :--- | :--- | :--- | :--- |
| **阶段1（探索期）** | 50% | 1个月 | 仅作为警告（不阻断），先建立基线 |
| **阶段2（提升期）** | 65% | 第2个月 | 设为门禁（阻断），但允许特定模块 `# pragma: no cover` 临时豁免 |
| **阶段3（巩固期）** | 80% | 第3个月 | 强制门禁，取消大部分豁免，仅保留 `if __name__ == "__main__"` 等标准排除 |
| **阶段4（卓越期）** | 90% | 半年后 | 逐步推进至行业标杆水平 |

**配置示例（阶段2）**：
```toml
[tool.coverage.report]
fail_under = 65
# 允许一定数量的未覆盖行（不计入门禁）
exclude_lines = [
    "if __name__ == .__main__.:",
    "pragma: no cover",
]
```

### 4. 诊断与验证命令

在设定阈值之前，先全面了解当前项目覆盖率状况，避免盲目设定。

```bash
# 1. 查看详细的单文件覆盖率（含未覆盖行号）
pytest --cov=src --cov-report=term-missing

# 2. 生成HTML报告，点击查看每个文件的详细覆盖情况
pytest --cov=src --cov-report=html
# 然后在浏览器中打开 htmlcov/index.html

# 3. 检查当前覆盖率是否满足门禁（不生成完整报告，快速反馈）
pytest --cov=src --cov-fail-under=70 --cov-report=term
```

### 5. 终极实践模板

假设我们有一个 Django 项目，目录结构如下：
```text
myproject/
├── manage.py
├── myapp/
│   ├── models.py
│   ├── views.py
│   └── admin.py
├── tests/
└── scripts/  # 运维脚本，无需测试
```

**`pyproject.toml` 完整配置（可直接复制）**：
```toml
[tool.coverage.run]
source = ["myapp"]  # 只测量 myapp 包
omit = [
    "*/tests/*",
    "*/migrations/*",
    "*/__pycache__/*",
    "*/admin.py",      # Django Admin 通常无需测试
]

[tool.coverage.report]
fail_under = 85
precision = 2
exclude_lines = [
    "pragma: no cover",
    "if __name__ == .__main__.:",
    "raise NotImplementedError",
    "if TYPE_CHECKING:",
]

[tool.pytest.ini_options]
addopts = [
    "--cov=myapp",
    "--cov-report=term-missing",
    "--cov-report=html:reports/html",
    "--cov-report=xml:reports/coverage.xml",
]
```

**CI 命令（GitHub Actions 示例）**：
```yaml
- name: Run tests with coverage
  run: |
    pytest --cov-fail-under=85
```

## 三、增量覆盖率与质量门禁

> 单纯的全局覆盖率门禁（如 `--cov-fail-under=80`）存在一个明显的漏洞：**一个 PR 即便新增了大量未经测试的代码，只要整体覆盖率未跌破阈值，就能“蒙混过关”**。更有效的策略是引入**增量覆盖率（Incremental Coverage）** 作为质量门禁，它专注于检查**本次变更（Pull Request）所新增或修改的代码行**是否被测试覆盖。

### 核心工具：`diff-cover`

`diff-cover` 是为此而生的专用工具，它将覆盖率报告（如 `pytest-cov` 生成的 XML 报告）与 `git diff` 的输出进行比对。

**工作流程**：
1.  **运行测试并生成报告**：在 CI 中执行 `pytest --cov --cov-report=xml`，生成 `coverage.xml` 文件。
2.  **运行 `diff-cover`**：执行 `diff-cover` 命令，它会分析本次 PR 相对于目标分支（如 `main`）的代码变更，并检查这些变更行的测试覆盖率。

### 实施策略：双层质量门禁

建议建立“**全局+增量**”的双层门禁体系，两者结合能更有效地保障代码质量。

#### 门禁一：全局覆盖率门禁

这是一个基础防线，确保项目整体覆盖率不会随着时间推移而持续下降。可通过在 `pyproject.toml` 中配置 `fail_under` 实现。

```toml
# pyproject.toml
[tool.coverage.report]
fail_under = 80  # 全局门禁，例如80%
```

#### 门禁二：增量覆盖率门禁（推荐）

这是更严格的、针对变更代码的质量标准。建议对新增或修改的代码行设置**更高的覆盖率目标（如 90%）**，强制开发者为自己的每一行变更负责。

在 CI 的 PR 流水线中，可使用 `diff-cover` 实现此门禁：

```bash
# 在CI脚本中，假设已生成 coverage.xml
diff-cover coverage.xml \
    --compare-branch=origin/main \
    --fail-under=90
```

### CI/CD 流水线集成示例 (GitHub Actions)

以下是一个在 GitHub Actions 中实现“全局 80% + 增量 90%”双层门禁的流水线示例。

```yaml
# .github/workflows/ci.yml
name: CI

on: [pull_request, push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # 关键：需要获取完整git历史以供diff-cover分析

      - name: Run tests with coverage
        run: |
          pytest --cov --cov-report=xml -v

      - name: Check overall coverage (≥ 80%)
        run: |
          # 从覆盖率报告中提取并检查整体覆盖率
          coverage report --fail-under=80

      - name: Check diff coverage (new/changed lines ≥ 90%)
        if: github.event_name == 'pull_request'  # 仅在PR时执行
        run: |
          pip install diff-cover
          diff-cover coverage.xml \
            --compare-branch=origin/${{ github.base_ref }} \
            --fail-under=90
```

### 高级策略：分层门禁体系

除了整体和增量门禁，还可以根据代码的重要程度实施更细致的分层策略。

*   **关键路径（Critical Paths）**：对核心业务逻辑、安全相关模块等，可设定**更高的覆盖率目标（如 95%）**，并在 CI 中强制执行。
*   **风险豁免（Risk-based Exceptions）**：允许为特定文件或代码块（如自动生成代码、已弃用的功能）设置豁免，并明确记录理由和过期时间。

> **增量覆盖率门禁是全局覆盖率门禁的必要补充**。它精准地聚焦于每次代码变更，将测试覆盖率的责任落实到每一次提交，是实施高效质量门禁的关键策略。

## 四、主流 CI 平台配置模板

### 1. GitHub Actions（最常用）

以下是一个完整的工作流，支持分片并行、覆盖率门禁和报告上传。

```yaml
# .github/workflows/pytest.yml
name: PyTest CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        # 分片：将测试分成 3 个并行组
        shard: [1, 2, 3]

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # 供 diff-cover 使用

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e .[test]  # 安装项目及测试依赖（pytest, pytest-cov, pytest-xdist等）

      - name: Run tests with coverage (shard ${{ matrix.shard }})
        env:
          PYTEST_ADDOPTS: "-v --tb=short"
        run: |
          # 使用 pytest-split 或自定义分片脚本，此处用 --shard 参数（需安装 pytest-shard）
          pytest --cov=src --cov-report=xml --cov-report=html \
                 --shard=${{ matrix.shard }}/${{ strategy.job-total }} \
                 tests/

      - name: Upload coverage reports (HTML) as artifact
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report-${{ matrix.shard }}
          path: htmlcov/

      - name: Upload XML coverage for merging (if needed)
        uses: actions/upload-artifact@v4
        with:
          name: coverage-xml-${{ matrix.shard }}
          path: coverage.xml

  # 可选：合并覆盖率报告并检查总体门禁
  coverage-check:
    needs: test
    runs-on: ubuntu-latest
    if: always()
    steps:
      - uses: actions/checkout@v4
      - name: Download all coverage XML files
        uses: actions/download-artifact@v4
        with:
          path: coverage-artifacts
      - name: Merge coverage and check threshold
        run: |
          pip install coverage diff-cover
          coverage combine coverage-artifacts/**/coverage.xml
          coverage report --fail-under=80
          # 检查增量覆盖率（针对PR）
          if [ "${{ github.event_name }}" == "pull_request" ]; then
            diff-cover coverage.xml --compare-branch=origin/${{ github.base_ref }} --fail-under=90
          fi
```

**要点**：
- 使用分片（`--shard`）加速大型套件。
- 覆盖率文件作为 artifacts 保存，便于下载查看。
- 合并覆盖率（`coverage combine`）实现整体门禁。
- 在 PR 中启用增量覆盖率检查。

### 2. GitLab CI（`.gitlab-ci.yml`）

GitLab CI 内置了 coverage 解析功能，可自动在 MR 中显示覆盖率变化。

```yaml
# .gitlab-ci.yml
image: python:3.11

variables:
  PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"
  COVERAGE_REPORT: "coverage.xml"

cache:
  paths:
    - .cache/pip
    - .pytest_cache/

stages:
  - test
  - coverage

before_script:
  - python -m pip install --upgrade pip
  - pip install -e .[test]

# 使用并行测试矩阵（GitLab CI 13.3+）
.test:
  stage: test
  script:
    - pytest --cov=src --cov-report=xml --cov-report=html --shard=$CI_NODE_INDEX/$CI_NODE_TOTAL tests/
  coverage: '/^TOTAL.*\s+(\d+%)$/'
  artifacts:
    paths:
      - htmlcov/
      - coverage.xml
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
    expire_in: 7 days

test:shard1:
  extends: .test
  parallel: 3  # 自动分片为3个并行job

# 合并覆盖率报告（可选）
coverage-merge:
  stage: coverage
  needs: ["test:shard1", "test:shard2", "test:shard3"]
  script:
    - pip install coverage
    - coverage combine coverage-*/coverage.xml
    - coverage report --fail-under=80
  coverage: '/^TOTAL.*\s+(\d+%)$/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: combined-coverage.xml
```

**要点**：
- 使用 `parallel: 3` 自动分片，`CI_NODE_INDEX` 和 `CI_NODE_TOTAL` 环境变量可用。
- 内置 coverage 报告集成，MR 中会显示覆盖率变化。
- 使用 `needs` 显式指定依赖，减少等待时间。

### 3. Jenkins（Declarative Pipeline）

Jenkins 是传统的 CI 工具，通常与 `pytest` + `coverage` + `HTML Publisher` 插件集成。

```groovy
// Jenkinsfile (Declarative Pipeline)
pipeline {
    agent any

    environment {
        PYTHONPATH = "${env.WORKSPACE}"
        PYTEST_ADDOPTS = "-v --tb=short"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup') {
            steps {
                sh '''
                    python -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -e .[test]
                '''
            }
        }

        stage('Test') {
            parallel {
                stage('Shard 1') {
                    steps {
                        sh '''
                            . venv/bin/activate
                            pytest --cov=src --cov-report=xml --cov-report=html \
                                   --shard=1/3 tests/
                        '''
                    }
                    post {
                        always {
                            // 存档 XML 报告供后续合并
                            stash name: 'coverage-shard1', includes: 'coverage.xml,htmlcov/'
                        }
                    }
                }
                stage('Shard 2') {
                    steps {
                        sh '''
                            . venv/bin/activate
                            pytest --cov=src --cov-report=xml --cov-report=html \
                                   --shard=2/3 tests/
                        '''
                    }
                    post {
                        always {
                            stash name: 'coverage-shard2', includes: 'coverage.xml,htmlcov/'
                        }
                    }
                }
                stage('Shard 3') {
                    steps {
                        sh '''
                            . venv/bin/activate
                            pytest --cov=src --cov-report=xml --cov-report=html \
                                   --shard=3/3 tests/
                        '''
                    }
                    post {
                        always {
                            stash name: 'coverage-shard3', includes: 'coverage.xml,htmlcov/'
                        }
                    }
                }
            }
        }

        stage('Merge Coverage & Check') {
            steps {
                sh '''
                    . venv/bin/activate
                    # 从 stash 中取回所有覆盖率文件
                    coverage combine coverage-shard*/coverage.xml
                    coverage report --fail-under=80
                    # 生成合并的 HTML 报告
                    coverage html -d merged_htmlcov
                '''
            }
            post {
                always {
                    // 发布 HTML 报告到 Jenkins
                    publishHTML (target: [
                        reportDir: 'merged_htmlcov',
                        reportFiles: 'index.html',
                        reportName: 'Coverage Report'
                    ])
                }
            }
        }
    }

    post {
        failure {
            // 可选：发送通知等
            echo 'Tests failed!'
        }
    }
}
```

**要点**：
- 使用 `parallel` 块并行执行分片。
- 使用 `stash` / `unstash` 传递产物。
- 利用 `publishHTML` 插件展示覆盖率报告。
- 结合 `coverage combine` 合并数据。

## ⚠️ 易错点与限制

### 覆盖率统计类

| 陷阱现象 | 根本原因 | 解决方案 |
| :--- | :--- | :--- |
| **覆盖率显示为 0%，即使有测试** | `--cov` 指向的路径与源码导入路径不一致（如 `--cov=src` 但导入为 `mypkg`） | 检查导入路径：在测试中 `print(mypkg.__file__)` 确认真实路径，或使用 `--cov=mypkg` 按包名测量 |
| **`omit` 误排除了核心代码** | 写成了 `omit = ["*/tests/*"]`，但测试代码在 `src/tests/` 下，导致 `src/` 也被排除 | 优先使用 **`source`** 指定要测量的目录，`omit` 只排除明确不需要的部分 |
| **`exclude_lines` 正则写错，导致预期行未排除** | 例如 `exclude_lines = ["if TYPE_CHECKING:"]` 需要严格匹配空格；源码中可能因格式化（如 `if TYPE_CHECKING:  # noqa`）而不匹配 | 使用更宽松的正则：`exclude_lines = ["if\\s+TYPE_CHECKING:"]`，并添加 `[report]` 下的 `ignore_errors = True` 来忽略配置错误 |

### 报告生成类

- **默认 `term` 报告消失**：一旦使用了任何 `--cov-report` 选项，默认的 `term` 报告就不会自动生成。
- **`--cov=something` 覆盖 `source`**：命令行指定的源码路径会覆盖配置文件中的 `source` 设置。
- **测试失败仍生成报告**：默认会生成；若需失败时跳过，使用 `--no-cov-on-fail`。

### CI 门禁类

*   **陷阱：CI 中增量覆盖率检查失败**：`diff-cover` 需要完整的 git 历史才能正确比较分支差异。确保 CI 的 `checkout` 操作设置了 `fetch-depth: 0`。
*   **陷阱：整体覆盖率门禁阻碍了重构**：对遗留项目，可先用现有覆盖率作为基准，**逐步提高阈值**，避免一开始就设置过高的目标导致 CI 频繁失败。
*   **陷阱：一次性要求高覆盖率**：遗留项目直接要求 90% 会导致 CI 全线飘红、团队抵触，应使用阈值衰减策略分阶段推进。
*   **`pragma: no cover` 被滥用**：它应视为“特殊情况”，而非逃避测试的捷径，Code Review 中应审查其必要性。
*   **`tox` 环境数据被擦除**：默认每个环境都会擦除之前的覆盖率数据，需为每个环境添加 `--cov-append`，并单独设置 `report` 环境合并出报告。
*   **分片能力依赖插件**：示例中的 `--shard` 需安装 `pytest-shard`（或使用 `pytest-split` / 自定义分片脚本）；并行执行也可用 `pytest-xdist` 的 `--dist`。
*   **GitLab 并行分片命名**：`parallel: 3` 会自动生成 `test:shard1`、`test:shard2`、`test:shard3` 等 job，`needs` 中需按实际生成的名称引用。

## ✅ 最佳实践

### 本地开发与报告

1.  **本地开发**：使用 `pytest --cov=src --cov-report=term-missing` 快速查看未覆盖行号。
2.  **深度分析**：在 CI 中生成 `html` 报告，作为构建产物存档，供团队详细查看。
3.  **配置优先**：对于复杂的忽略规则或输出路径，优先使用 `.coveragerc` 或 `pyproject.toml` 进行配置，保持命令行简洁。
4.  **分支覆盖**：使用 `--cov-branch` 或配置 `branch = True` 来获取更严格的分支覆盖率。
5.  **一次运行多种报告**：用多个 `--cov-report` 同时产出 `term-missing`、`html`、`xml`、`json`、`markdown`，分别服务本地调试、归档、CI 集成、程序化处理与 PR 评论。

### 门禁设计

1.  **CI/CD 门禁**：设置覆盖率门禁，如 `pytest --cov=src --cov-fail-under=80 --cov-report=xml`。当覆盖率不足时，测试失败，阻止合并。
2.  **双层门禁**：全局门禁（如 80%）防止整体下滑，增量门禁（如 90%）强制为每次变更负责。
3.  **分层门禁**：关键路径（核心业务、安全模块）可设 95% 并强制执行；自动生成代码、已弃用功能等可设风险豁免，但须记录理由与过期时间。
4.  **阈值衰减**：遗留项目按 50% → 65% → 80% → 90% 分阶段推进，先建立基线再逐步阻断。
5.  **报告即反馈**：将 `diff-cover` 生成的 Markdown 报告作为 PR 评论发布，让审查者直观了解变更代码的测试覆盖情况。
6.  **排除要克制**：用 `source` 明确测量范围，`omit` 只排除明确不需要的部分；`pragma: no cover` 需经审查。

### CI 工程化

| 实践 | 说明 |
| :--- | :--- |
| **缓存依赖** | 缓存 `pip` 和 `pytest` 缓存目录，加速重复构建。 |
| **并行分片** | 按测试数量或历史耗时动态分片，使用 `pytest-shard` 或 `pytest-xdist` 的 `--dist`。 |
| **覆盖率门禁** | 设置全局 `fail_under` 和增量门禁，防止质量下滑。 |
| **报告归档** | 将 HTML 报告作为构建产物，便于团队查看。 |
| **失败快速反馈** | 使用 `--maxfail=2` 或 `-x` 及早停止，节省 CI 资源。 |
| **环境隔离** | 确保 CI 使用与本地一致的 Python 版本和依赖（锁文件）。 |

## 🔗 关联笔记
- [[_MOC-pytest]]
- [[测试组织与并行执行]]
- [[自动发现、命令行与执行顺序]]
- [[断言、异常与警告]]
