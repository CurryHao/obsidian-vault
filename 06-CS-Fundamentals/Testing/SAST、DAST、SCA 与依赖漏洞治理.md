---
tags: [security, testing, sast, dast, sca, sbom, ci-cd]
category: 06-CS-Fundamentals/Testing
created: 2026-11-04
updated: 2026-11-04
status: 🟡 学习中
source: SAST、DAST、SCA 与依赖漏洞治理.md
---

# SAST、DAST、SCA 与依赖漏洞治理

## 📌 一句话总结

> 本文系统梳理SAST、DAST、SCA、IAST四类应用安全检测技术的核心差异，覆盖扫描时机、误报治理、依赖漏洞量化、SBOM落地、CI门禁规则与工具选型要点，为研发团队构建从代码提交到上线全链路的依赖漏洞治理体系提供可落地的实操框架。

## 🎯 核心概念

### 1. SAST/DAST/SCA/IAST 定义与核心差异对比

四类技术覆盖应用生命周期不同阶段的安全检测场景，核心能力边界差异如下表所示：

| 检测技术 | 中文名称 | 检测阶段 | 核心原理 | 典型覆盖漏洞类型 |
| --- | --- | --- | --- | --- |
| SAST | 静态应用安全测试 | 编码/代码提交阶段 | 对源代码、字节码进行语法树、数据流、控制流分析 | SQL注入、XSS、硬编码密钥、危险函数调用 |
| DAST | 动态应用安全测试 | 测试/预上线阶段 | 模拟黑客从外部对运行中的应用进行Payload注入探测 | 接口未授权访问、路径遍历、服务端请求伪造 |
| SCA | 软件成分分析 | 全生命周期 | 识别项目中引入的所有第三方开源组件，匹配漏洞库 | 依赖库已知CVE漏洞、许可证合规风险、废弃组件引用 |
| IAST | 交互式应用安全测试 | 功能测试阶段 | 插桩到应用运行时内部，结合流量与代码执行路径分析 | 结合动态流量的精准注入漏洞、业务逻辑漏洞，误报率远低于DAST |

### 2. 扫描时机与误报治理落地流程

不同检测技术的扫描时机需与研发流程深度绑定，同时配套标准化的误报治理流程，示例CI流水线配置片段如下：

```yaml
# GitLab CI 扫描阶段配置示例
stages:
  - sast_scan
  - sca_scan
  - function_test
  - iast_hook
  - dast_scan

# SAST 仅在MR提交时触发，避免全量构建资源浪费
sast_job:
  stage: sast_scan
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  script:
    - semgrep scan --config=p/owasp-top-ten --json -o sast_report.json

# SCA 在每次代码提交时全量扫描，覆盖新增依赖场景
sca_job:
  stage: sca_scan
  script:
    - trivy fs --scanners vuln,secret --format json -o sca_report.json ./
```

误报治理核心流程为：工具初筛→安全工程师初验→研发确认漏洞上下文→标记误报并添加全局规则白名单→同步至后续扫描任务，避免重复告警。

### 3. 依赖漏洞CVE/CVSS与SBOM关联逻辑

CVE是公开披露的通用漏洞编号，CVSS是漏洞风险量化评分标准，SBOM（软件物料清单）是项目所有组件的完整清单，三者的关联逻辑可通过Python脚本批量实现：

```python
# 批量将SBOM组件与CVE、CVSS评分关联
import requests

sbom_components = [
    {"name": "log4j-core", "version": "2.14.1"},
    {"name": "spring-core", "version": "5.3.18"}
]

for comp in sbom_components:
    resp = requests.get(f"https://cveawg.mitre.org/api/cve?cpeMatchString=cpe:2.3:a:*:{comp['name']}:{comp['version']}:*:*:*:*:*:*:*")
    cve_list = resp.json().get("cve", [])
    for cve in cve_list:
        cvss_score = cve["metrics"]["cvssMetricV31"][0]["cvssData"]["baseScore"]
        print(f"组件{comp['name']}@{comp['version']} 关联CVE:{cve['id']} CVSS评分:{cvss_score}")
```

通过该逻辑可快速生成带风险等级的SBOM清单，满足等保2.0与供应链安全合规要求。

### 4. CI门禁与漏洞修复优先级规则

CI门禁不能设置为全量漏洞直接阻断，需结合业务场景设置分级放行规则，通用优先级划分标准如下：

- P0（阻断合并）：CVSS≥9.0的远程代码执行类漏洞，无任何业务豁免空间
- P1（72小时修复）：7.0≤CVSS<9.0的高危注入漏洞，可临时加白放行但必须限期修复
- P2（迭代修复）：4.0≤CVSS<7.0的中危漏洞，在后续版本迭代中完成修复
- P3（按需处理）：CVSS<4.0的低危漏洞，不阻断流程，定期批量清理

## ⚠️ 易错点与限制

1. 单独依赖SAST无法100%覆盖数据流类漏洞，静态分析无法模拟真实运行时的参数传递逻辑，容易产生大量无效告警。
2. DAST无法探测未暴露的内部接口，也无法识别未触发代码路径中的漏洞，对深层业务逻辑漏洞覆盖度不足。
3. SCA仅能识别已被公开收录的CVE漏洞，无法检测自研代码中的零日漏洞，同时对自行修改过的定制化开源组件识别准确率会大幅下降。
4. IAST需要在测试环境插桩部署，会一定程度上增加应用的运行资源开销，不建议直接在生产环境全量开启。
5. CVSS评分不能直接等同于业务风险，部分CVSS高分漏洞在当前业务场景中无任何可利用路径，直接按评分阻断流程会严重影响研发效率。

## ✅ 最佳实践

1. 构建“SAST+SCA前置拦截，IAST嵌入测试，DAST上线前兜底”的全链路检测流水线，避免单一技术的能力盲区。
2. 建立统一的漏洞告警聚合平台，将四类工具的输出结果进行去重关联，避免同一漏洞产生多条重复告警，降低安全与研发团队的处理成本。
3. 维护内部私有漏洞白名单库，对经过验证的误报漏洞进行全局标记，后续扫描自动跳过，误报率可降低60%以上。
4. 定期导出全量SBOM清单进行快照存档，在发生开源组件重大漏洞爆发时，可在10分钟内完成全量受影响资产定位，无需逐个项目重新扫描。
5. 针对不同业务线设置差异化的CI门禁阈值，核心支付类系统可收紧至P1漏洞即阻断，内部管理系统可适当放宽至P2漏洞仅告警不阻断，平衡安全与研发效率。

## 🔗 关联笔记

- [[自动化测试执行与CI-CD集成]]
- [[自动化测试环境与依赖管理]]
- [[安全测试概述与 OWASP Top 10]]
- [[_MOC-testing|🗺️ 测试基础 知识地图]]
