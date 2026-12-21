---
tags: [linux, shell, bash, trap, scripting]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: Shell进阶：函数、数组与trap.md
---

# Shell进阶：函数、数组与trap

## 📌 一句话总结

> 本篇笔记系统梳理Shell进阶场景下的函数、数组、trap信号处理等核心能力，覆盖脚本健壮性配置、参数解析与模块化调试技巧，帮助你写出更严谨、可维护的生产级Shell脚本。

## 🎯 核心概念

### 1. 函数定义与返回值

Shell函数本质是一段可复用的命令集合，不支持传统编程语言的多类型返回值，仅能通过退出状态码传递0-255的整数结果，复杂数据需通过标准输出返回。

```bash
# 标准函数定义与返回值示例
calc_sum() {
    local a=$1
    local b=$2
    # return仅传递0-255的状态码，用于标识执行结果
    return $((a + b))
}

# 捕获返回状态码
calc_sum 3 5
echo "状态码结果：$?" # 输出8

# 通过标准输出返回复杂结果
get_system_info() {
    echo "主机名: $(hostname)"
    echo "内存使用率: $(free | awk '/Mem/{printf "%.2f%%", $3/$2*100}')"
}
sys_info=$(get_system_info)
echo "$sys_info"
```

### 2. 数组与关联数组

普通数组仅支持整数下标，关联数组（需Bash 4.0+）可使用字符串作为键，实现类似哈希表的键值对存储。

| 类型 | 声明方式 | 下标规则 | 适用场景 |
| --- | --- | --- | --- |
| 索引数组 | `arr=("a" "b" "c")` | 从0开始的连续整数 | 有序元素列表、批量遍历场景 |
| 关联数组 | `declare -A map` | 任意字符串作为键 | 配置映射、KV存储场景 |

```bash
# 关联数组完整示例
declare -A service_ports
service_ports=(["nginx"]=80 ["mysql"]=3306 ["redis"]=6379)

# 遍历所有键值对
for service in "${!service_ports[@]}"; do
    echo "服务 $service 占用端口：${service_ports[$service]}"
done
```

### 3. here-doc 与 here-string

二者都是Shell的免交互式输入方案，here-doc适合多行文本生成，here-string适合快速向单条命令传递输入内容。

```bash
# here-doc生成配置文件，关闭变量替换用<<'EOF'
cat > nginx.conf <<EOF
server {
    listen 80;
    server_name $HOSTNAME;
    root /var/www/html;
}
EOF

# here-string快速传递输入，避免多余管道进程
grep "error" <<< "$(journalctl -u nginx -n 100)"
```

### 4. trap 信号处理与清理

trap可以捕获指定系统信号，在脚本中断、退出时自动执行清理逻辑，避免产生临时残留文件。

```bash
# 定义清理函数，捕获EXIT、INT、TERM信号自动执行
temp_file=$(mktemp)
cleanup() {
    echo "执行清理，删除临时文件：$temp_file"
    rm -f "$temp_file"
}
trap cleanup EXIT INT TERM

# 后续脚本逻辑即使被Ctrl+C中断，也会自动触发清理
echo "脚本运行中，临时文件路径：$temp_file"
sleep 10
```

### 5. getopts 参数解析与严格模式

`set -euo pipefail`是生产脚本的基础健壮性配置，配合getopts可以实现规范的命令行参数解析。

```bash
# 开启严格模式
set -euo pipefail

# getopts解析短参数，支持-h、-o、-v选项
output_file=""
verbose=0
while getopts "ho:v" opt; do
    case "$opt" in
        h) echo "用法：$0 [-v] [-o 输出文件] 输入文件"; exit 0 ;;
        o) output_file=$OPTARG ;;
        v) verbose=1 ;;
        *) echo "无效参数"; exit 1 ;;
    esac
done
shift $((OPTIND -1))
```

## ⚠️ 易错点与限制

1. 函数return的取值范围仅为0-255，超过范围会自动取模，不能直接用于传递数值结果。
2. 关联数组必须使用`declare -A`显式声明，在Bash 3及更低版本中完全不支持，运行时会直接报错。
3. 开启`set -u`后，引用未定义变量会直接导致脚本退出，拼接空字符串`${var:-}`可以规避该问题。
4. trap无法捕获SIGKILL、SIGSTOP信号，强制杀死进程时不会触发预设的清理逻辑。
5. here-doc中如果不使用单引号包裹EOF，Shell会提前解析所有变量，生成的文件会丢失原始变量符号。

## ✅ 最佳实践

1. 所有函数内部变量必须用`local`声明，避免污染全局变量空间，防止出现变量名冲突。
2. 脚本开头统一开启`set -euo pipefail`，配合`IFS=$'\n\t'`设置分隔符，避免空格文件名引发的遍历异常。
3. 所有临时文件统一放在`/tmp`目录，通过trap绑定EXIT信号自动清理，避免脚本异常退出产生残留文件。
4. 复杂Shell脚本按功能拆分为独立函数，每个函数不超过50行，顶部集中定义所有全局变量，提升可读性。
5. 调试时通过`set -x`开启执行追踪，局部调试可以用`set -x; 业务逻辑; set +x`包裹，避免全脚本输出过多冗余日志。

## 🔗 关联笔记

- [[Bash脚本基础与健壮性]]
- [[Linux定时任务与调度]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
- [[_Linux工程化与效率大纲|Linux 工程化与效率 专题大纲]]
