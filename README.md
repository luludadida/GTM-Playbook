# GTM Playbook

> 从 0→1、1→10、10→100，系统掌握汽车、机器人、智能硬件行业的 Go-To-Market 操盘方法。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-blue.svg)](./CONTRIBUTING.md)
[![Roadmap](https://img.shields.io/badge/roadmap-active-orange.svg)](./ROADMAP.md)

## 这是什么

`GTM Playbook` 不是一本静态知识手册，而是一套可复用的 GTM 操盘系统。

它服务三类人：

- **入门者**：从零理解 GTM 到底在做什么
- **从业者**：独立完成市场洞察、定位、上市方案、首销复盘
- **操盘手 / 管理者**：建立跨部门协同、资源配置、生命周期复盘和组织节奏

适用行业：

- 汽车
- 机器人
- 智能硬件

---

## 你能在这个仓库里得到什么

### 1. 方法论底座
- BLM：看清战略、市场与业务设计
- DSTE：把战略打到执行、监控与改进
- 生命周期 Gate Review：从立项到复盘的关键门径

### 2. 实战模板
- 市场洞察模板
- 用户画像模板
- 信息屋模板
- 定位与传播模板
- Launch Plan 模板
- GR7 / GR10 复盘模板

### 3. 行业化打法
- 汽车：车型上市、配置节奏、门店协同、试驾与交付
- 机器人：场景验证、样板客户、行业方案、渠道共建
- 智能硬件：首发节奏、电商投放、渠道铺货、DTC 增长

### 4. 练习与案例
- 从概念题到上市方案题
- 从单产品首销到生命周期复盘
- 覆盖汽车、机器人、智能硬件的案例骨架

---

## 学习路径

### 0 → 1：看懂 GTM
适合刚接触 GTM 的同学。

目标：
- 明白 GTM 的定义、职责与边界
- 分清 GTM、产品、市场、销售之间的关系
- 会读一份基本的上市方案

建议顺序：
1. [什么是 GTM](./docs/00-what-is-gtm.md)
2. [GTM 核心职责](./docs/01-core-responsibilities.md)
3. [GTM vs PM vs Marketing vs Sales](./docs/02-gtm-vs-pm-vs-marketing-vs-sales.md)
4. [BLM 总览](./frameworks/blm/overview.md)
5. [DSTE 总览](./frameworks/dste/overview.md)
6. [GR1/GR2 生命周期门径](./frameworks/lifecycle/gr1-gr2.md)

### 1 → 10：独立做一套上市方案
适合产品营销、商业策略、GTM 经理、行业分析师。

目标：
- 独立完成市场洞察、用户画像、定位、信息屋
- 输出渠道、传播、销售赋能与上市节奏方案
- 能组织首销复盘

建议顺序：
1. [市场洞察 Playbook](./playbooks/0-to-1/market-insight-playbook.md)
2. [用户画像 Playbook](./playbooks/0-to-1/user-persona-playbook.md)
3. [价值主张 Playbook](./playbooks/0-to-1/value-proposition-playbook.md)
4. [产品信息屋](./playbooks/1-to-10/product-information-house.md)
5. [渠道策略](./playbooks/1-to-10/channel-strategy-playbook.md)
6. [传播策略](./playbooks/1-to-10/communication-strategy-playbook.md)
7. [销售赋能](./playbooks/1-to-10/sales-enablement-playbook.md)
8. [上市运营](./playbooks/1-to-10/launch-operations-playbook.md)
9. [首销复盘](./playbooks/1-to-10/initial-sales-review.md)

### 10 → 100：成为真正的操盘手
适合管理者、业务负责人、增长负责人、创业团队。

目标：
- 形成多产品、多区域、多渠道的操盘方法
- 建立资源分配、经营节奏、QBR 与复盘机制
- 让经验沉淀成组织资产

建议顺序：
1. [组合式 GTM 策略](./playbooks/10-to-100/portfolio-gtm-strategy.md)
2. [区域运营](./playbooks/10-to-100/regional-operations.md)
3. [资源配置](./playbooks/10-to-100/resource-allocation.md)
4. [组织节奏与 QBR](./playbooks/10-to-100/org-rhythm-and-qbr.md)
5. [生命周期优化](./playbooks/10-to-100/lifecycle-optimization.md)
6. [GR10 复盘系统](./playbooks/10-to-100/gr10-retrospective-system.md)

---

## 仓库导航

```text
.
├── docs/                 # GTM 基础认知
├── frameworks/           # BLM / DSTE / 生命周期方法论
├── playbooks/            # 按阶段拆解的操盘动作手册
├── templates/            # 可直接复用的模板
├── cases/                # 行业案例骨架
├── exercises/            # 练习题与训练营任务
├── tools/                # 术语表、指标字典、会议节奏
└── .github/              # Issue / PR 模板
```

重点入口：
- [快速上手指南](./docs/99-getting-started.md)
- [案例索引](./cases/README.md)
- [模板索引](./templates/README.md)
- [GitHub 仓库发布建议](./docs/github-repo-metadata.md)

---

## 推荐使用方式

### 个人学习
按 `0→1 → 1→10 → 10→100` 的顺序学习，每读完一个模块，就完成对应练习。

### 团队共建
把 `templates/` 当作统一模板库，把 `cases/` 当作案例资产库，把 `playbooks/` 当作 SOP。

### 面试 / 转岗
优先吃透这几部分：
- `docs/`
- `frameworks/lifecycle/`
- `templates/product-information-house-template.md`
- `templates/gr7-review-template.md`

### 创业公司内部落地
建议直接从这四个文件开始二次开发：
- `templates/market-insight-template.md`
- `templates/product-positioning-template.md`
- `templates/launch-plan-template.md`
- `templates/gr10-retrospective-template.md`

---

## 首批最值得完成的内容

- [ ] 完善 README 的中英文版本
- [ ] 每个模板补 1 个真实示例
- [ ] 增加汽车 / 机器人 / 智能硬件三行业对比图
- [ ] 补齐 GR3、GR4、GR7、GR10 的评审清单
- [ ] 新增 “GTM 面试 50 题” 模块
- [ ] 新增 “从行业分析师转型 GTM” 路径

详见：[ROADMAP](./ROADMAP.md)

---

## 贡献方式

欢迎用以下方式参与：
- 提交案例
- 补充模板
- 修正文档
- 增加行业打法
- 增加面试题、练习题、评分标准

请先阅读：[CONTRIBUTING.md](./CONTRIBUTING.md)

---

## Repo Description / Topics

> 便于你在 GitHub 创建仓库时直接复制。

**Description**

```text
An open-source GTM playbook for automotive, robotics, and smart hardware: from market insight and positioning to launch operations, sales enablement, and lifecycle reviews.
```

**Topics**

```text
gtm go-to-market product-marketing growth strategy automotive robotics smart-hardware launch playbook business-strategy lifecycle operations sales-enablement
```

---

## License

MIT License. See [LICENSE](./LICENSE).
