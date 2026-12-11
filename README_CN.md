# EventPilot — 多智能体 AI 活动管理平台

[English README](README.md) | [个人贡献](CONTRIBUTIONS.md) | [运行指南](docs/getting-started.md)

## 项目背景

悉尼大学 ELEC5620 研究生团队项目。面向活动管理中需求沟通、供应商协调、预算审核和现场执行等环节，探索通过四个业务智能体实现一站式活动管理的可行性。项目为教学原型，并非已商业化的平台。

## 核心功能

| 模块 | 功能 |
| --- | --- |
| Event Planner | 自然语言需求提取、多轮补充、活动方案生成、服务时间安排、方案确认 |
| Vendor Procurement | 基于模拟供应商目录筛选、询价、报价比较、偏好匹配 |
| Financial Manager | 服务费与预备金计算、预算审核、模拟定金与尾款 |
| Event Operations | 供应商到场与进度跟踪、延迟处理、客户验收与反馈 |

## 我的贡献 — 范孝文（Xiaowen Fan）

与组员共同开发 Event Planner 模块，参与客户需求收集与理解、活动方案生成、服务调度和方案确认，并支持策划与采购模块的衔接。其他模块为团队共同交付成果，不作为个人独立开发经历。

## 产品与技术亮点

- 将自然语言需求转化为结构化业务字段，并通过代码校验模型输出。
- 通过人工确认节点控制采购、报价批准与异常处理等关键业务动作。
- 基于 51 家虚构供应商、10 类服务进行模拟匹配，预算审核与采购重选形成闭环。
- React、TypeScript、FastAPI、Python、OpenAI API、SQLite、JSON；支持默认 Mock 模式及可选 Live 模式。
- 保留原项目单元测试、集成测试及 GitHub Actions 配置。

[系统架构和流程图](README.md#how-the-system-works) · [演示步骤](docs/demo-walkthrough.md)

## 项目边界

模拟供应商、预订与支付；会话及演示检查点保存在内存中。原始数据采用固定日期。本次整理未完成运行验证，也没有线上部署。公开前须确认团队与课程政策允许。
