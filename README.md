# 财务域 Prompt 治理中间件 · 标准化设计框架

> 版本：v1.0　|　适用对象：企业财务数字化 / 财务 AI 产品团队　|　定位：通用框架，不绑定任何特定企业

## 1. 概述

本框架定义一套**财务域 Prompt 治理中间件**（`finance-prompt-governance`）的标准设计。它不是一个"聊天机器人"或"提示词技巧合集"，而是一条把"问题"变成"可审计结论"的受控流水线。

核心目标：**保证不同人使用同一套提示词检索同一内部资料库时，得到高度一致、可逐字核对、可审计回放的结果。**

一句话边界：**模型负责解释、分类、引用和生成工作底稿；人负责判断、确认和对外负责。**

---

## 2. 设计目标与原则（六统一）

| 统一项 | 含义 |
|---|---|
| 统一入口 | 所有调用通过受控工作台发起，禁止私聊模型、自行拼提示词 |
| 统一模板 | 提示词由系统注入且只读，用户只填表单变量 |
| 统一知识快照 | 检索基于固定 `snapshot_id`，不使用"最新"等模糊口径 |
| 统一参数 | `temperature=0`、`top_p=1`、seed 固定、模型版本 pin、结构化输出 |
| 统一输出 | JSON Schema + constrained decoding + 强制引用连续原文 |
| 统一留痕 | 每次调用生成带哈希链的审计日志与证据包 |

---

## 3. 总体架构

```
用户表单化输入
  -> 系统代检索固定知识快照
  -> 注入只读标准提示词
  -> 模型按固定参数生成结构化输出
  -> 规则引擎硬校验
  -> 人工复核
  -> 审计包归档
```

中间件位于**调用方**与**业务执行方**之间，是财务 AI 的唯一受控通道。内部流水线固定顺序、不可跳过：

```
请求信封 → 身份与权限校验 → 模板解析 → 知识检索 → 规则计算
  → 模型生成 → 输出校验 → 审计落盘（fail-closed） → 响应信封
```

---

## 4. 标准提示词体系

### 4.1 主模板

```text
[P-TMPL-FIN-0001 | v1.0 | 风险等级:高]

<角色>
你是 {组织名称} 财务 {finance_role} 助手。
</角色>

<任务>
基于知识快照 {snapshot_id}，对 {task_type} 执行 {task}。
</任务>

<输入变量>
  finance_role: {enum}
  org_scope: {enum}
  effective_date: {date}
  query: {user_query}
  retrieved_context: {chunk_id_list}
</输入变量>

<硬性规则>
1. 仅使用 retrieved_context 中的原文；不得引用外部知识。
2. 条款冲突时按效力优先级：法规 > 集团制度 > 事业部细则 > 操作SOP。
3. 缺失字段输出 "MISSING"；无权限输出 "NO_ACCESS"。
4. 无法判断输出 "NEED_HUMAN"，并说明缺哪一项证据。
5. 不执行付款、过账、对外发送动作。
</硬性规则>

<输出协议>
{
  "conclusion": "PASS|FAIL|NEED_HUMAN|NO_ACCESS",
  "evidence": [{"chunk_id":"", "quote":"", "clause_id":""}],
  "missing_fields": [],
  "reason": "",
  "suggested_action": "",
  "audit": {...}
}
</输出协议>
```

`quote` 必须是知识库中的**连续原文片段**，便于逐字核对。

### 4.2 岗位枚举（finance_role）

应收会计、应付会计、总账会计、资金管理、税务管理、成本核算、预算管理、财务 BP/财务分析、内控合规、内部审计、财务共享运营、财务信息化/系统运维。

### 4.3 任务枚举（task_type）

制度与 SOP 问答、单据合规初审、数据核对与差异解释、到期/账龄/执行率计算说明、风险预警与异常归因、计划与排程建议说明、总账/凭证/科目检查、税务合规与口径问答、成本差异分析、经营分析与指标归因、审计底稿与证据链说明。

### 4.4 标准提示词库（首批）

