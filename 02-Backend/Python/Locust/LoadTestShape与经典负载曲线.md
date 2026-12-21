---
tags: [locust, LoadTestShape, 负载曲线, tick]
category: 02-Backend/Python/Locust
created: 2026-07-30
updated: 2026-11-03
status: 🟡 学习中
source: LoadTestShape与经典负载曲线.md
---
# LoadTestShape与经典负载曲线

## 📌 一句话总结
> 继承 `LoadTestShape` 并重写 `tick()`，即可用代码动态控制并发用户数与启动速率，实现阶梯、波浪、脉冲、日周期及组合式负载曲线，且仅在 `--headless` 模式下生效。

## 🧭 内容导航
- [一、LoadTestShape 基类与 tick() 核心机制](#一loadtestshape-基类与-tick-核心机制)
- [二、阶梯式负载（Step Load）](#二阶梯式负载step-load)
- [三、波浪式负载（Wave Load）](#三波浪式负载wave-load)
- [四、脉冲式负载（Pulse/Spike Load）](#四脉冲式负载pulsespike-load)
- [五、组合高级模式（阶梯 + 波浪 / 日周期 + 整点脉冲）](#五组合高级模式阶梯--波浪--日周期--整点脉冲)
- [六、高级技巧：平滑过渡、外部数据源与分布式](#六高级技巧平滑过渡外部数据源与分布式)
- [七、执行与调试](#七执行与调试)
- [八、验证与调试技巧](#八验证与调试技巧)
- [九、结合 Prometheus 实时观测形状](#九结合-prometheus-实时观测形状)
- [十、常见问题与调优](#十常见问题与调优)
- [十一、选型建议](#十一选型建议)
- [⚠️ 易错点与限制](#️-易错点与限制)
- [✅ 最佳实践](#-最佳实践)
- [🔗 关联笔记](#-关联笔记)

---

## 一、LoadTestShape 基类与 tick() 核心机制

在 Locust 中，**负载形状（Load Shape）** 是模拟真实生产流量时间模式的关键机制。通过继承 `LoadTestShape` 并重写 `tick()` 方法，可以**动态控制并发用户数（user count）和启动速率（spawn rate）**，实现阶梯加压、脉冲流量、日周期曲线、秒杀突发等复杂场景。

### 1.1 核心概念

- **`LoadTestShape`** 位于 `locust` 模块，是一个抽象基类。
- **`tick()`** 是唯一需要重写的方法，**每秒被 Locust 调用一次**（在 headless 模式下更精确）。
- **返回值**：`tuple[int, int] | None`
  - `(user_count, spawn_rate)`：期望的目标用户数和每秒启动速率。
  - `None`：表示停止测试（相当于 `--run-time` 结束）。
- **调用时机**：仅在 **`--headless`** 模式下生效（Web UI 模式下形状控制无效，因为用户数由手动输入控制）。
- **与分布式兼容**：Master 节点运行形状逻辑，Worker 节点被动执行。

### 1.2 `tick()` 方法签名与上下文

```python
from locust import LoadTestShape

class MyShape(LoadTestShape):
    def tick(self) -> tuple[int, int] | None:
        """
        :return: (user_count, spawn_rate)
                 user_count: 期望达到的并发用户总数
                 spawn_rate: 每秒启动的用户数（达到目标后自动降为维持）
                 返回 None 则优雅停止测试
        """
        # 获取当前运行时间（秒）
        run_time = self.get_run_time()
        # 可访问 self.runner 获取当前状态（仅在非分布式模式或 Master 上有效）
        # current_users = self.runner.user_count if self.runner else 0

        # 自定义逻辑 ...
        return 100, 10
```

**关键属性**：

- `self.get_run_time()` → 从测试开始到现在的秒数（浮点数）。
- `self.runner` → 指向 `LocalRunner` 或 `MasterRunner`，可获取 `user_count`、`stats` 等信息（但在分布式 Worker 上为 `None`，建议仅在 Master 上使用）。

---

## 二、阶梯式负载（Step Load）

**适用场景**：容量测试、拐点探测、自动扩缩容阈值验证、容量探测。
**设计逻辑**：每一阶段维持固定用户数（`hold_time`），在阶段切换时使用平滑爬坡（`ramp_time`），避免瞬断式冲击导致系统误判。

### 2.1 基础版：按阶段递增

```python
class StepLoadShape(LoadTestShape):
    step_time = 60          # 每阶段持续60秒
    step_users = 50         # 每阶段增加50用户
    max_users = 500         # 最大用户数
    spawn_rate = 10         # 启动速率

    def tick(self):
        run_time = self.get_run_time()
        # 计算当前阶段序号
        current_step = int(run_time // self.step_time) + 1
        user_count = min(current_step * self.step_users, self.max_users)
        if user_count >= self.max_users and run_time > self.step_time * (self.max_users // self.step_users + 1):
            # 达到最大后维持一段时间，然后停止
            return None
        return user_count, self.spawn_rate
```

### 2.2 完整版：带爬坡过渡与动态 spawn_rate

```python
# step_load_shape.py
from locust import LoadTestShape
import math

class StepLoadShape(LoadTestShape):
    """
    阶梯式负载配置
    - 初始用户: 10
    - 每阶梯增加: 50
    - 阶梯保持时间: 120 秒
    - 爬坡过渡时间: 30 秒
    - 最大用户: 1000
    """
    initial_users = 10
    step_size = 50
    hold_time = 120      # 每阶段稳定运行时间（秒）
    ramp_time = 30       # 爬坡过渡时间（秒）
    max_users = 1000

    def tick(self):
        run_time = self.get_run_time()

        # 计算当前所处的阶梯阶段（每阶段 = hold + ramp）
        phase_duration = self.hold_time + self.ramp_time
        phase_index = int(run_time // phase_duration)

        # 目标用户数（阶梯增长）
        target_users = self.initial_users + phase_index * self.step_size
        target_users = min(target_users, self.max_users)

        # 计算在阶段内的偏移时间
        phase_elapsed = run_time % phase_duration

        # 爬坡逻辑：在 ramp_time 内线性增长，其他时间保持平稳
        if phase_elapsed < self.ramp_time:
            # 爬坡期：从上一阶梯值爬升到当前目标
            previous_users = self.initial_users + (phase_index - 1) * self.step_size
            if previous_users < 0:
                previous_users = self.initial_users
            progress = phase_elapsed / self.ramp_time
            current_target = int(previous_users + (target_users - previous_users) * progress)
        else:
            # 平稳期：维持目标
            current_target = target_users

        # 如果达到最大用户且已经完成最后一个爬坡，维持一段时间后停止
        if target_users >= self.max_users and phase_elapsed > self.hold_time:
            return None  # 测试结束

        # 动态调整 spawn_rate：确保在 ramp_time 内完成爬升
        spawn_rate = max(5, self.step_size / self.ramp_time * 1.2)  # 略微超前调度

        return current_target, spawn_rate
```

**执行命令**：

```bash
locust -f step_load_shape.py --headless --host=https://api.example.com
# 若文件中还有普通 HttpUser，需指定形状类（-S 参数）
locust -f step_load_shape.py --headless -S StepLoadShape
```

**观察重点**：在 Grafana 中将 RPS/响应时间与阶梯叠加，当响应时间突增或错误率飙升时，对应的用户数即为系统瓶颈拐点。

---

## 三、波浪式负载（Wave Load）

**适用场景**：线上真实业务日周期波动（早晚高峰）、定时任务触发、物联网设备周期性上报。
**设计逻辑**：使用正弦函数（或余弦）平滑变化，支持叠加多频率谐波模拟复杂曲线。

### 3.1 基础正弦波

```python
import math

class WaveShape(LoadTestShape):
    base_users = 100
    amplitude = 200
    period = 300           # 周期秒数（5分钟）

    def tick(self):
        run_time = self.get_run_time()
        # 正弦波：base + amplitude * sin(2π * t / period)
        user_count = self.base_users + self.amplitude * math.sin(2 * math.pi * run_time / self.period)
        user_count = max(10, int(user_count))
        spawn_rate = 20
        return user_count, spawn_rate
```

### 3.2 复合波浪：基载 + 主周期波 + 次周期扰动

```python
# wave_load_shape.py
from locust import LoadTestShape
import math

class MultiWaveShape(LoadTestShape):
    """
    复合波浪曲线: 基载 + 主周期波 + 次周期扰动
    """
    base_users = 200          # 基础用户数（谷值）
    primary_amplitude = 300   # 主波振幅（峰值 = base + amp = 500）
    primary_period = 600      # 主波周期（秒），例如 10 分钟
    secondary_amplitude = 50  # 次波振幅（模拟突发小波动）
    secondary_period = 90     # 次波周期（秒），例如 1.5 分钟
    spawn_rate_limit = 50     # 最大启动速率限制

    def tick(self):
        t = self.get_run_time()

        # 主波：低频大波动
        primary_wave = self.primary_amplitude * math.sin(2 * math.pi * t / self.primary_period)

        # 次波：高频小波动（叠加余弦制造不对称）
        secondary_wave = self.secondary_amplitude * math.cos(2 * math.pi * t / self.secondary_period + 0.5)

        # 计算目标用户数（确保不低于 10）
        target_users = self.base_users + primary_wave + secondary_wave
        target_users = max(10, int(target_users))

        # 自适应 spawn_rate：根据变化率动态调整
        # 导数近似: (target - current) / 某个时间常数
        # 这里简化，使用与变化幅度成正比的速率
        rate = abs(self.primary_amplitude * 2 * math.pi / self.primary_period) + 5
        spawn_rate = min(self.spawn_rate_limit, max(10, int(rate * 1.5)))

        return target_users, spawn_rate
```

### 3.3 非对称日周期波浪

```python
# 如果需要模拟“午休下降 + 晚间高峰”的非对称日曲线，可扩展为分段周期函数
class DiurnalWaveShape(LoadTestShape):
    """
    非对称日周期：早高峰爬升快，晚高峰下降慢，午间小憩。
    """
    def tick(self):
        t = self.get_run_time() % 86400  # 24 小时周期

        # 定义关键时间点（秒）与权重系数
        schedule = [
            (0, 0.2),      # 00:00 低点
            (28800, 0.8),  # 08:00 早高峰
            (43200, 0.5),  # 12:00 午间回落
            (64800, 1.0),  # 18:00 晚高峰
            (79200, 0.6),  # 22:00 开始下降
            (86400, 0.2)   # 24:00 回到低点
        ]

        # 线性插值计算当前权重
        for i in range(len(schedule) - 1):
            t_start, w_start = schedule[i]
            t_end, w_end = schedule[i + 1]
            if t_start <= t < t_end:
                progress = (t - t_start) / (t_end - t_start)
                weight = w_start + (w_end - w_start) * progress
                break
        else:
            weight = schedule[-1][1]

        max_users = 3000
        target_users = int(max_users * weight)
        spawn_rate = max(5, abs(target_users - (self.runner.user_count if self.runner else 0)) / 10)

        return target_users, spawn_rate
```

> 日周期也可使用时间戳插值，支持任意分段线性曲线。

**执行命令**：

```bash
# 运行复合波浪
locust -f wave_load_shape.py --headless -S MultiWaveShape -t 30m  # 运行30分钟观察周期
# 输出CSV便于画图对比
locust -f wave_load_shape.py --headless -S MultiWaveShape --csv=wave_result
```

**调优建议**：若波浪频率过快导致启动速率跟不上，可增大 `spawn_rate_limit` 或降低周期频率。

---

## 四、脉冲式负载（Pulse/Spike Load）

**适用场景**：电商秒杀、抢票、限时活动、DDOS 攻击模拟（安全测试）。
**设计逻辑**：快速爬升至峰值，维持极短时间，然后迅速回落，形成“方波”或“尖峰”。

### 4.1 分段式突发秒杀

```python
class SpikeShape(LoadTestShape):
    def tick(self):
        t = self.get_run_time()
        if t < 60:               # 前60秒预热，100用户
            return 100, 10
        elif t < 120:            # 60~120秒爬升到10000
            progress = (t - 60) / 60
            return int(100 + 9900 * progress), 500
        elif t < 180:            # 120~180秒维持10000
            return 10000, 0
        elif t < 240:            # 180~240秒快速下降
            progress = (t - 180) / 60
            return int(10000 - 9900 * progress), 500
        else:
            return None          # 结束
```

### 4.2 标准方波脉冲

```python
# spike_load_shape.py
from locust import LoadTestShape

class SquarePulseShape(LoadTestShape):
    """
    标准方波脉冲：基线 50，峰值 5000，脉冲持续 30 秒，间隔 90 秒
    """
    baseline = 50
    peak = 5000
    pulse_duration = 30    # 脉冲持续秒数
    interval = 120         # 脉冲间隔周期（秒），含 pulse_duration
    ramp_up_seconds = 10   # 爬升时间（秒）
    ramp_down_seconds = 10 # 下降时间（秒）

    def tick(self):
        t = self.get_run_time()

        # 计算在周期内的位置
        cycle_time = t % self.interval

        if cycle_time < self.ramp_up_seconds:
            # 上升沿：从基线到峰值
            progress = cycle_time / self.ramp_up_seconds
            target = int(self.baseline + (self.peak - self.baseline) * progress)
            spawn_rate = (self.peak - self.baseline) / self.ramp_up_seconds * 2
        elif cycle_time < self.ramp_up_seconds + self.pulse_duration:
            # 脉冲维持阶段
            target = self.peak
            spawn_rate = 0  # 维持高并发
        elif cycle_time < self.ramp_up_seconds + self.pulse_duration + self.ramp_down_seconds:
            # 下降沿：从峰值回落到基线
            progress = (cycle_time - self.ramp_up_seconds - self.pulse_duration) / self.ramp_down_seconds
            target = int(self.peak - (self.peak - self.baseline) * progress)
            spawn_rate = (self.peak - self.baseline) / self.ramp_down_seconds * 2
        else:
            # 空闲期：保持基线
            target = self.baseline
            spawn_rate = 0

        # 防止负值
        target = max(1, target)
        return target, int(spawn_rate) + 1
```

### 4.3 指数脉冲（整点抢购）

```python
class ExponentialSpikeShape(LoadTestShape):
    """
    指数脉冲：模拟瞬间流量尖峰（如整点抢购），尖峰呈指数级爆发
    """
    base = 100
    peak = 10000
    spike_center = 300    # 第300秒触发秒杀
    sharpness = 0.05      # 尖锐度（越大越陡）

    def tick(self):
        t = self.get_run_time()

        # 高斯脉冲公式: peak * exp(-((t - center)^2) / (2 * sigma^2))
        # 使用指数衰减模拟比高斯更陡峭的上升
        diff = t - self.spike_center
        if diff < 0:
            # 陡峭上升
            factor = math.exp(diff * self.sharpness * 2) if diff > -20 else 0
        else:
            # 陡峭下降（更快的衰减）
            factor = math.exp(-diff * self.sharpness * 3)

        spike_value = self.peak * factor
        target = int(self.base + spike_value)
        target = max(self.base, target)  # 不低于基线

        # 动态spawn_rate确保迅速达到峰值
        current_users = self.runner.user_count if self.runner else 0
        spawn_rate = abs(target - current_users) / 2 + 10

        return min(target, 20000), int(min(spawn_rate, 1000))
```

> 该实现使用 `math.exp`，文件中需 `import math`。

**执行命令**：

```bash
# 运行方波脉冲（适合观察限流和熔断效果）
locust -f spike_load_shape.py --headless -S SquarePulseShape -t 10m

# 指定运行特定 HttpUser 标签（只压测秒杀接口）
locust -f spike_load_shape.py --headless -S SquarePulseShape --tags seckill
```

**关键指标**：重点关注脉冲期间的 **P99 响应时间** 和 **错误率（超时/限流/库存不足）**。若错误率超过 1%，说明系统需要弹性扩容。

---

## 五、组合高级模式（阶梯 + 波浪 / 日周期 + 整点脉冲）

在大促日（如双 11），负载既有日周期趋势，又有整点秒杀脉冲。可通过组合类实现：

```python
class ComboShape(LoadTestShape):
    def tick(self):
        t = self.get_run_time()
        # 1. 基础日周期（24小时）
        diurnal_base = 200 + 300 * math.sin(2 * math.pi * (t % 86400) / 86400 - math.pi/2)

        # 2. 整点脉冲（每3600秒触发一次，持续60秒）
        hour_mod = t % 3600
        spike_add = 0
        if hour_mod < 60:  # 整点后60秒
            spike_add = 5000 * (1 - hour_mod / 60)  # 快速衰减

        target = int(diurnal_base + spike_add)
        spawn_rate = 100 if spike_add > 1000 else 20
        return max(10, target), spawn_rate
```

---

## 六、高级技巧：平滑过渡、外部数据源与分布式

### 6.1 平滑过渡与防止抖动

- 返回的 `spawn_rate` 应当与当前用户数和目标数的差距相匹配，避免启动速率过高导致系统瞬间过载。
- 可以使用 **PID 控制** 或 **指数平滑** 来动态调整速率，例如：

```python
diff = target_users - current_users
spawn_rate = min(abs(diff) / 10, 100) if diff > 0 else 0
```

### 6.2 结合外部数据源（如配置文件、时间表）

```python
import json

class ConfigDrivenShape(LoadTestShape):
    def __init__(self):
        super().__init__()
        with open("load_profile.json") as f:
            self.schedule = json.load(f)   # [{"time": 0, "users": 100}, ...]

    def tick(self):
        t = self.get_run_time()
        # 线性插值遍历 self.schedule
        # ...
```

### 6.3 分布式模式注意事项

- **只有 Master 运行 `tick()`**，Worker 接收来自 Master 的启动/停止指令。
- 在 `tick()` 中访问 `self.runner.user_count` 在分布式模式下**会得到 Master 上的当前总用户数**，但需注意轮询延迟（约 1 秒）。
- 如需在 Worker 上执行自定义逻辑（如基于本地负载调整），建议通过 `@events.init.add_listener` 注册事件，但形状控制仍应由 Master 统一调度。

### 6.4 测试停止条件

- 返回 `None` 时，Locust 会**优雅停止**（等待所有请求完成），触发 `test_stop` 事件。
- 也可以结合 `--run-time` 同时使用，但 `tick()` 返回 `None` 的优先级更高。

### 6.5 与 Web UI 的兼容性

- 在 Web UI 模式下，`LoadTestShape` 会被**忽略**，用户数由界面滑块控制。
- 若希望保留形状控制但提供 UI 查看实时指标，可启动 `--web` 但用户数仍由形状决定（需使用 `--headless` 配合 `--web-port`，但官方不推荐，建议仅在 CI/CD 中使用 headless）。

---

## 七、执行与调试

```bash
# 基本执行（使用默认形状类，需在文件中定义）
locust -f my_shape_file.py --headless

# 指定某个形状类（文件中有多个）
locust -f my_shape_file.py --headless -S WaveShape

# 查看日志输出（建议设置 --loglevel DEBUG 观察 tick 调用）
locust -f my_shape_file.py --headless --loglevel DEBUG

# 结合 CSV 输出记录用户数变化
locust -f my_shape_file.py --headless --csv=shape_result
```

---

## 八、验证与调试技巧

| 验证方法 | 命令/操作 | 预期结果 |
|---------|----------|---------|
| 打印实时目标 | 在 `tick()` 中添加 `print(f"t={t:.0f}, users={target}")` | 观察曲线是否符合设计 |
| 图形化验证 | 将 `--csv=result` 输出的 `*_stats_history.csv` 导入 Excel 绘制折线图 | 查看 `UserCount` 列与实际设定对比 |
| 分布式同步检查 | 在 Master 日志中查看 `Starting ... users` | 确认形状在 Master 计算，Worker 跟随 |
| 资源预判 | 根据峰值用户数（如 10000）估算 Worker 数量：单 Worker 建议不超过 500-1000 用户 | 防止压测机自身成为瓶颈 |

---

## 九、结合 Prometheus 实时观测形状

可以将 `tick()` 中计算的目标用户数作为自定义指标暴露：

```python
from prometheus_client import Gauge

target_users_gauge = Gauge('locust_shape_target_users', 'Target users from shape')

class MyShape(LoadTestShape):
    def tick(self):
        target, rate = self._calculate()
        target_users_gauge.set(target)   # 推送到 Prometheus
        return target, rate
```

这样在 Grafana 中可以叠加显示**预期负载**与**实际负载**的对比，方便验证形状是否正确执行。

---

## 十、常见问题与调优

| 问题 | 原因 | 解决方案 |
| --- | --- | --- |
| 实际用户数与 `tick()` 返回值差距大 | `spawn_rate` 太大或太小，且网络/服务器响应慢导致启动延迟 | 减小 `spawn_rate`，增加预热阶段，允许系统逐步达到目标 |
| `tick()` 不执行 | 未使用 `--headless` 模式 | 必须添加 `--headless` 参数 |
| 分布式 Worker 数量不足 | 单个 Worker 受 GIL 限制，无法支撑高并发 | 增加 Worker 节点，或使用 `--processes` 多进程（仅限本地） |
| 形状曲线突变导致大量错误 | 陡峭上升触发目标系统限流或熔断 | 改用更平滑的曲线，增加 `spawn_rate` 的 PID 调节 |
| 测试提前退出 | `tick()` 返回 `None` 条件过早满足 | 检查时间计算逻辑，增加日志打印调试 |
| `self.runner` 为 `None` | 在 Worker 节点或非 Runner 上下文中访问 | 仅在 Master 或单机模式下使用，或通过 `environment.runner` 访问 |

### 10.1 常见陷阱与解决

| 陷阱 | 现象 | 解决方案 |
|------|------|----------|
| **Spawn_rate 过小导致达不到目标** | 图中曲线迟迟达不到设定峰值 | 将 `spawn_rate` 设为 `(target - current) / ramp_time * 1.2` |
| **Spawn_rate 过大导致连接失败** | 大量 `ConnectionRefusedError` | 降低 `spawn_rate`，增加爬坡时间 `ramp_time` |
| **脉冲期间 CPU 跑满但 RPS 不增** | 压测机自身成为瓶颈 | 增加 Worker 节点或使用 `--processes` 多进程 |
| **形状运行一段时间后自动退出** | 返回了 `None` | 检查返回 `None` 的条件逻辑（如 `target >= max_users`） |
| **Web UI 模式看不到形状效果** | 界面用户数可手动调 | 必须使用 `--headless` 模式运行形状 |

---

## 十一、选型建议

| 场景 | 曲线类型 | 关键参数 |
| --- | --- | --- |
| 容量探测 / 拐点定位 / 自动扩缩容阈值验证 | 阶梯式 | `step_size`、`hold_time`、`ramp_time`、`max_users` |
| 早晚高峰等周期性流量 / 定时任务 / IoT 周期上报 | 波浪式（正弦叠加） | `base_users`、`amplitude`、`period` |
| 全天业务曲线（含午休回落、晚高峰） | 非对称日周期（分段线性插值） | `schedule` 时间点与权重 |
| 秒杀 / 抢票 / 限时活动 / 安全测试 | 脉冲式（方波或指数） | `peak`、`pulse_duration`、`interval`、`ramp_up/down_seconds` |
| 大促叠加日周期与整点活动 | 组合式 | 日周期基载 + 整点脉冲 |

---

## ⚠️ 易错点与限制

- **必须 `--headless`**：Web UI 模式下 `LoadTestShape` 被忽略，用户数由界面控制。
- **返回值边界**：`None` 会优雅停止测试（等待所有请求完成）并触发 `test_stop`；其优先级高于 `--run-time`，条件写错会提前退出。
- **`spawn_rate` 匹配差距**：过大易触发 `ConnectionRefusedError`、限流或熔断；过小则迟迟达不到目标。可按 `(target - current) / ramp_time * 1.2` 或 PID/指数平滑调节。
- **`target` 防负值**：脉冲曲线下降段需 `max(1, target)` / `max(self.base, target)` 兜底。
- **`spawn_rate = 0`**：脉冲维持阶段用于保持高并发（不再新增用户），并非停止测试。
- **`self.runner` 可能为 `None`**：分布式 Worker 或非 Runner 上下文访问会失败，应加 `if self.runner else 0`，或改用 `environment.runner`。
- **分布式轮询延迟**：Master 上 `self.runner.user_count` 约 1 秒延迟，据此计算的 `spawn_rate` 存在滞后。
- **Worker 数量不足**：单个 Worker 受 GIL 限制，建议单 Worker 不超过 500–1000 用户，否则压测机自身成为瓶颈（CPU 跑满但 RPS 不增）。
- **单机多进程限制**：`--processes` 仅限本地使用。
- **导入依赖**：涉及 `math.sin/cos/exp` 的形状需 `import math`；`ConfigDrivenShape` 需 `import json`，且依赖外部 `load_profile.json` 存在。
- **硬编码参数**：峰值、周期直接写在类属性中不利于复用，需外部化。
- **形状类选择**：文件中存在多个形状类时须用 `-S` 指定，否则使用默认形状类。

---

## ✅ 最佳实践

- **加入爬坡过渡**：阶段切换用 `ramp_time` 平滑爬升，避免瞬断式冲击导致系统误判。
- **`spawn_rate` 略超前调度**：如 `step_size / ramp_time * 1.2`，确保在爬坡窗口内完成目标用户数。
- **验证曲线执行**：用 `print` 打印实时目标，或把 `--csv=result` 的 `*_stats_history.csv` 导入 Excel 对比 `UserCount` 列。
- **叠加预期/实际负载**：通过 Prometheus Gauge 暴露 `tick()` 计算的目标用户数，在 Grafana 与真实负载对照。
- **曲线与断言结合**：在脉冲峰值时断言 `失败率 < 5%`，否则标记失败并触发告警。
- **参数外部化**：通过 `--shape-args` 或环境变量传入峰值、周期等，避免硬编码。
- **集成 CI/CD**：在 Jenkins/GitLab CI 中运行阶梯测试，自动输出“最大支撑用户数”报告。
- **容量规划**：按峰值用户数估算 Worker 数量，防止压测机成为瓶颈。
- **观测重点**：阶梯看响应时间/错误率突增点即为瓶颈拐点；脉冲看 **P99 响应时间** 与 **错误率（超时/限流/库存不足）**，错误率超过 1% 说明需要弹性扩容。

---

## 🔗 关联笔记

- [[_MOC-locust]]
- [[复杂与外部驱动负载形状]]
- [[高级流量节奏、分布与限流]]
- [[命令行与运行控制]]
