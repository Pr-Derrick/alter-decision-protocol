# PROJECT_BOUNDARY.md
### Alter Decision Protocol — 开源 / 私有 / 商业产品 边界说明

Version: V1.0  
Status: Public-safe

---

## 三层结构

```
┌─────────────────────────────────────────────┐
│           AlterAction.ai (商业产品)           │
│  hosted demo · UX · 未来商业化 · 用户界面     │
│  ← 不在本 repo，不开源                        │
└─────────────────────────────────────────────┘
         ↓ 使用 / 基于
┌─────────────────────────────────────────────┐
│    Alter Decision Protocol (开源协议层)       │
│  prompt · runtime spec · tests · adapters   │
│  ← 本 repo，MIT 开源                          │
└─────────────────────────────────────────────┘
         ↑ 私人扩展（不上传）
┌─────────────────────────────────────────────┐
│       Private Decision Engine (私有层)        │
│  个人优先级 · 私人上下文 · 长期画像            │
│  ← 不在本 repo，永远不会出现                  │
└─────────────────────────────────────────────┘
```

---

## 边界对照表

| 内容类型 | 可开源 | 说明 |
|---|---|---|
| Entry Router 逻辑 | ✅ | 入口模式分类规则 |
| Runtime State Contract | ✅ | active_topic / session_facts / must_include 等 |
| 输出契约（Output Contract） | ✅ | 现实处境 / 张力 / 反方 / 裁决 / 行动 |
| Action Compilation 格式 | ✅ | 动作/对象/工具/时间/完成/回退 |
| Golden Tests（公开版） | ✅ | 无任何个人信息 |
| Platform Adapter | ✅ | GPT / Gemini / Claude / CN Models |
| 示例对话（匿名） | ✅ | 使用占位符 |
| 私人 System Instructions | ❌ | 含个人优先级，不开源 |
| 个人 Claude Feed / Excel | ❌ | 私人信息，不上传 |
| 真实姓名 / 联系人 | ❌ | 绝对不进公开 repo |
| 签证 / 住所 / 财务 / 健康 | ❌ | 绝对不进公开 repo |
| 私人教练记录 | ❌ | 绝对不进公开 repo |
| 求职管线 / 投递记录 | ❌ | 绝对不进公开 repo |
| 商业产品源码（AlterAction.ai） | ❌ | 独立商业产品，不开源 |
| 后端 API / Stripe / Sentry 配置 | ❌ | 商业产品层，不开源 |

---

## Public-Safe 内容迁移规则

当你需要把私有使用经验迁移进公开文档时，遵循以下规则：

### 允许出现的占位符

| 私有内容 | 公开占位符 |
|---|---|
| 真实人名 | 用户、朋友A、联系人B |
| 真实城市 | 城市A、城市B |
| 真实学校 | 项目A、机构A |
| 真实公司 | 当前项目、外部机会 |
| 真实日期 | 日期D1、日期D2 |
| 真实金额 | 资源约束、预算上限 |
| 真实签证类别 | 身份约束、法律约束 |

### 操作流程

1. 把私有内容复制到本地临时文档
2. 用占位符替换所有私人标识
3. 检查：是否还能推断出具体人、地点、机构？
4. 确认无法还原后，再提交至公开 repo
5. 删除临时文档

---

## 私有 Decision Engine 文件清单（永不开源）

以下文件类型**绝对不得出现在本 repo 中**：

```
Derrick_*
*_PRIVATE_FULL*
*_Career_Safe_Audit*
*_Personal_OS*
*ChatContext*
*coaching*
*health*
*immigration*
*strawberry*
*test_results_personal*
任何包含真实姓名的文件
```

---

## 开源版与私有版的功能对比

| 功能 | 开源版（本 repo） | 私有版（不开源） |
|---|---|---|
| Entry Mode Router | ✅ 完整开源 | ✅ 加个人优先级扩展 |
| Runtime Lock | ✅ 完整开源 | ✅ 加个人 session_facts |
| Output Contract | ✅ 完整开源 | ✅ 加个人 action stack |
| Golden Tests | ✅ 匿名版 10 条 | ✅ 个人版更多条 |
| 优先级栈（P0/P1/P2） | ✅ 通用结构开源 | ❌ 个人优先级不开源 |
| 个人上下文文件 | ❌ 不开源 | ✅ 私有使用 |
| 项目边界规则（通用） | ✅ 开源 | ✅ 加私有项目边界 |

---

## 维护原则

本边界文档应在以下情况更新：

1. 新增开源模块
2. 发现私有内容误入公开 repo
3. 商业产品层与开源协议层职责变化
4. 新增平台适配需要明确边界

**不应因为"方便"或"懒得区分"而合并两层。**
