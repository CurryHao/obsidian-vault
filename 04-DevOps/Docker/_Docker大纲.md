---
tags: [MOC, docker, container, outline]
category: 04-DevOps/Docker
created: 2026-11-09
updated: 2026-11-09
---

# Docker 学习大纲

> 定位：面向有后端开发基础、希望系统掌握 Docker 的工程师。覆盖容器原理、镜像构建、运行时与网络存储、Compose、仓库与供应链、安全、排障、生产实践与 K8s 衔接。难度标注：入门 = 无需前置容器经验；中级 = 需完成对应前置模块；高级 = 需生产经验或对内核/CI 有基本理解。时长为净学习时间（含动手实践），总计约 **87 小时**。
>
> 关联：[[HOME|🏠 知识库首页]]、[[_DevOps大纲|🚀 DevOps 学习大纲]]、[[_计算机网络大纲|🌐 计算机网络学习大纲]]

## 学习总览

| 部分 | 主题 | 时长 |
|---|---|---|
| 一 | 容器原理 | 10h |
| 二 | 镜像构建与 BuildKit | 14h |
| 三 | 运行时、网络、存储与资源限制 | 13h |
| 四 | Compose | 6h |
| 五 | 仓库、分发与供应链 | 10h |
| 六 | 安全：纵深防御 | 9h |
| 七 | 排障与性能 | 9h |
| 八 | 生产实践 | 8h |
| 九 | 进阶与衔接 | 8h |
| **合计** |  | **87h** |

## 设计说明

- **一级缺口（补）**：BuildKit 缓存后端谱系（cache mount / inline / registry 的差异与 `mode=max` 限制）、rootless 与 daemonless 构建、镜像签名与 SBOM 的 OCI 1.1 referrers 工作流、cgroups v2 的实际落点与验证。
- **二级缺口（补）**：Compose profiles/watch、OCI artifacts 与镜像加速、日志驱动与可观测性衔接、时区/字符集/umask 等生产细节。
- **三级缺口（补）**：容器逃逸与内核加固的系统视角、Docker 与 Kubernetes 的"构建与运行分离"心智模型。

## 一、容器原理（约 10 小时）

### 1.1 容器 vs 虚拟机 【入门｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 从内核隔离机制而非“轻量 VM”的角度理解容器；能准确说出共享内核带来的能力边界与风险边界。 |
| **核心知识点** | 容器是宿主机上的普通进程，被 namespace、cgroup 和 LSM 包裹；VM 有独立内核，容器没有。Namespace 管“能看见什么”，cgroup 管“能用多少”，capability/seccomp/LSM 管“能做什么”。容器密度高、启动快，但共享内核意味着逃逸后果比 VM 逃逸更直接。 |
| **动手实践** | `alpine sleep 3600` 后在容器内 `uname -r` 与宿主对比；`cat /proc/1/cgroup` 观察 cgroup 路径；在宿主用 `ps -o pid,cmd -p $(docker inspect -f '{{.State.Pid}}' <ctr>)` 找到容器主进程在宿主 PID 空间的位置。 |
| **常见坑** | 把容器当“精简 VM”，在容器内跑 systemd/sshd；认为 namespace 提供了等同 VM 的安全隔离。 |

### 1.2 namespace 与 cgroup v2 路径验证 【入门｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 能定位一个容器在宿主上的 namespace 与 cgroup v2 落点，为资源限制验证和排障建立底层坐标。 |
| **核心知识点** | runc 通过 `clone()`/`unshare()` 创建 pid、network、mount、ipc、uts、cgroup、user namespace，通过 `pivot_root()` 切换根文件系统，写 cgroup 文件设置限制后 `execve()` 主进程并退出。cgroup v2 下关键路径：`/sys/fs/cgroup/system.slice/docker-<id>.scope/`，关键文件：`memory.max`、`memory.current`、`cpu.max`（格式 `quota period`）、`pids.max`。`docker info` 确认 `Cgroup Version`。 |
| **动手实践** | `docker run --rm --cpus=0.5 --memory=256m --pids-limit=50 alpine sh -c 'cat /sys/fs/cgroup/cpu.max; cat /sys/fs/cgroup/memory.max; cat /sys/fs/cgroup/pids.max'`，与 `docker inspect` 中的 `HostConfig.NanoCpus` / `Memory` / `PidsLimit` 对照。 |
| **常见坑** | 在 cgroup v1 宿主上套用 v2 路径；只信 `docker stats` 不验证 cgroup 文件；rootless 环境下 cgroup 委派未启用导致限制静默不生效。 |

### 1.3 OCI 规范与 runc 【入门｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 理解 OCI 镜像规范、运行时规范、分发规范的分工；知道 runc 是一次性创建器，不是常驻管理器。 |
| **核心知识点** | runc 读取 `config.json`，建立 namespace、写 cgroup、切换 rootfs、执行容器进程后退出；容器进程能存活靠 containerd-shim，不靠 runc 常驻。OCI 镜像规范定义 manifest/config/layer 格式；分发规范定义 registry API；OCI 1.1 的 referrers API 让签名、SBOM 等 artifact 可以作为独立对象附加到 digest。 |
| **动手实践** | `docker save` 导出镜像并解压 `manifest.json`/`config.json` 观察布局；`docker buildx imagetools inspect` 查看 manifest 结构。 |
| **常见坑** | 试图 `ps` 找常驻的 runc 进程；把 `docker info` 的 `Runtimes` 字段等同于 daemon 本身。 |

### 1.4 Docker 架构：client / daemon / containerd 【入门｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 画出 `docker CLI → dockerd → containerd → shim → runc` 创建链路，区分各层职责与故障域。 |
| **核心知识点** | dockerd 负责 API、镜像、网络、卷和构建高层决策；containerd 负责生命周期、拉取分发、快照；shim 托管进程；runc 一次性创建。`docker info` 看 Server Version、Storage Driver、Cgroup Version、Runtimes。 |
| **动手实践** | 运行容器后 `ps -ef \| grep -E 'containerd\|shim\|runc'` 观察进程树；重启 containerd 后确认容器进程仍在（shim 的作用）。 |
| **常见坑** | 排障只看 `docker logs`，忽略 dockerd/containerd 日志；把所有失败归因于“Docker 挂了”而不分层定位。 |

### 1.5 rootless Docker 与 daemonless 心智模型 【中级｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 理解 rootless 模式下 Docker 的安全边界与限制；知道 Podman/Buildah/BuildKit rootless 是“不依赖 dockerd 也能构建和运行”的替代路径。 |
| **核心知识点** | Rootless Docker 以非 root 用户运行 dockerd，依赖 user namespace、slirp4netns/pasta 和 cgroup v2 委派；端口绑定 1024 以下、overlay 存储、部分网络模式受限。Podman 原生 daemonless + rootless；Buildah 负责构建；BuildKit 可作为 rootless builder 在 K8s 或 CI 中运行。Kaniko 原项目已归档，新流水线优先 Buildah/BuildKit。 |
| **动手实践** | 在 Linux 上以非 root 用户安装 rootless Docker 并运行 `docker run --rm alpine id`，确认 UID 映射；用 `podman run --rm alpine id` 对比 daemonless 体验；用 `buildah bud` 构建一个简单镜像。 |
| **常见坑** | 在 rootless 下期待 `--pids-limit`、`--memory` 与 rootful 行为完全一致；未启用 cgroup v2 委派导致资源限制失效；把 Podman 当作“Docker 的 drop-in 替换”而忽略其 daemonless 带来的行为差异（如 `podman generate systemd`）。 |

