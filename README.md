# Posit 平台验证交付案例

平台验证需要把预期用途、风险、测试步骤、证据和审阅决定关联起来。我在团队的项目交付资产库中维护了验证资料的组织方式。这份独立示例展示验证材料怎样编排、失败怎样跟踪，以及审阅者怎样沿测试记录找到证据。

**项目状态** 以下为独立制作的演示案例。虚构平台、记录、审批和截图编号用于说明交付过程。真实项目的工程部署、测试执行和审批各有对应的团队职责。

## 从一个需求追溯到决定

| 需求 | 测试 | 证据 | 决定 |
|---|---|---|---|
| REQ-01 分析会话能启动 | OQ-01 启动会话并验证状态 | EV-01 会话状态文字记录 | 示例已通过 |
| REQ-02 普通用户访问受限 | OQ-02 以普通测试角色访问管理设置 | EV-02 访问被拒的事件记录 | 示例已通过 |
| REQ-03 分析包版本固定 | OQ-03 对照期望版本与安装清单 | EV-03 初测、EV-04 复测 | 示例偏差已复测，待批准 |

[阅读完整的验证与偏差处理记录](validation-example.md)。

**English** An illustrative Posit validation case showing how requirements, test results, evidence, and approval status can be traced through a delivery.
