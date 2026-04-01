# WAF Alert Analysis System

Feature Name: waf-alert-analysis
Updated: 2026-04-01

## Description

WAF 安全告警分析系统用于从长亭科技 WAF 采集安全告警，通过预置规则进行自动化分析研判，生成详细告警报告后通过钉钉通知安全人员，人工确认后可联动 WAF 下发封禁 IP 规则。

## Architecture

```mermaid
graph TD
    A["长亭科技 WAF API"] -->|定时拉取告警| B["告警采集模块"]
    B --> C["告警队列"]
    C --> D["告警分析引擎"]
    D --> E["预置规则库"]
    D --> F["威胁情报库"]
    D --> G["研判结果"]
    G --> H["钉钉通知模块"]
    G --> I["待确认队列"]
    I --> J["人工确认"]
    J --> K["WAF 联动模块"]
    K --> L["长亭科技 WAF API"]
    G --> M["数据存储"]
```

## System Components

### 1. 告警采集模块 (Alert Collector)

负责从长亭科技 WAF API 定时拉取告警数据。

**核心功能:**
- 定时任务调度（可配置间隔，默认 5 分钟）
- 调用 WAF API 获取告警列表
- 数据解析和校验
- 告警去重（基于告警 ID）

**接口:**
```
GET /api/v1/alerts
Query Parameters:
  - start_time: string (ISO8601)
  - end_time: string (ISO8601)
  - page: int
  - page_size: int
```

### 2. 告警分析引擎 (Alert Analysis Engine)

对告警进行自动化分析和研判。

**核心功能:**
- 加载预置规则
- 规则匹配和评分
- 威胁等级判定（高危/中危/低危）
- 处置建议生成

**预置规则示例:**
| 规则 ID | 规则名称 | 条件表达式 | 威胁等级 |
|---------|----------|-----------|---------|
| R001 | 恶意 IP | src_ip in threat_intel.blacklist | 高危 |
| R002 | 暴力破解 | attack_type="bruteforce" AND count>10 | 高危 |
| R003 | SQL 注入 | attack_type="sqli" | 高危 |
| R004 | XSS 攻击 | attack_type="xss" | 中危 |
| R005 | 扫描探测 | attack_type="scanner" | 低危 |
| R_CUSTOM | 自定义规则 | 用户自定义条件表达式 | 由规则定义 |

### 3. 钉钉通知模块 (DingTalk Notifier)

通过钉钉机器人发送告警通知。

**核心功能:**
- 构造钉钉 Markdown 消息
- 调用钉钉 Webhook API
- 支持交互式卡片（确认/忽略按钮）
- 消息重试机制

**通知消息格式:**
```markdown
## WAF 安全告警

**威胁等级:** 高危
**攻击类型:** SQL 注入
**来源 IP:** 192.168.1.100
**目标 URL:** https://example.com/api/login
**攻击时间:** 2026-04-01 10:30:00
**原始日志:** https://waf.console.cn/query...

[确认封禁] [忽略] [查看详情]
```

### 4. WAF 联动模块 (WAF Integration)

联动长亭科技 WAF 下发封禁规则。

**核心功能:**
- 调用 WAF API 添加 IP 黑名单
- 处理联动结果回调
- 封禁去重（24 小时内同一 IP 不重复封禁）
- 失败重试和告警

**接口:**
```
POST /api/v1/blacklist
Body:
{
  "ip": "192.168.1.100",
  "reason": "WAF 告警自动封禁",
  "expire_time": "2026-04-02 10:30:00"
}
```

### 5. 数据存储 (Data Store)

持久化存储告警数据和系统配置。

**存储内容:**
- 告警原始数据
- 研判结果
- 处置记录
- 预置规则配置
- 系统配置

## Data Models

### Alert (告警)