### 1.6 容器逃逸路径与内核加固视角 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 建立“逃逸路径分类 + 缓解措施映射”的推理框架，理解内核漏洞无法用 Docker 配置完全消除。 |
| **核心知识点** | 主要逃逸面：内核漏洞（use-after-free、文件系统、网络协议栈）、特权容器/`--privileged`、capability 滥用、socket 挂载、`/proc`/`/sys` 暴露、runc 自身漏洞。缓解手段：非 root + user namespace remap、drop 全部 capability、seccomp 收紧、AppArmor/SELinux、只读根文件系统、及时打内核补丁。对不可信负载，更强隔离是 gVisor/Kata/VM，而不是继续堆 Docker 配置。2026 年仍有公开的容器逃逸 CVE 被用于默认 Docker/K8s 容器。 |
| **动手实践** | 用 `--cap-drop=ALL` 运行需要 `mount` 的容器观察失败；用 `--security-opt no-new-privileges` 阻止 setuid 提权；用 `docker run --privileged` 对比 `docker inspect` 中 `Privileged` 字段和实际 capability 集合。 |
| **常见坑** | 认为 `--cap-drop=ALL` 等于“安全”；忽略内核补丁，把容器安全完全交给 Docker 配置；在有未修复内核漏洞的宿主上运行多租户不可信负载。 |

**模块 1 预计总时长：约 10 小时（入门 6.5h + 中级 3.5h）**

## 二、镜像构建与 BuildKit（约 14 小时）

### 2.1 镜像分层与 UnionFS 【入门｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 理解“每条 `RUN`/`COPY`/`ADD` 产生一层”的机制，以及层复用和写时复制对构建速度与体积的影响。 |
| **核心知识点** | 镜像由只读层叠加，容器启动加可写层；overlay 合并视图。`RUN apt-get update` 与 `RUN apt-get install` 分层会导致缓存和清理失效；合并为 `RUN apt-get update && apt-get install -y ... && rm -rf /var/lib/apt/lists/*` 在同一层完成清理。 |
| **动手实践** | 分别写 5 条 `RUN` 和合并为 2 条 `RUN` 的版本，用 `docker history` 和 `docker image inspect` 对比层数与大小。 |
| **常见坑** | `apt-get update` 与 `install` 分层；用 `RUN cd /app` 试图改变后续工作目录（应使用 `WORKDIR`）。 |

### 2.2 Dockerfile 指令与层缓存 【入门｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 掌握 `FROM`/`WORKDIR`/`COPY`/`ADD`/`RUN`/`ENV`/`ARG`/`ENTRYPOINT`/`CMD`/`USER`/`EXPOSE`/`VOLUME` 的语义差异；按“变化频率从低到高”排列以最大化缓存命中。 |
| **核心知识点** | `COPY` vs `ADD`（`ADD` 解压 tar 和拉 URL，通常用 `COPY`）；`ENTRYPOINT`/`CMD` 的 exec 与 shell 形式；`ARG` 构建期有效，`ENV` 运行期保留。层缓存按指令顺序逐层失效，**先 COPY 依赖清单、安装依赖，再 COPY 应用代码** 是稳定命中的关键。 |
| **动手实践** | 构建 Python/Node 项目：先 `COPY requirements.txt`/`package.json` 安装依赖，再 `COPY .`。修改一行代码后重建，观察 `CACHED` 命中；调换顺序对比缓存崩塌。 |
| **常见坑** | `COPY . .` 放在依赖安装之前；用 shell 形式 `CMD` 导致 PID 1 是 shell，信号无法正确接收。 |

### 2.3 多阶段构建 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 用多阶段构建把构建工具链与运行时产物分离，产出最小且可复现的最终镜像。 |
| **核心知识点** | `FROM ... AS builder` + 最终阶段 `COPY --from=builder /path /dest`。收益：Go 二进制从数百 MB 降到 distroless/static 的数 MB；Python/Node 最终阶段不含编译器、包缓存和源码。多阶段与 BuildKit 缓存结合时，依赖安装阶段可独立缓存。tzdata/locale 等耗时生成也可隔离在 builder 阶段，只复制必要文件到 final。 |
| **动手实践** | Go 多阶段 Dockerfile：builder `go build`，最终 `FROM gcr.io/distroless/static:nonroot` 并 `COPY --from=builder` 二进制，对比单阶段体积。 |
| **常见坑** | 最终阶段仍用完整包管理器镜像；从 builder 复制整个 `/app` 包含缓存和源码，抵消多阶段优势。 |

### 2.4 BuildKit cache mount 与缓存后端 【中级｜3h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 区分 `--mount=type=cache` 与 `--cache-to type=inline/registry` 的作用层级；在 CI 中正确组合两者实现跨构建缓存复用。 |
| **核心知识点** | `RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt` 把包管理器缓存挂载到构建步骤，**不进入最终镜像层**，解决单次构建内的重复下载。`--cache-to type=inline` 把层缓存元数据嵌入镜像，但**仅支持 `min` 模式**，不缓存中间阶段；要获得 `max` 模式（缓存所有阶段）必须使用 `type=registry` 将缓存单独推送。本地 docker driver 支持 inline、local、registry、gha；其他后端需不同 driver。Dockerfile 首行 `# syntax=docker/dockerfile:1` 启用新语法。缓存位置不能重复写入；多分支需为每个 scope 使用不同缓存 ref。 |
| **动手实践** | 用 `--mount=type=cache` 构建 Node/Python 镜像，修改依赖清单外内容后重建，观察依赖安装命中缓存且缓存目录不在镜像中；分别用 `--cache-to type=inline` 和 `type=registry,mode=max` 导出缓存，用 `--cache-from` 复用，对比中间阶段是否命中。 |
| **常见坑** | 把 cache mount 的 target 设成最终产物目录，误以为内容会保留；只开 BuildKit 但不配 `cache-to`/`cache-from`，CI runner 每次从零开始；inline 缓存配 `mode=max` 被静默忽略。 |

### 2.5 多架构构建与 manifest list 【中级｜2.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 用 buildx 产出 amd64/arm64 多平台镜像；理解 QEMU 模拟的代价与原生 runner 策略。 |
| **核心知识点** | `docker buildx build --platform linux/amd64,linux/arm64 --push` 产出 manifest list / OCI image index。跨架构构建默认通过 binfmt/QEMU 用户态模拟，编译密集型步骤（C/C++/Rust）会慢数倍，部分工具链在 QEMU 下行为异常。工业化解法：原生架构 runner 分别构建后合并 manifest，或交叉编译。`docker buildx imagetools inspect` 查看每个平台的 digest。 |
| **动手实践** | 用 buildx 构建多平台镜像并推送，在 amd64 上用 `docker pull --platform linux/arm64` 后 `docker run --rm <image> uname -m` 验证；对比单平台与多平台构建耗时；尝试用两个原生 runner（或本地 QEMU）分别构建后 `imagetools create` 合并。 |
| **常见坑** | 在 QEMU 下构建编译密集型项目超时，误判为代码问题；多平台构建某个平台失败时 `--push` 整体失败且无部分产物；忘记 `--push`/`--load`，结果只留在 buildx 缓存。 |

### 2.6 .dockerignore 与构建上下文 【入门｜1h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 控制构建上下文体积，防止敏感文件和无关产物进入镜像层。 |
| **核心知识点** | `.dockerignore` 在发送上下文**之前**生效。排除 `.git`、`node_modules`、`__pycache__`、`.env`、虚拟环境、测试产物、大体积数据。 |
| **动手实践** | 在含 `.git` 和 `node_modules` 的项目中，分别在不加和加上 `.dockerignore` 的情况下构建，对比 context 大小和构建时间。 |
| **常见坑** | `.env` 被 `COPY . .` 打进层中，后续删除文件但历史层仍含密钥；`.dockerignore` 与 `.gitignore` 的路径规则差异（如 `**` 匹配行为）。 |

### 2.7 非 root 与 distroless 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 在镜像层消除 root 默认运行和 shell/包管理器攻击面。 |
| **核心知识点** | Dockerfile 显式 `USER` 非 root UID；`gcr.io/distroless/static:nonroot` 默认 UID 65532，不含 shell/包管理器。非 root 用户需对 `WORKDIR` 和日志/缓存路径有写权限，或配合 tmpfs/volume。distroless 调试需用 `docker debug` 或同网络 namespace 的调试容器。 |
| **动手实践** | 将以 root 运行的镜像改为 `USER 1000` 并修正目录所有权；用 distroless 替换最终基础镜像，`docker run --rm <image> id` 验证 UID。 |
| **常见坑** | 只写 `USER 1000` 但工作目录无写权限，启动即失败；distroless 中 `docker exec ... sh` 不可用，误判容器“坏了”；非 root 绑定 1024 以下端口需 `NET_BIND_SERVICE` 或调整端口。 |

