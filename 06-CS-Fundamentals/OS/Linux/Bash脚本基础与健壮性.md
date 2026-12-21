---
tags: [linux, bash, scripting, set-e, trap, shell]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-03
updated: 2026-11-03
status: 🟡 学习中
source: Bash脚本基础与健壮性.md
---

# Bash脚本基础与健壮性

## 📌 一句话总结

> Bash 脚本基础与健壮性核心是：用明确的 shebang 锁定解释器，通过引号、扩展判断语法、严格模式与陷阱机制，规避默认宽松行为带来的隐式错误，让脚本在异常场景下也能稳定、可预期地执行。

## 🎯 核心概念

### 1. shebang 解释器声明

脚本第一行的 shebang 决定了文件被执行时调用的解释器路径，直接影响语法兼容和执行行为。

```bash
# 推荐写法：通过环境变量定位 bash，避免不同系统的路径差异
#!/usr/bin/env bash

# 不推荐写法：硬编码路径，部分系统 bash 不在 /bin 下
#!/bin/bash
```

注意 shebang 必须是文件第一行，前面不能有任何空行或注释，否则会被系统当作普通 shell 脚本调用默认 sh 执行，丢失 Bash 专属语法特性。

### 2. 变量与引号规则

Bash 中引号直接控制变量扩展、空格分割和特殊字符的解析行为，不同引号的差异如下表：

| 写法 | 变量扩展 | 保留空格 | 转义特殊字符 |
| --- | --- | --- | --- |
| 无引号 | 是 | 否 | 否 |
| 单引号 'var' | 否 | 是 | 全部转义 |
| 双引号 "var" | 是 | 是 | 部分保留 |

```bash
filename="my document.txt"
# 错误：文件名带空格会被拆分为两个参数
cat $filename
# 正确：双引号包裹，完整传递带空格的变量值
cat "$filename"
```

### 3. 条件判断：`[ ]` 与 `[[ ]]`

`[ ]` 是 POSIX 兼容的 test 命令，`[[ ]]` 是 Bash 专属的扩展判断语法，能力和容错性更强。

```bash
name="bash script"

# 传统 [ ] 写法，需要注意引号包裹变量、运算符前后空格
if [ "$name" = "bash script" ]; then
  echo "match"
fi

# 扩展 [[ ]] 写法，支持模式匹配、正则，变量无需手动引号包裹
if [[ $name =~ ^bash ]]; then
  echo "prefix match"
fi
```

### 4. 流程控制语句

Bash 提供四类基础流程控制结构，覆盖分支、遍历和循环场景：

```bash
# if 多分支判断
if [[ -f "config.yaml" ]]; then
  echo "config exists"
elif [[ -d "config" ]]; then
  echo "config dir exists"
else
  echo "no config found"
fi

# case 多值匹配
case "$1" in
  start) systemctl start app ;;
  stop) systemctl stop app ;;
  *) echo "usage: $0 start|stop" ;;
esac

# for 遍历列表
for file in *.log; do
  echo "process $file"
done

# while 按行读取文件
while IFS= read -r line; do
  echo "read line: $line"
done < "data.txt"
```

### 5. 函数、参数与退出码

Bash 函数支持自定义逻辑块，结合位置参数和退出码可以实现可复用、可感知执行结果的代码单元。

```bash
# 定义函数，$# 是参数总数，$@ 是所有原始参数
backup_file() {
  if [[ $# -lt 1 ]]; then
    echo "error: missing file path"
    return 1
  fi
  cp "$1" "$1.bak"
  # 退出码 $? 上一条命令执行结果，0 代表成功，非0代表失败
  return $?
}

# 调用函数，传入参数
backup_file "demo.txt"
# 读取上一步的退出码判断结果
if [[ $? -eq 0 ]]; then
  echo "backup success"
fi
```

## ⚠️ 易错点与限制

1. 未引用变量：当变量值包含空格、通配符时，无引号引用会被自动拆分为多个参数，导致命令执行逻辑完全偏离预期，比如 `rm $dir` 可能误删当前目录下的大量文件。
2. 解析 ls 输出：直接用 `for i in $(ls)` 遍历文件，只要文件名包含空格、换行符就会被错误拆分，完全不可靠。
3. 忽略退出码：默认 Bash 脚本遇到命令失败时不会终止，会继续向下执行后续逻辑，比如文件复制失败后直接对不存在的目标文件执行删除，引发不可预期的风险。
4. 函数返回值只能是 0-255 的整数，不能直接返回字符串，想要返回结果只能通过全局变量、echo 输出捕获的方式实现。
5. `[ ]` 中使用 `<` `>` 做字符串比较时，实际是文件重定向操作，不会得到预期的字典序判断结果，必须改用 `[[ ]]` 或者 `test` 的 `-lt`/`-gt` 类运算符。

## ✅ 最佳实践

1. 脚本开头第一行直接写入 `set -euo pipefail`，开启严格模式：`-e` 遇到非0退出码立刻终止脚本，`-u` 引用未定义变量直接报错，`-o pipefail` 管道中任意一条命令失败，整个管道的最终退出码标记为失败，从根源上避免大量隐式错误。
2. 用 `trap` 注册退出信号的清理回调，脚本执行结束无论成功失败，都会自动执行临时文件删除、进程终止等收尾逻辑：

```bash
temp_file=$(mktemp)
trap 'rm -f "$temp_file"' EXIT
```

3. 所有变量引用时默认包裹双引号，仅在明确需要拆分参数、展开通配符的极少数场景下才省略引号。
4. 遍历文件永远不要解析 `ls` 输出，直接用 `for file in ./*` 或者 `find -exec` 的方式处理，完全兼容所有合法文件名。
5. 关键操作后主动通过 `$?` 校验执行结果，不要依赖脚本的隐式执行顺序，所有可能失败的步骤都要增加对应的错误提示和分支处理。

## 🔗 关联笔记
- [[Shell管道重定向与环境变量]]
- [[文本三剑客grep-sed-awk]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