```json
{
  "id": "alert_123456",
  "waf_device_id": "waf_001",
  "src_ip": "192.168.1.100",
  "dst_url": "https://example.com/api/login",
  "attack_type": "sqli",
  "attack_payload": "1' OR '1'='1",
  "threat_level": "high",
  "occurred_at": "2026-04-01T10:30:00Z",
  "raw_log_id": "log_789",
  "status": "analyzed",
  "analysis_result": {
    "matched_rules": ["R001", "R003"],
    "recommendation": "block",
    "confidence": 0.95
  },
  "created_at": "2026-04-01T10:30:05Z",
  "updated_at": "2026-04-01T10:30:10Z"
}
```

### AlertStatus Enum

| 状态 | 说明 |
|------|------|
| pending | 待处理 |
| analyzing | 分析中 |
| analyzed | 已分析，待确认 |
| confirmed | 已确认，待处置 |
| blocked | 已封禁 |
| ignored | 已忽略 |
| failed | 处置失败 |

### SystemConfig

```json
{
  "waf": {
    "api_endpoint": "https://waf.example.com/api",
    "api_key": "${WAF_API_KEY}",
    "poll_interval": 300
  },
  "dingtalk": {
    "webhook_url": "${DINGTALK_WEBHOOK_URL}",
    "secret": "${DINGTALK_SECRET}",
    "retry_times": 3
  },
  "block": {
    "dedup_window_hours": 24,
    "block_duration_hours": 24
  },
  "rules": {
    "custom_rules_enabled": true,
    "custom_rules_path": "./config/custom_rules.json"
  }
}
```

## Core Flows

### 告警处理流程

```mermaid
sequenceDiagram
    participant WAF as 长亭WAF
    participant Collector as 采集模块
    participant Queue as 告警队列
    participant Engine as 分析引擎
    participant Rules as 规则库
    participant Notifier as 钉钉通知
    participant Storage as 数据存储

    WAF->>Collector: 定时触发
    Collector->>WAF: GET /alerts
    WAF-->>Collector: 告警列表
    Collector->>Queue: 写入告警
    Engine->>Queue: 消费告警
    Engine->>Rules: 匹配规则
    Rules-->>Engine: 规则结果
    Engine->>Storage: 保存研判结果
    Engine->>Notifier: 发送钉钉通知
    Notifier-->>Storage: 更新状态为analyzed
```

### 人工确认流程

```mermaid
sequenceDiagram
    participant User as 安全人员
    participant DingTalk as 钉钉
    participant Callback as 回调处理
    participant WAF as 长亭WAF
    participant Storage as 数据存储

    DingTalk->>User: 收到告警通知
    User->>DingTalk: 点击"确认封禁"
    DingTalk->>Callback: 回调通知
    Callback->>Storage: 更新状态为confirmed
    Callback->>WAF: POST /blacklist
    WAF-->>Callback: 封禁成功
    Callback->>Storage: 更新状态为blocked
```

## Correctness Properties

1. **告警不丢失**: 告警从 WAF 拉取后必须持久化到数据库，再进入处理队列
2. **幂等处理**: 同一告警 ID 重复到达时，系统应识别并跳过重复告警
3. **封禁去重**: 24 小时内对同一 IP 只执行一次封禁操作
4. **状态可追溯**: 告警状态的每一次变化都必须记录时间戳和操作

## Error Handling

| 错误场景 | 处理策略 |
|---------|---------|
| WAF API 不可用 | 记录错误日志，触发告警，等待下一次轮询 |
| 钉钉通知失败 | 重试 3 次，间隔 10 秒，仍失败则记录日志 |
| WAF 联动失败 | 更新状态为"处置失败"，发送钉钉通知告知安全人员 |
| 数据库连接失败 | 暂停告警处理，触发系统告警 |

## Test Strategy

### 单元测试
- 规则匹配引擎：测试各规则正确匹配和评分
- 数据解析：测试 WAF API 响应解析
- 消息构造：测试钉钉消息 Markdown 格式

### 集成测试
- 模拟 WAF API 响应，验证告警采集流程
- 模拟钉钉 Webhook，验证通知发送
- 端到端流程测试

### 性能测试
- 验证单节点处理能力达到 100 告警/秒
- 验证系统在高负载下的稳定性

## References

[^1]: 长亭科技 WAF API 文档（需根据实际产品确认）
[^2]: 钉钉开放平台 - 自定义机器人文档