**模块 2 预计总时长：约 14 小时（入门 4.5h + 中级 9.5h）**

## 三、运行时、网络、存储与资源限制（约 13 小时）

### 3.1 网络模式：bridge / host / overlay / macvlan 【中级｜2.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 根据隔离、性能和外部可达性选择网络模式，理解流量路径与代价。 |
| **核心知识点** | **bridge** 默认，私有 IP + NAT/端口映射；**host** 共享宿主网络栈，无隔离、无端口映射，减少 I/O 开销；**overlay** 跨主机，用于 Swarm/集群；**macvlan** 分配同网段 MAC/IP，物理网络中表现为独立主机。自定义 bridge 支持服务名 DNS。 |
| **动手实践** | 两个 bridge 容器用容器名互 ping；`--network host` 启动 nginx 并从宿主 curl；创建 macvlan 网络并从同网段另一台机器 ping 容器 IP。 |
| **常见坑** | host 网络下仍写 `-p`（被忽略）；macvlan 下宿主与容器可能无法直接通信（取决于父接口和路由）；单机开发用 overlay 增加不必要的复杂度。 |

### 3.2 端口映射 【入门｜1h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 理解 `-p hostPort:containerPort` 的绑定地址、协议和冲突行为，排查“端口已映射但外部不可达”。 |
| **核心知识点** | `-p 8080:80` 绑 `0.0.0.0:8080`；`-p 127.0.0.1:8080:80` 只绑回环。底层是 iptables DNAT + docker-proxy。`EXPOSE` 只是元数据。 |
| **动手实践** | 用 `-p 127.0.0.1:8080:80` 启动 nginx，从另一台机器访问应失败；改 `-p 8080:80` 后成功。`iptables -t nat -L -n` 观察 DNAT 规则。 |
| **常见坑** | 只写 `EXPOSE 80` 以为端口已发布；宿主防火墙与 Docker iptables 规则冲突；绑定 `0.0.0.0` 将数据库端口暴露到公网。 |

### 3.3 存储：volume / bind mount / tmpfs 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 根据数据生命周期和可移植性选择挂载类型。 |
| **核心知识点** | **volume** 由 Docker 管理，位于 `/var/lib/docker/volumes/`，适合生产持久数据，可备份迁移；**bind mount** 宿主任意路径，适合开发热更新和配置注入，依赖宿主目录结构；**tmpfs** 内存存储，适合临时文件、敏感信息、只读根文件系统下的可写路径。`--mount` 语法比 `-v` 更明确。 |
| **动手实践** | volume 挂 MySQL 数据目录，删容器重建确认数据保留；bind mount 本地代码实现热重载；只读根文件系统用 `--tmpfs /tmp` 提供可写临时目录。 |
| **常见坑** | bind mount 覆盖容器内 `node_modules` 导致依赖丢失；Docker Desktop bind mount 性能远低于 Linux native volume；`docker rm -v` 对命名卷/匿名卷行为不同。 |

### 3.4 cgroups v2 资源限制：CPU / 内存 / pids 【中级｜2.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 用 cgroup v2 语义设置硬上限，防止单容器耗尽宿主资源；能读懂 `docker stats` 与退出码 137 的关系。 |
| **核心知识点** | `--cpus=0.5` → `cpu.max = 50000 100000`（quota/period，50%）；`--memory=256m` → `memory.max`；`memory.current` 是记帐值，`memory.max` 是限制值，两者结合判断是否接近 OOM；`--pids-limit=100` → `pids.max`，防 fork bomb。内存超限触发 OOM killer，退出码通常 137，但 `docker stop -t` 超时后的 `SIGKILL` 也是 137，不能单凭退出码断定 OOM。`--memory-swap` 控制 swap。 |
| **动手实践** | `--memory=64m` 的 Python 容器分配超 64MB，观察退出码 137 和 `docker events --filter event=oom`；`--pids-limit=20` 运行 fork 循环，观察失败；`--cpus=0.5` 用 `docker stats` 观察被限在 50% 左右。 |
| **常见坑** | 只设 `--memory` 不设 `--memory-swap`，swap 行为不确定；认为 `--cpu-shares` 是硬限制（它只是相对权重）；rootless 下 cgroup 委派未启用导致限制静默不生效。 |

### 3.5 重启策略与健康检查 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 用重启策略应对进程崩溃，用健康检查区分“进程活着”与“服务可用”。 |
| **核心知识点** | 重启策略：`no`、`on-failure[:max]`、`always`、`unless-stopped`。`unless-stopped` 不会在 daemon 重启后拉起手动停止的容器。`HEALTHCHECK --interval --timeout --start-period --retries CMD ...` 将状态细化为 `healthy`/`unhealthy`；`start-period` 给慢启动应用宽限。Compose `depends_on.condition: service_healthy` 要求目标有健康检查。 |
| **动手实践** | 为 nginx 加 `HEALTHCHECK CMD curl -f http://localhost/ \|\| exit 1`，`docker inspect --format '{{.State.Health.Status}}'` 观察；故意让应用启动 5 秒内不可用，调大 `--start-period` 后确认不再误报。 |
| **常见坑** | 健康检查依赖容器内不存在的工具（distroless 无 curl）；`start-period` 过短导致慢启动应用被反复重启；`always` 与 Compose restart 的合并行为混淆。 |

### 3.6 时区、字符集、umask 与生产细节 【中级｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 在镜像和运行层固化时区、locale 和文件权限默认值，避免日志时间错位、非 ASCII 输出异常和挂载卷权限问题。 |
| **核心知识点** | `ENV TZ=Asia/Shanghai` + `ln -snf /usr/share/zoneinfo/$TZ /etc/localtime` 是常用时区做法；`LANG`/`LC_ALL` 设为 UTF-8（如 `C.UTF-8` 或 `zh_CN.UTF-8`），Alpine 直接设 `LANG`，Debian/Ubuntu 需 `locale-gen`。umask 影响容器内新建文件权限，非 root 容器中尤其要注意挂载卷的写权限。多阶段构建可将 tzdata/locale 生成隔离在 builder 阶段，只复制必要文件到 final。 |
| **动手实践** | 在一个 `-slim` 镜像中设置 `TZ` 和 `LANG=C.UTF-8`，在容器内 `date` 和输出中文路径验证；用非 root 用户写 bind mount 目录，观察 umask 对文件权限的影响并调整。 |
| **常见坑** | 只设 `TZ` 不装 tzdata，`/usr/share/zoneinfo` 缺失导致时区设置无效；`LANG` 未设导致 Python `open()` 默认 ASCII，非 ASCII 路径失败；umask 过严使非 root 容器无法写挂载卷。 |

### 3.7 日志驱动与可观测性衔接 【中级｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 选择适合的日志驱动并配置轮转；理解驱动选择对集中式采集的影响。 |
| **核心知识点** | 默认 `json-file` 不轮转，需 `--log-opt max-size=50m --log-opt max-file=3`；`local` 驱动高效且支持轮转，但二进制格式可能无法被基于 filelog 的采集器解析，`json-file` 可被 tail 但需轮转。`syslog`/`journald` 接入系统日志；`fluentd`/`gelf`/`splunk` 直推后端需验证缓冲/重试。应用只写 stdout/stderr；同时写文件和 stdout 会导致轮转失效或重复。退出码、`docker events`、健康状态应可被外部监控消费。 |
| **动手实践** | 用 `--log-opt max-size=10m --log-opt max-file=2` 运行持续输出容器，验证轮转；对比 `json-file` 和 `local` 驱动下 `docker logs` 可用性和日志文件格式。 |
| **常见坑** | 生产默认 `json-file` 不设轮转，磁盘打满；切到 `fluentd` 等驱动后 `docker logs` 不可用（取决于驱动），误以为无输出；应用写文件而驱动收 stdout，排障时“日志丢失”。 |

**模块 3 预计总时长：约 13 小时（入门 2h + 中级 11h）**

## 四、Compose（约 6 小时）