| 编号 | 场景 | 关键约束 |
|---|---|---|
| P-SOP-01 | 制度/SOP 问答 | 按岗位/组织过滤；必须带条款号与生效日期 |
| P-DOC-01 | 单据合规初审 | 规则命中由引擎给出，模型只解释 |
| P-REC-01 | 数据核对与差异解释 | 仅引用系统给定差异，不推断缺失数据 |
| P-CALC-01 | 到期/账龄/执行率计算说明 | 数值由系统算，模型只做口径解释 |
| P-RISK-01 | 风险预警说明 | 输出风险等级与证据，不直接定性 |
| P-PLAN-01 | 计划/排程建议 | 约束条件由系统注入，不自行假设 |
| P-GL-01 | 总账/凭证/科目检查 | 只引用科目规则与凭证原文 |
| P-TAX-01 | 税务合规问答 | 必须带法规条款与生效日期 |
| P-COST-01 | 成本差异归因 | 差异由系统计算，归因限于枚举 |
| P-BP-01 | 经营分析说明 | 指标口径由系统锁定，不自由定义 |
| P-AUD-01 | 审计底稿说明 | 只引用证据 ID，输出可复核工作底稿 |

---

## 5. 知识文档标准

被检索文档与提示词同等重要：**标准 prompt + 标准文档 = 可引用、可复核、可审计的输出。**

- **准入**：仅正式发布、有主体、有版本、有生效日期的制度/SOP/法规/手册/FAQ/模板/案例。
- **元数据**：`doc_id / title / doc_type / version / effective_date / expiry_date / org_scope / role_scope / source_system / owner / approval_status / sensitivity / clause_id / doc_hash / snapshot_id`，缺一不可。
- **切片**：按条款切，`chunk_id = doc_id + clause_id + version`，连续原文，逐 chunk 计算 hash。
- **版本与快照**：变更必发新版本、禁止覆盖；快照发布后冻结，旧快照保留用于审计回放。

---

## 6. Agent/MCP 化设计

在 Agent 架构中，本体系作为一个受治理的 MCP Server（`finance-prompt-governance`）。**Agent 只负责编排，不拥有提示词。**

- **Tools**：`get_template`、`retrieve`、`rules.evaluate`、`model.invoke`、`audit.append`、`audit.export_evidence`
- **Resources**：`prompt://templates/*`、`finance://roles`、`finance://tasks`、`finance://snapshots/*`、`audit://schema`
- **Prompts**：11 个标准模板以 MCP Prompt 原语暴露，参数仅为受控变量
- **Sampling**：模型版本与参数由 Server 锁定，Agent 不得自行选择

---

## 7. 上下游契约

### 上游（U1–U5）

| 编号 | 输入 | 必须提供 | 禁止 |
|---|---|---|---|
| U1 | 调用方 | 信封、幂等键、user_context、task、data_facts | 传自由 prompt、指定 chunk/模型/参数 |
| U2 | 身份权限 | SSO 凭证、finance_role/org_scope 权威映射、sensitivity_ceiling | 由中间件自行推断权限 |
| U3 | 知识库 | 符合标准的文档、冻结快照、chunk hash | 未达标文档进入快照 |
| U4 | 业务数据源 | 结构化事实 + source_of_truth + as_of_time + reconciliation_status | 由中间件拼装业务口径 |
| U5 | 模型供应方 | 版本可 pin、参数可锁、结构化输出、不留存数据 | 版本不可锁的公网网页版 |

### 下游（D1–D5）

| 编号 | 承接方 | 要求 |
|---|---|---|
| D1 | 人工复核 | 回传 decision/reviewer/review_time/comment；高风险强制复核 |
| D2 | 业务系统 | 幂等写回、事务边界、回传业务单号 |
| D3 | 审计存储 | 只追加、哈希链、按档案规定留存 |
| D4 | 监控告警 | 一致率/引用命中率/幻觉率/漂移检测 |
| D5 | 任务流 | 派单、去重、重试、超时升级 |

### 横切要求

契约版本、幂等、超时重试、注入检测与脱敏、多租户隔离、错误码统一、可观测。

