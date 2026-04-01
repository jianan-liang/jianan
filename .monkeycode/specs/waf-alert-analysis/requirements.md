# Requirements Document

## Introduction

本文档描述 WAF 安全告警分析系统的功能需求。该系统用于采集长亭科技 WAF 的安全告警，通过预置规则进行自动化分析研判，生成详细的告警报告后通过钉钉通知安全人员，人工确认后可联动 WAF 下发封禁 IP 规则。

## Glossary

- **WAF**: Web Application Firewall，Web 应用防火墙
- **告警（Alert）**: WAF 检测到的可疑攻击事件
- **研判（Analysis）**: 对告警进行评估，判断其威胁等级和处置建议
- **封禁（Block）**: 将恶意 IP 加入黑名单，阻止其访问受保护资源
- **钉钉（DingTalk）**: 阿里巴巴企业级即时通讯软件，支持自定义机器人通知
- **长亭科技 WAF API**: 长亭科技 WAF 提供的 RESTful API 接口

## Requirements

### Requirement 1: WAF 告警数据采集

**User Story:** AS 安全运维系统, I want 定期从长亭科技 WAF API 拉取告警数据, so that 能够获取最新的安全事件信息

#### Acceptance Criteria

1. WHEN 系统启动或到达定时周期, the 系统 SHALL 从配置的 WAF API 端点拉取告警数据
2. WHEN 告警数据拉取成功, the 系统 SHALL 将告警数据解析并存储到本地告警队列
3. WHEN 告警数据拉取失败, the 系统 SHALL 记录错误日志并触发告警
4. IF 拉取到的告警包含必填字段缺失, the 系统 SHALL 将该告警标记为"数据异常"并继续处理其他告警

### Requirement 2: 告警分析研判

**User Story:** AS 安全分析师, I want 系统能够自动分析告警并给出处置建议, so that 减少人工分析工作量

#### Acceptance Criteria

1. WHEN 告警进入分析队列, the 系统 SHALL 按照预置规则逐条匹配进行研判
2. WHEN 告警匹配到"高危"规则（如来自已知恶意 IP、攻击频率超过阈值）, the 系统 SHALL 将该告警标记为"高危"等级并生成封禁建议
3. WHEN 告警匹配到"中危"规则, the 系统 SHALL 将该告警标记为"中危"等级并生成观察或封禁建议
4. WHEN 告警未匹配任何预置规则, the 系统 SHALL 将该告警标记为"低危"等级并生成观察建议
5. IF 告警命中威胁情报黑名单, the 系统 SHALL 自动提升该告警威胁等级
6. IF 系统配置启用自定义规则, the 系统 SHALL 支持加载用户自定义规则进行匹配

### Requirement 3: 钉钉通知

**User Story:** AS 安全人员, I want 在收到高危告警时通过钉钉收到详细通知, so that 能够及时知晓安全事件

#### Acceptance Criteria

1. WHEN 告警研判完成且等级为"高危", the 系统 SHALL 通过钉钉机器人发送详细告警通知
2. WHEN 钉钉通知发送成功, the 系统 SHALL 在通知中包含攻击类型、来源 IP、目标 URL、威胁等级、发生时间、处置建议等信息
3. WHEN 钉钉通知发送失败, the 系统 SHALL 记录错误日志并触发重试机制
4. IF 安全人员在钉钉中点击"确认封禁", the 系统 SHALL 将该告警标记为"已确认"状态
5. IF 安全人员在钉钉中点击"忽略", the 系统 SHALL 将该告警标记为"已忽略"状态

### Requirement 4: WAF 规则联动

**User Story:** AS 安全运维系统, I want 能够联动 WAF 下发封禁规则, so that 能够自动阻止恶意访问

#### Acceptance Criteria

1. WHEN 告警被标记为"已确认"且处置动作为"封禁IP", the 系统 SHALL 调用长亭科技 WAF API 将该 IP 加入黑名单
2. WHEN WAF 规则下发成功, the 系统 SHALL 将告警状态更新为"已处置"并记录处置时间
3. WHEN WAF 规则下发失败, the 系统 SHALL 将告警状态更新为"处置失败"并发送钉钉通知告知安全人员
4. IF 同一 IP 在配置的时间窗口内已被封禁, the 系统 SHALL 跳过重复封禁操作并记录日志
5. IF 封禁时长在系统配置中设置为可配置, the 系统 SHALL 根据配置的时长设置封禁过期时间

### Requirement 5: 告警数据持久化

**User Story:** AS 安全审计人员, I want 告警记录能够持久化存储, so that 能够追溯历史事件

#### Acceptance Criteria

1. WHEN 告警被系统采集, the 系统 SHALL 将告警原始数据存入数据库
2. WHEN 告警状态发生变化（研判完成/已确认/已处置）, the 系统 SHALL 更新告警状态及关联信息
3. WHEN 系统重启后, the 系统 SHALL 能够恢复未处理的告警并继续处理

## Data Retention

- 告警原始数据保留 180 天
- 已处置告警在归档后可删除原始数据，仅保留摘要信息
- 系统日志保留 90 天

## Constraints

1. 系统 SHALL 支持横向扩展以应对告警高峰
2. 单次告警处理延迟 SHALL NOT exceed 5 秒
3. 系统 SHALL 在钉钉通知中避免暴露敏感信息（如完整请求头）