### 4.1 Compose 核心模型与健康依赖 【入门｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 用声明式 YAML 定义多服务应用，掌握 `services`/`networks`/`volumes`/`depends_on`/`healthcheck`/`deploy.resources` 的配合。 |
| **核心知识点** | `docker compose up -d` 创建网络和服务；服务间通过**服务名 DNS** 解析。`depends_on` 只控启动顺序，不保证就绪——必须配 `condition: service_healthy` 并给目标定义 `healthcheck`。资源限制用 `deploy.resources.limits`（在 `docker compose up` 下也生效）。`.env` 与 `environment` 优先级需明确。 |
| **动手实践** | 写 web + db 的 Compose：db 加 `healthcheck`（`pg_isready`），web 用 `depends_on: db: condition: service_healthy`；给 web 设 `deploy.resources.limits.cpus: "1.0"` 和 `memory: 512M`。 |
| **常见坑** | `depends_on` 不带 `condition`，db 未 ready 时 web 崩溃；`cpus` 未放在 `deploy.resources.limits` 下被忽略；`docker compose down -v` 误删命名卷。 |

### 4.2 Compose profiles 与 watch 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 用 profiles 在一份文件中管理多环境/可选服务；用 watch 替代 bind mount + 手动重建的开发流。 |
| **核心知识点** | `profiles` 给服务打标签，默认不启动，`--profile` 显式激活；适合调试工具、可选边车、按环境启停的组件。`watch`（Compose v2.22+）定义 `sync`/`rebuild`/`sync+restart` 规则，文件变更自动同步到容器或触发重建，适合解释型语言和带 HMR 的前端框架。`watch` 是规则列表，不是全量 bind mount，可精确控制哪些路径触发哪种动作。 |
| **动手实践** | 在 Compose 中给一个 debug 服务加 `profiles: ["debug"]`，默认 `up` 不启动，`--profile debug` 启动；给 Python/Node 服务配 `develop.watch`，运行 `docker compose watch`，修改代码观察自动同步/重建。 |
| **常见坑** | profiles 服务被 `depends_on` 引用但未激活 profile，导致启动失败；watch 的 `sync` 与 bind mount 同时存在导致文件所有权/覆盖冲突；watch 对编译型语言的热重载有限，需配合 `rebuild` 规则。 |

### 4.3 Compose 生产化与 override 管理 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 把 Compose 用于单机生产时补齐日志轮转、重启策略、资源上限和文件组合纪律。 |
| **核心知识点** | `restart: unless-stopped` 保留手动停止语义；`deploy.resources.limits` 防 crash-loop 容器耗尽资源；`logging.driver`/`logging.options` 配轮转；`docker-compose.override.yml` 用于开发覆盖，生产用 `-f` 显式组合，避免意外加载开发配置；`profiles` 控制可选服务。 |
| **动手实践** | 写 `docker-compose.yml` + `override`：开发用 bind mount 和 `target: development`，生产 `-f docker-compose.yml` 启动纯镜像；为每个服务设 `logging.options.max-size`/`max-file`。 |
| **常见坑** | 生产直接用默认 `docker-compose.yml`，把 bind mount、调试端口和 `latest` 带进生产；不设日志轮转，`json-file` 无限增长。 |

**模块 4 预计总时长：约 6 小时（入门 2h + 中级 4h）**

## 五、仓库、分发与供应链（约 10 小时）

### 5.1 镜像 tag 与 digest 【中级｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 理解 tag 可变、digest 内容寻址；生产部署以 digest 为唯一坐标。 |
| **核心知识点** | tag 可重指；digest 由内容决定，不可变。生产清单写 `image@sha256:...`；构建流水线记录 push 返回的 digest 作为回滚坐标；基础镜像也 pin digest。Registry immutable tags + CI 唯一写入者。 |
| **动手实践** | 同一镜像 `docker tag` 两次并推送，观察 registry tag 指向变化；用 `docker inspect --format '{{index .RepoDigests 0}}'` 获取本地 digest；在 Compose/K8s manifest 中用 `image@sha256:...` 部署，验证 tag 重指不影响运行实例。 |
| **常见坑** | 生产用 `:latest`，回滚无法确定“上一个版本”的 digest；流水线中间重新解析 tag 而非持有 push 返回的 digest，引入 TOCTOU 窗口。 |

### 5.2 私有 registry 与镜像加速 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 搭建/接入私有 registry，配置认证和 TLS；理解 registry mirror 的正确用法和 Docker Hub 限流行为。 |
| **核心知识点** | `registry:2` 可快速启动测试 registry；生产需 TLS + 认证（htpasswd 或外部 OIDC/企业 registry）。`docker login` 凭据在 `~/.docker/config.json`，K8s 对应 `imagePullSecrets`。Registry mirror 用于缓存上游，但 Docker daemon 的 `registry-mirrors` 不能带路径，有路径的上游需通过本地代理加前缀；Docker Hub 有限流且不支持 catalog listing，mirror 只应做 on-demand 缓存。 |
| **动手实践** | 启动 registry:2，`docker tag` + `push localhost:5000/myapp:v1` 再拉回；配置 htpasswd 后验证未认证 push 被拒；配置一个 registry mirror 并观察 pull 命中缓存。 |
| **常见坑** | 自签证书未给 daemon 配 CA，pull 报 `x509` 错误；CI 明文密码登录，凭据泄漏；把 Docker Hub 的 mirror 配置成路径带前缀的 URL 直接失败。 |

### 5.3 镜像签名与 SBOM 【中级｜2.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 用 cosign 对镜像 digest 签名、用 syft 生成 SBOM，并通过 OCI referrers API 附加和验证。 |
| **核心知识点** | OCI 1.1 的 referrers API 让签名、SBOM 作为独立 artifact 附加到镜像 digest，主流 registry（ECR、ACR、GHCR、Harbor 等）已支持。`cosign sign` 对 digest 签名；`syft <image> -o cyclonedx-json` 生成 SBOM；`cosign attest --type cyclonedx` 将 SBOM 作为签名 attestation 附加。Keyless 模式通过 Sigstore OIDC 身份绑定构建，无需长期私钥。验证时用 `cosign verify` 和 `cosign verify-attestation`；mirror 镜像时需同时复制签名，否则验证失败。签名回答“是否可信构建”，扫描回答“是否有已知漏洞”，两者互补。 |
| **动手实践** | 对本地构建的镜像 `cosign sign <image@digest>`，用 `cosign verify` 验证；`syft <image> -o cyclonedx-json > sbom.json`，再用 `cosign attest --type cyclonedx --predicate sbom.json <image@digest>` 附加；用 `cosign verify-attestation --type cyclonedx` 取回。 |
| **常见坑** | 只签名 tag 不签名 digest，tag 重指后签名失效；mirror 镜像只复制仓库不复制签名 tag，验证失败；把 SBOM 生成在构建之后、基于 tag 而非构建产出的 digest。 |

### 5.4 OCI artifacts 与多用途分发 【中级｜1h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 理解 OCI registry 不只存镜像；签名、SBOM、Helm chart、模型、策略包都可以是 OCI artifact。 |
| **核心知识点** | OCI 1.1 的 artifact 和 referrers 让 registry 成为通用分发层；Docker Model Runner 也选择 OCI Artifacts 分发模型。`docker buildx imagetools` 和 `cosign` 都通过 manifest/referrers 与 artifact 交互。artifact 的 `artifactType` 和 subject 字段描述它“附着于什么”。 |
| **动手实践** | 用 `cosign attach sbom` 或 `oras push` 将一个非镜像文件作为 OCI artifact 推到 registry，用 `oras discover` 或 referrers API 列出它与镜像的关联。 |
| **常见坑** | 认为 registry 只能 push 镜像；混淆 artifact 的 tag 和 digest，导致签名/SBOM 无法通过 subject digest 关联。 |