---

## 8. 请求/响应信封

请求侧强制：`user_context`（含 `sensitivity_ceiling`）、`data_facts`（每条带 `source_system / source_record_id / as_of_time / data_version / reconciliation_status / source_of_truth`）。

响应侧强制：`status`、`audit.record_hash`、`review_required`、`writeback_allowed`。

---

## 9. 错误码注册表（要点）

| 错误码 | 语义 | 处理 |
|---|---|---|
| NO_ACCESS | 权限不足 | 返回空内容，不留任何片段 |
| NEED_HUMAN / REVIEW_REQUIRED | 需人工 | 阻断写回 |
| DATA_STALE | 数据过期 | 返回 as_of_time 与阈值 |
| DATA_UNRECONCILED | 未对账 | 转人工 |
| AUDIT_WRITE_FAILED | 审计失败 | **fail-closed**，整次调用失败 |
| IDEMPOTENT_REPLAY | 幂等重放 | 返回首次结果 |
| WRITEBACK_BLOCKED | 写回阻断 | 业务系统拒绝写回 |

---

## 10. 审计追溯

每次调用生成不可篡改日志：`request_id / user_id / finance_role / timestamp / prompt_id+version / input_hash / snapshot_id / chunk_ids+hash / rule_engine_version / model_id+version+params / output_hash / human_decision / approver / previous_hash / record_hash`。

- 哈希链保证防篡改；
- 证据包 = 原始问题 + 检索证据 + 提示词版本 + 模型输出 + 人工确认 + 时间线；
- **审计落盘失败即整次调用失败（fail-closed）。**

---

## 11. 评测与治理

- 生命周期：起草 → golden set 测试 → 财务与内控复核 → 发布 → 漂移检测 → 退役。
- 指标：跨用户一致率 ≥ 98%、引用命中率 100%、幻觉率 ≤ 1%、规则遵循率 100%、审计完整率 100%（建议目标）。
- 公模限制：版本不可锁时只能承诺"高一致"，必须记录版本并做回归测试。

---

## 12. 落地路线图

1. **阶段 0（约 1 周）**：锁定组织/岗位/任务枚举、快照机制、模型与参数、审计哈希链。
2. **阶段 1（约 2–3 周）**：上线制度问答 + 单据初审，30 个 golden cases，跨用户一致率测试。
3. **阶段 2（约 3–4 周）**：扩展核对/计算/风险/计划四类，接入规则引擎与人工复核工作台。
4. **阶段 3（约 4–6 周）**：全职能覆盖，岗位矩阵落地，月度漂移检测。
5. **阶段 4（持续）**：模板生命周期、非标转标准、审计证据包导出、季度内控复盘。

---

## 13. 边界声明

**中间件负责**：确定性、合规性、可审计性。
**中间件不负责**：业务口径定义、最终会计判断、付款/过账/对外发送执行、对外披露。

不适用场景：直接执行付款或过账、替代会计最终确认、无证据自由回答、对外披露或法律定性、绕过工作台自行拼提示词。

---

## 14. 资产文件索引

| 文件 | 内容 |
|---|---|
| 00_Overview.txt | 体系总览与使用原则 |
| 01_Template_Master.txt | 标准提示词主模板 |
| 02_Template_Library.csv | 标准提示词库（11 条） |
| 03_Role_Task_Matrix.csv | 财务岗位 × 任务矩阵 |
| 04_Audit_Log_Schema.json | 审计日志 JSON Schema |
| 05_Evaluation_Set_Template.csv | 评测集模板 |
| 06_Implementation_Roadmap.txt | 落地路线图 |
| 07_MCP_Mapping.txt | Agent/MCP 化映射 |
| 08_Knowledge_Document_Standard.txt | 被检索文档标准 |
| 09_Knowledge_Metadata_Schema.json | 文档元数据 JSON Schema |
| 10_Middleware_Contract.txt | 中间件上下游契约 |
| 11_Exchange_Envelope_Schema.json | 请求/响应信封 Schema |
| 12_Error_Code_Registry.csv | 错误码注册表 |