### 5.5 镜像扫描与供应链门禁 【中级｜2.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 把漏洞扫描嵌入流水线，基于 digest 扫描并阻断高危推送；理解签名验证可作为准入条件。 |
| **核心知识点** | Trivy/Grype 对刚构建的 digest 扫描；CI 设置 CRITICAL 则 `exit 1`。除构建时扫描，对已部署 digest 定期重扫（漏洞库随时间更新）。签名验证可放在 registry 准入或 K8s admission 层（如 cosign policy controller）。SBOM 作为扫描和审计的附带证据。 |
| **动手实践** | `trivy image --severity HIGH,CRITICAL <image@digest>` 扫描旧依赖镜像；CI 脚本发现 CRITICAL 阻断；用 `cosign verify` 作为推送前的门禁。 |
| **常见坑** | 只扫 `:latest` 不扫部署 digest；扫描在 push 之后，漏洞镜像已进入 registry；对 distroless/scratch 期待包管理器扫描结果，实际需基于二进制/语言依赖的扫描器。 |

**模块 5 预计总时长：约 10 小时（全部中级）**

## 六、安全：纵深防御（约 9 小时）

### 6.1 最小权限：非 root、cap drop、no-new-privileges 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 在运行层强制非 root 和最小 capability，与镜像层 `USER` 形成纵深。 |
| **核心知识点** | `docker run --user 1000:1000` 覆盖镜像默认用户；`--cap-drop=ALL --cap-add=NET_BIND_SERVICE` 基线；`--security-opt no-new-privileges` 阻止 setuid 提权；`--privileged` 几乎赋予所有 capability 和宿主设备访问，生产禁用。K8s 对应 `runAsNonRoot`、`allowPrivilegeEscalation: false`、`capabilities.drop: ["ALL"]`。 |
| **动手实践** | `--cap-drop=ALL` 运行绑定 80 端口的容器观察失败，加 `NET_BIND_SERVICE` 后成功；`--user 65532:65532 --cap-drop=ALL` 运行应用，`docker exec <ctr> id` 确认 UID。 |
| **常见坑** | 遇权限问题直接 `--privileged`；镜像 `USER` 非 root 但运行需写 `/var/run` 或绑低端口，无配套调整；`--user` 指定 UID 但容器内无对应 passwd 条目，应用解析用户名失败。 |

### 6.2 seccomp / AppArmor / SELinux 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 理解默认 seccomp profile 和 LSM 的作用，以及 profile 部署失败时的静默风险。 |
| **核心知识点** | Docker 默认 seccomp profile 禁用 `reboot`、`mount` 等危险 syscall；自定义 profile 可进一步收紧，但需验证应用实际所需 syscall。AppArmor/SELinux 提供 MAC；profile 必须部署到宿主对应路径，路径错误会**静默失效**且无显式报错。2026 年有 AppArmor 绕过漏洞被用于逃逸，说明 LSM 不是绝对屏障，需及时打补丁。 |
| **动手实践** | `docker inspect` 查看 `SecurityOpt` 中的 seccomp/AppArmor 配置；尝试加载一个路径错误的 AppArmor profile，观察容器仍启动但控制未生效；用 `--security-opt seccomp=unconfined` 对比默认 profile 下 `mount` 的行为。 |
| **常见坑** | 以为默认 seccomp 已“足够”；AppArmor profile 路径写错但无报错；在 SELinux enforcing 宿主上 bind mount 未加 `:z`/`:Z` 标签导致 permission denied。 |

### 6.3 只读根文件系统与可写路径白名单 【中级｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 用 `--read-only` 收紧 rootfs，显式声明可写路径。 |
| **核心知识点** | `--read-only` 使 rootfs 只读；应用需要的可写路径（`/tmp`、缓存、上传）用 `--tmpfs` 或 volume 显式提供。先用 `docker diff <ctr>` 观察实际写入路径，再有针对性开放。 |
| **动手实践** | `--read-only` 启动写 `/tmp` 的应用观察失败，加 `--tmpfs /tmp` 后成功；`docker diff` 列出写入路径，逐一映射到 tmpfs/volume。 |
| **常见坑** | 只读下应用写工作目录或日志文件，启动即失败；volume 挂载可写目录但所有权未设，非 root 仍无法写。 |

### 6.4 DinD 与 socket 挂载的风险与替代方案 【高级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 从“等价于宿主 root”的角度理解 socket 挂载和 `--privileged` DinD 的风险，能在 CI/K8s 中选择安全的构建替代方案。 |
| **核心知识点** | 挂载 `/var/run/docker.sock` 让容器通过宿主 daemon 执行任意操作，等价于宿主 root；DinD 以 `--privileged` 运行虽不共享宿主 daemon，但特权容器本身已突破隔离边界，且在 Pod Security Admission `Restricted` 下不会被准入。K8s 移除 dockershim 后节点上通常没有 Docker daemon 可挂，socket 模式在集群中既危险又逐渐不可用。安全替代：rootless BuildKit、Buildah、Kaniko（Chainguard fork）等 daemonless builder，或把构建放到集群外的 CI runner。 |
| **动手实践** | 在本地用 `-v /var/run/docker.sock:/var/run/docker.sock` 启动一个容器，在容器内 `docker ps` 看到宿主所有容器，理解权限范围；改用 `buildah bud` 或 rootless BuildKit 构建同一镜像，对比是否需要 socket/privileged。 |
| **常见坑** | 在 CI 中为“方便”挂 socket，任何构建步骤被投毒即可控制 runner 宿主；认为 DinD 比 socket 挂载“更安全”而不审视 `--privileged` 的代价；在 K8s 集群内用 DinD 但不配置 Pod Security 豁免，Pod 无法调度。 |

### 6.5 供应链安全门禁与运行时安全 【高级｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 把签名验证、SBOM 和最小权限串成“构建 → 准入 → 运行”的安全链路。 |
| **核心知识点** | 签名验证可作为 registry 准入或 K8s admission 条件；SBOM 用于漏洞追溯；运行时安全需要 seccomp/AppArmor + 只读根 + 非 root + cap drop 的组合，并配合定期重扫和内核补丁。对不可信负载，评估 gVisor/Kata 等强隔离运行时。 |
| **动手实践** | 写一个准入检查脚本：`cosign verify` 失败则拒绝部署；用 `docker inspect` 逐项验证运行中容器携带了 `ReadonlyRootfs`、`CapDrop`、`SecurityOpt`。 |
| **常见坑** | 只做构建时安全，不做准入验证；签名后仍允许无签名镜像运行；安全配置只在文档中，未在编排模板中固化。 |

**模块 6 预计总时长：约 9 小时（中级 5.5h + 高级 3.5h）**

## 七、排障与性能（约 9 小时）

### 7.1 分层排障命令集 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 建立从资源、配置、日志、事件到磁盘的分层排障路径；安全地做分级清理。 |
| **核心知识点** | `docker stats` 实时资源；`docker inspect --format` 抽取 `State.ExitCode`、`State.Health.Status`、`HostConfig` 等；`docker logs --tail --since` 只看 stdout/stderr；`docker events` 监听启停、OOM、die；`docker system df -v` 看磁盘构成；`docker system prune` 删停止容器/未使用网络/dangling 镜像，`--volumes` 额外删卷需确认影响面。 |
| **动手实践** | 制造 OOM 容器，`docker inspect -f '{{.State.ExitCode}}'` 确认 137，`docker events --filter event=oom` 观察；`docker system df -v` 找最大占用，先 `docker image prune`（只清 dangling）再评估 `system prune`。 |
| **常见坑** | 只看 `docker logs`，应用写文件时完全看不到；`docker system prune -a --volumes` 在生产宿主无差别清理，删除仍被停止容器引用的卷。 |

### 7.2 容器内排障与 namespace 进入 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 在无 shell 或最小镜像中定位问题；区分容器内视角与宿主视角。 |
| **核心知识点** | 有 shell：`docker exec -it <ctr> sh`；distroless：`docker debug` 或 `docker run --rm -it --network container:<target> nicolaka/netshoot` 从旁观察；`nsenter -t <pid> -n` 进入容器网络 namespace 用宿主工具抓包；`docker cp` 复制文件；`docker top <ctr>` 看容器进程在宿主的 PID。 |
| **动手实践** | 对 distroless 容器用同网络 namespace 的 netshoot 执行 `ss`/`curl`/`tcpdump`；`docker top` 找宿主 PID 后用 `nsenter` 进入网络 namespace。 |
| **常见坑** | 在 distroless 中 `exec bash` 失败误判容器“没起来”；容器内 `ps` 看不到宿主进程；`docker exec` 进入的环境变量和 `WORKDIR` 可能与主进程不同。 |

### 7.3 PID1、信号处理与优雅停机 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 确保容器主进程是 PID 1 并接收 `SIGTERM`；多进程容器用 init 转发信号；理解 `docker stop` 超时与退出码 137/143 的关系。 |
| **核心知识点** | Docker 默认只向 PID 1 发 `SIGTERM`，不自动转发子进程。shell 形式 `CMD` 让 shell 成为 PID 1，可能**吞掉**信号。解决：exec 形式、`ENTRYPOINT ["tini","--",...]` 或 `docker run --init`。优雅停机三段：**摘流量 → 等在途请求归零 → 释放资源退出**。`docker stop -t` 窗口须大于最大排空时间；退出码 0 是优雅验收信号，137 可能来自 OOM 或 stop 超时 `SIGKILL`，143 是 `SIGTERM` 默认终止。 |
| **动手实践** | 分别用 shell 和 exec 形式启动记录 `SIGTERM` 的应用，`docker stop` 后对比退出码和日志；用 `--init` 验证多进程信号转发；应用注册 handler 后 sleep 3 秒排空，`docker stop -t 10` 应退出码 0，`-t 1` 变为 137。 |
| **常见坑** | `CMD python app.py` shell 形式导致收不到 `SIGTERM`，10 秒后被硬杀；多进程无边车 init，边车成孤儿；`stop-timeout` 默认 10 秒但排空需 30 秒，滚动更新断连。 |

### 7.4 可观测性衔接：退出码、事件与持续指标 【高级｜3h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 让容器状态可被外部系统消费，而不是靠登录宿主排查；区分临时观察与持续采集。 |
| **核心知识点** | 退出码语义：0 优雅，1 应用错误，137=`SIGKILL`/OOM，143=`SIGTERM`。`HEALTHCHECK` 状态通过 `docker inspect` 或事件流暴露；`docker events --filter event=die --filter event=oom` 可对接告警。`docker stats` 适合临时观察；生产接 cAdvisor/Prometheus 做持续采集。日志驱动决定日志去向；集中式日志需保留容器 ID/名称/labels 用于关联。 |
| **动手实践** | 脚本监听 `docker events --filter event=die --filter event=oom --format '{{json .}}'`，提取退出码和容器名；给容器加 `--label`，验证标签在事件和日志中可检索；用 `docker inspect` 的健康状态配合外部检查脚本。 |
| **常见坑** | 只看退出码 137 断定 OOM，忽略 stop 超时 `SIGKILL` 也可能 137；健康检查只写 `CMD curl` 不验证退出码；生产依赖 `docker stats` 做容量规划，无持续指标。 |

**模块 7 预计总时长：约 9 小时（中级 6h + 高级 3h）**

## 八、生产实践（约 8 小时）

### 8.1 镜像不可变与部署坐标 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 建立“构建产出 digest，部署消费 digest”的交付纪律。 |
| **核心知识点** | CI 记录 push 返回的 digest 作为 artifact；部署清单写 `image@sha256:...`；回滚切到上一个已知 digest；基础镜像 pin digest；registry 开启 immutable tags；CI 是 release 仓库唯一写入者。 |
| **动手实践** | CI 脚本 `docker buildx build --push -t registry/app:sha-$(git rev-parse --short HEAD)`，将 `imagetools inspect` 的 digest 写入 manifest；模拟 registry tag 重推，验证 digest 部署不受影响。 |
| **常见坑** | 部署用 `:latest`/`:stable`，一次意外 push 改变所有新实例；流水线中间重新解析 tag 而非持有 push 返回的 digest。 |

### 8.2 生产运行基线 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 为生产容器建立可审计的参数基线：资源上限、重启策略、日志轮转、安全上下文、健康检查、时区/locale。 |
| **核心知识点** | 资源必须设 `--memory` 和 `--cpus`；重启 `unless-stopped`；`json-file` 配轮转或换 `local`/集中式驱动；`--read-only --cap-drop=ALL --security-opt no-new-privileges` 按需加 tmpfs/volume；`HEALTHCHECK` 配 `start-period`；`TZ` 和 `LANG` 在镜像或运行层固化。Compose 通过 `deploy.resources.limits`、`read_only`、`cap_drop`、`security_opt`、`healthcheck`、`logging` 落地。 |
| **动手实践** | 写一份“生产基线”Compose 片段包含上述全部参数；用 `docker inspect` 逐项验证运行容器确实携带；去掉 `--memory` 用压力测试观察宿主内存被单容器吃掉。 |
| **常见坑** | 只在开发配资源限制，生产裸跑；`read_only: true` 未配可写 tmpfs/volume 启动即崩；`security_opt` profile 路径不存在但无显式报错。 |

### 8.3 基础镜像治理与供应链入口 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 控制进入生产环境的基础镜像来源，建立“上游 → 私有 registry → 扫描 → 签名 → 部署”链路。 |
| **核心知识点** | Mirror 公共镜像到私有 registry，在入口处扫描和签名；选择 `-slim`/distroless 减少 CVE 面；为每个镜像保留 SBOM 和 provenance（`--sbom=true --provenance=true`）；CI 只从私有 registry 拉基础镜像。 |
| **动手实践** | `docker buildx build --sbom=true --provenance=true --push`，`imagetools inspect` 查看 attestation；把 `node:22-slim` mirror 到私有 registry 并 pin digest。 |
| **常见坑** | 直接 `FROM node:latest`，上游 tag 变更后不可复现；只做构建时扫描，不对已部署 digest 定期重扫。 |

### 8.4 构建可复现与 CI 缓存策略 【高级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 让相同输入产生相同 digest，并在 CI 中正确组合 cache mount 和 registry 缓存。 |
| **核心知识点** | 固定基础镜像 digest、依赖版本、构建参数；避免随时间变化的 `RUN`；BuildKit registry 缓存 `--cache-to type=registry,mode=max` + `--cache-from` 是 CI 跨 runner 的关键；inline 仅 `min` 模式，不足以缓存中间阶段；`--platform` 和 BuildKit 版本在本地与 CI 保持一致。 |
| **动手实践** | 同一 Dockerfile 连续构建两次对比 digest；找出导致不一致的指令并固定；在 CI 中配置 registry 缓存，观察冷启动与命中缓存的耗时差。 |
| **常见坑** | 认为同一 Dockerfile 两次构建 digest 一定相同，忽略基础镜像和包元数据变化；CI 与本地 BuildKit 版本/平台不同，产物不一致。 |

**模块 8 预计总时长：约 8 小时（中级 6h + 高级 2h）**

## 九、进阶与衔接（约 8 小时）

### 9.1 替代运行时：gVisor / Kata / CRI-O 【高级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 理解 CRI 与 OCI 分层，知道 Docker 不是唯一运行时；评估更强隔离的取舍。 |
| **核心知识点** | Docker 链路 `dockerd → containerd → shim → runc`；containerd 可被 K8s 通过 CRI 直接使用。gVisor 提供用户态内核，增强隔离但牺牲 syscall 兼容性和性能；Kata 用轻量 VM 提供更强隔离。选择取决于隔离强度、兼容性和性能。 |
| **动手实践** | 配置 `--runtime=runsc`（需安装），运行同一容器对比 `uname` 和 syscall 行为；`docker info --format '{{json .Runtimes}}'` 查看可用运行时。 |
| **常见坑** | 把“容器”等同于“Docker”；引入 gVisor/Kata 后未验证应用 syscall 兼容性，报 `operation not permitted`。 |

### 9.2 Docker 与 Kubernetes 的衔接 【中级｜2h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 建立“Docker 构建 OCI 镜像 → Kubernetes 通过 CRI 运行”的分层心智；知道节点上没有 `docker` 时如何排障。 |
| **核心知识点** | K8s 1.24 移除 dockershim，节点运行时是 containerd 或 CRI-O，`docker` CLI 不再是默认工具；`crictl` 提供 inspect/exec/logs/ps 等 CRI 操作，`ctr` 是 containerd 原生 CLI，`nerdctl` 提供 Docker-like 体验。Docker 构建的镜像符合 OCI，仍可在 K8s 运行。节点镜像管理通过 CRI 而非 dockerd。 |
| **动手实践** | 在 K8s 节点（或 kind/minikube 的 containerd 环境）用 `crictl images`、`crictl ps`、`crictl logs` 替代 `docker` 命令；用 Docker 构建镜像推送到 registry，在 Pod 中拉取运行。 |
| **常见坑** | 在 containerd 节点上找 `docker` 命令排障；把 `docker inspect` 的字段直接套到 `crictl inspect`（输出结构不同）；认为“不用 Docker 了”等于“Docker 构建的镜像不能用了”。 |

### 9.3 OCI 生态与多用途分发 【高级｜1.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 理解 OCI registry 作为通用 artifact 分发层的能力边界与当前仍不稳定的部分。 |
| **核心知识点** | OCI 1.1 referrers + artifact 让签名、SBOM、Helm chart、模型统一分发；稳定部分包括 OCI image format、distribution spec with artifacts/referrers、Cosign signatures、SLSA provenance shape；仍在演进的部分包括 attestation composition、VEX 工作流、artifact reference 约定、AI 模型供应链。 |
| **动手实践** | 用 `oras push` 推送一个非镜像 artifact，`oras discover` 列出 referrers；用 `cosign triangulate` 查看签名/SBOM 与镜像 digest 的关联关系。 |
| **常见坑** | 把仍在演进的 attestation composition/VEX 工作流当作稳定标准固化到流水线，短期内面临迁移；混淆 artifact 的 tag 与 subject digest。 |

### 9.4 构建安全与 CI 架构选型 【高级｜2.5h】

| 维度 | 内容 |
|---|---|
| **学习目标** | 根据 CI 环境（宿主 runner / K8s runner / 共享集群）选择安全的构建架构，避免 socket 挂载和特权 DinD。 |
| **核心知识点** | 构建应在隔离、可丢弃的 runner 上进行；优先集群外 CI + push registry，而不是集群内构建。必须集群内构建时：rootless BuildKit、Buildah、Kaniko（Chainguard fork）等 daemonless/rootless 方案，兼容 Restricted Pod Security，不向构建暴露节点 root。Kaniko 原项目已归档，新流水线选 Buildah/BuildKit。构建本身也要加固：非 root、无 secret 泄漏（`--secret` 而非 ARG/COPY）、最小基础镜像、扫描门禁。 |
| **动手实践** | 在一个 kind 集群中用 rootless BuildKit Pod 构建镜像并推送，对比挂载 socket 的 Pod 的 SecurityContext 差异；用 `--secret` 挂载一个假 token，`docker history` 确认 secret 不在层中。 |
| **常见坑** | 在 K8s 中挂 socket 构建，认为“只是 CI 用一下”而忽略构建投毒可控制节点；用 `--build-arg` 传 secret，层历史中永久留存；Kaniko 原项目归档后仍从旧地址拉取，无安全修复。 |

**模块 9 预计总时长：约 8 小时（中级 2h + 高级 6h）**

## 课时汇总与推荐节奏

| 模块 | 入门 | 中级 | 高级 | 小计 |
|---|---|---|---|---|
| 一、容器原理 | 6.5h | 3.5h | — | **10h** |
| 二、镜像构建与 BuildKit | 4.5h | 9.5h | — | **14h** |
| 三、运行时/网络/存储/资源 | 2h | 11h | — | **13h** |
| 四、Compose | 2h | 4h | — | **6h** |
| 五、仓库/分发/供应链 | — | 10h | — | **10h** |
| 六、安全纵深防御 | — | 5.5h | 3.5h | **9h** |
| 七、排障与性能 | — | 6h | 3h | **9h** |
| 八、生产实践 | — | 6h | 2h | **8h** |
| 九、进阶与衔接 | — | 2h | 6h | **8h** |
| **合计** | **15h** | **57.5h** | **14.5h** | **约 87h** |

**推荐学习路径**：模块 1 → 2 → 3 → 4 构成“能构建、能运行、能编排”的入门到中级的连续路径（约 43 小时）。模块 5 和 6 可并行或按需插入，供应链和安全在生产化之前完成。模块 7 和 8 应在有真实容器运行经验后学习，否则排障命令和基线配置会变成死记硬背。模块 9 作为高阶内容，在进入 CI/CD 架构或 Kubernetes 环境时按需深入。如果学习目标以“单机生产 + CI 构建”为主，模块 9.2（K8s 衔接）可降为选学；如果目标包含 Kubernetes 交付，则模块 9.2 和 9.4 应提前到模块 8 之后立即进行。

## 笔记落库清单

### 【原理与架构】

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| 01-容器与虚拟机对比 | 容器是受 namespace、cgroup、LSM 约束的宿主进程；VM 有独立内核；共享内核决定能力边界与风险边界 | 入门 | 无 |
| 02-namespace与cgroup v2基础 | pid、network、mount、ipc、uts、user namespace 的可见性隔离；cgroup v2 路径与 `memory.max`、`cpu.max`、`pids.max` 验证 | 入门 | 01 |
| 03-OCI规范与runc | OCI 镜像、运行时、分发规范；runc 一次性创建后退出；containerd-shim 托管容器进程 | 入门 | 02 |
| 04-Docker架构链路 | `docker CLI → dockerd → containerd → shim → runc` 的职责与故障域；分层排障入口 | 入门 | 03 |
| 05-rootless与daemonless概览 | rootless Docker 的 user namespace、网络与 cgroup 委派限制；Podman、Buildah、BuildKit rootless 的 daemonless 路径 | 中级 | 04 |

### 【镜像构建与分发】

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| 06-镜像分层与UnionFS | 只读层叠加与可写层；`RUN` 合并清理；`docker history` 观察层数与体积 | 入门 | 01 |
| 07-Dockerfile指令与层缓存 | `FROM`、`WORKDIR`、`COPY`、`ADD`、`RUN`、`ENV`、`ARG`、`ENTRYPOINT`、`CMD`、`USER` 语义；依赖清单前置以命中缓存 | 入门 | 06 |
| 08-多阶段构建 | builder 阶段与最终阶段分离；`COPY --from` 只复制产物；distroless 最终镜像 | 中级 | 07 |
| 09-BuildKit缓存挂载与缓存后端 | `--mount=type=cache` 不进入镜像层；inline 仅 `min` 模式；registry 缓存支持 `mode=max` 与跨 runner 复用 | 中级 | 08 |
| 10-Buildx多架构与manifest | `--platform` 产出 manifest list；QEMU 模拟代价；原生 runner 分平台构建后合并 | 中级 | 09 |
| 11-构建上下文与dockerignore | `.dockerignore` 在发送上下文前生效；排除 `.git`、依赖目录、`.env` 和敏感文件 | 入门 | 07 |
| 12-非root与distroless镜像 | 镜像层 `USER` 非 root；distroless 无 shell 与包管理器；工作目录和可写路径权限 | 中级 | 08 |
| 13-镜像tag与digest | tag 可变、digest 内容寻址；生产部署写 `image@sha256:...`；记录 push 返回 digest 作为回滚坐标 | 中级 | 07 |
| 14-私有registry与镜像加速 | registry 认证与 TLS；`imagePullSecrets`；registry mirror 的 on-demand 缓存与 Docker Hub 限流 | 中级 | 13 |
| 15-镜像签名与SBOM | cosign 对 digest 签名；syft 生成 SBOM；OCI referrers 附加 attestation；keyless 与验证 | 中级 | 13 |
| 16-OCI artifacts与多用途分发 | registry 不只存镜像；签名、SBOM、Helm chart、模型可作为 artifact；subject digest 关联 | 中级 | 15 |
| 17-镜像扫描与供应链门禁 | Trivy/Grype 基于 digest 扫描；CRITICAL 阻断；签名验证作为准入条件；定期重扫 | 中级 | 15 |
| 18-构建可复现与CI缓存策略 | 固定基础镜像 digest 与依赖版本；registry 缓存 `mode=max`；本地与 CI 的 BuildKit 版本和平台一致 | 高级 | 09、10 |

### 【运行网络与存储】

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| 19-网络模式选择 | bridge 默认 NAT；host 共享网络栈；overlay 跨主机；macvlan 同网段二层可见；自定义 bridge DNS | 中级 | 04 |
| 20-端口映射与iptables | `-p host:container` 绑定地址；iptables DNAT 与 docker-proxy；`EXPOSE` 只是元数据 | 入门 | 19 |
| 21-存储卷与绑定挂载 | volume 持久可迁移；bind mount 开发热更新；tmpfs 内存临时目录；`--mount` 明确语法 | 中级 | 04 |
| 22-cgroups v2资源限制 | `--cpus` 映射 `cpu.max`；`--memory` 映射 `memory.max`；`--pids-limit` 防 fork bomb；137 可能来自 OOM 或 stop 超时 | 中级 | 02 |
| 23-重启策略与健康检查 | `unless-stopped` 保留手动停止语义；`HEALTHCHECK` 的 `start-period` 与 `retries`；`depends_on` 配合 healthy | 中级 | 04 |
| 24-时区字符集与umask | `TZ` 与 tzdata；`LANG`/`LC_ALL` UTF-8；umask 影响挂载卷写权限；多阶段隔离 locale 生成 | 中级 | 07 |
| 25-日志驱动与可观测性 | `json-file` 轮转；`local` 驱动格式与采集器兼容性；stdout/stderr 与文件日志边界；驱动切换影响 `docker logs` | 中级 | 23 |
| 26-Compose核心模型与健康依赖 | 服务名 DNS；`depends_on.condition: service_healthy`；`deploy.resources.limits`；`.env` 优先级 | 入门 | 19、23 |
| 27-Compose profiles与watch | profiles 管理可选服务；watch 的 sync、rebuild、sync+restart 规则；替代粗粒度 bind mount | 中级 | 26 |
| 28-Compose生产化与override | `unless-stopped`；日志轮转；`-f` 显式组合文件；避免开发 bind mount 与调试端口进入生产 | 中级 | 27 |
| 29-容器排障命令集 | `stats`、`inspect --format`、`logs`、`events`、`system df -v`、`prune` 分级清理 | 中级 | 04 |
| 30-容器内排障与namespace进入 | distroless 用 `docker debug` 或同网络 namespace 调试容器；`nsenter`、`docker top`、`docker cp` | 中级 | 29 |
| 31-PID1信号与优雅停机 | exec 形式避免 shell 吞信号；tini 或 `--init` 转发；摘流量、排空、释放资源；`stop -t` 与退出码 | 中级 | 29 |
| 32-可观测性衔接与退出码 | 0、1、137、143 语义；`docker events` 对接告警；健康状态暴露；生产用 cAdvisor/Prometheus 持续采集 | 高级 | 25、31 |
| 33-Docker与Kubernetes衔接 | K8s 节点使用 containerd/CRI-O；`crictl`、`ctr`、`nerdctl` 替代 docker 排障；Docker 构建的 OCI 镜像仍可运行 | 中级 | 04、32 |

### 【安全与生产实践】

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| 34-容器逃逸路径与内核加固 | 内核漏洞、特权容器、capability 滥用、socket 挂载、`/proc` 暴露；缩小攻击面与及时打补丁；强隔离运行时 | 中级 | 02 |
| 35-最小权限与非root运行 | `--user`、`--cap-drop=ALL`、按需 `--cap-add`、`no-new-privileges`；生产禁用 `--privileged` | 中级 | 12、34 |
| 36-seccomp与AppArmor和SELinux | 默认 seccomp 禁用危险 syscall；自定义 profile；LSM profile 路径错误会静默失效；SELinux 挂载标签 | 中级 | 34 |
| 37-只读根文件系统与可写白名单 | `--read-only`；`docker diff` 找写入路径；`--tmpfs` 与 volume 白名单；非 root 所有权 | 中级 | 35 |
| 38-DinD与socket挂载风险 | 挂载 `/var/run/docker.sock` 等价宿主 root；特权 DinD 突破隔离；K8s 节点通常无 Docker daemon；rootless builder 替代 | 高级 | 04、34 |
| 39-替代运行时与强隔离 | gVisor 用户态内核；Kata 轻量 VM；CRI 与 OCI 分层；syscall 兼容性与性能取舍 | 高级 | 34 |
| 40-生产运行基线 | 资源上限、`unless-stopped`、日志轮转、`read-only`、cap drop、健康检查、TZ/locale 固化 | 中级 | 23、35、37 |
| 41-镜像不可变与部署坐标 | CI 产出 digest；部署消费 digest；registry immutable tags；回滚切 digest | 中级 | 13 |
| 42-基础镜像治理与供应链入口 | 公共镜像 mirror 到私有 registry；入口扫描与签名；`--sbom=true --provenance=true`；pin digest | 中级 | 17、41 |
| 43-供应链安全门禁与运行时安全 | 签名验证作为准入；SBOM 漏洞追溯；运行时最小权限组合；不可信负载评估强隔离 | 高级 | 15、36、40 |
| 44-构建安全与CI架构选型 | 避免 socket 挂载与特权 DinD；集群内用 rootless BuildKit/Buildah；`--secret` 不落层；Kaniko 原项目归档 | 高级 | 38、18 |

## 学习路径建议

### 后端开发路径

01-容器与虚拟机对比 → 02-namespace与cgroup v2基础 → 03-OCI规范与runc → 04-Docker架构链路 → 06-镜像分层与UnionFS → 07-Dockerfile指令与层缓存 → 11-构建上下文与dockerignore → 08-多阶段构建 → 12-非root与distroless镜像 → 19-网络模式选择 → 20-端口映射与iptables → 21-存储卷与绑定挂载 → 23-重启策略与健康检查 → 26-Compose核心模型与健康依赖 → 27-Compose profiles与watch → 29-容器排障命令集 → 31-PID1信号与优雅停机 → 40-生产运行基线 → 33-Docker与Kubernetes衔接

### SRE/运维路径

01-容器与虚拟机对比 → 02-namespace与cgroup v2基础 → 03-OCI规范与runc → 04-Docker架构链路 → 05-rootless与daemonless概览 → 19-网络模式选择 → 20-端口映射与iptables → 21-存储卷与绑定挂载 → 22-cgroups v2资源限制 → 23-重启策略与健康检查 → 25-日志驱动与可观测性 → 29-容器排障命令集 → 30-容器内排障与namespace进入 → 31-PID1信号与优雅停机 → 32-可观测性衔接与退出码 → 34-容器逃逸路径与内核加固 → 35-最小权限与非root运行 → 36-seccomp与AppArmor和SELinux → 37-只读根文件系统与可写白名单 → 38-DinD与socket挂载风险 → 40-生产运行基线 → 41-镜像不可变与部署坐标 → 42-基础镜像治理与供应链入口 → 43-供应链安全门禁与运行时安全 → 33-Docker与Kubernetes衔接

### 安全路径

01-容器与虚拟机对比 → 02-namespace与cgroup v2基础 → 04-Docker架构链路 → 34-容器逃逸路径与内核加固 → 35-最小权限与非root运行 → 36-seccomp与AppArmor和SELinux → 37-只读根文件系统与可写白名单 → 38-DinD与socket挂载风险 → 39-替代运行时与强隔离 → 15-镜像签名与SBOM → 16-OCI artifacts与多用途分发 → 17-镜像扫描与供应链门禁 → 43-供应链安全门禁与运行时安全 → 44-构建安全与CI架构选型 → 13-镜像tag与digest → 41-镜像不可变与部署坐标 → 42-基础镜像治理与供应链入口

## 验收标准

- 能解释一次请求在容器内的完整路径：镜像层 → namespace/cgroup → 网络模式 → 端口映射 → 存储挂载。
- 能写出生产可用的 Dockerfile：多阶段构建、非 root、层缓存友好、固定基础镜像 digest，并说明每条指令的取舍。
- 能说清"什么情况下不用 Docker"——何时该用 Podman/containerd、何时需要 gVisor/Kata 强隔离、为什么 DinD 与 socket 挂载危险。

## 🔗 关联笔记

- [[HOME|🏠 知识库首页]]
- [[_DevOps大纲|🚀 DevOps 学习大纲]]
- [[_计算机网络大纲|🌐 计算机网络学习大纲]]
