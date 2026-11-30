# vRule

> 基于 `Java` 的智能风控规则决策引擎 —— 业务线、场景、分流器、策略集、规则、产品、数据源按「分层」组织，让策略配置与运行情况一目了然。

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./LICENSE)
[![JDK](https://img.shields.io/badge/JDK-21-orange.svg)]()
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.16-brightgreen.svg)]()
[![Vue](https://img.shields.io/badge/Vue-3-42b883.svg)]()
[![MCP](https://img.shields.io/badge/MCP-Supported-7c3aed.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)]()

<details>
<summary>目录</summary>

- [适用场景](#适用场景)
- [核心能力](#核心能力)
- [系统架构](#系统架构)
- [快速开始](#快速开始)
- [工程结构](#工程结构)
- [MCP 服务](#mcp-服务)
- [文档导航](#文档导航)
- [常见问题](#常见问题)
- [技术栈](#技术栈)
- [贡献指南](#贡献指南)
- [License](#license)

</details>

## 适用场景

- **现金贷 / 消费分期**：准入、额度、利率、账期一体化配置，策略结果直接落地为产品参数
- **信用卡与信用付**：授信审批、额度调整、交易拦截等场景的策略编排
- **反欺诈**：设备、行为、名单等多维特征组合判定，命中后可自动处置
- **电商与本地生活**：营销风控、异常订单与异常账号识别
- **AI 辅助运营**：通过 MCP 让 AI 客户端直接查询与维护规则，而非只能读文档

## 核心能力

| 能力域 | 关键功能 | 价值 |
| --- | --- | --- |
| 规则编排 | 规则、规则集、规则树、策略集、分流器 | 从单条规则到场景级策略的完整编排，支持串行与并行 |
| 产品配置 | 额度、利率、账期、自定义、动态额度、动态账期 | 策略结果直接产出用户可见的产品参数 |
| 特征与模型 | SQL 特征、模型平台 | 特征与模型均可先试算、验证后再上线 |
| 数据接入 | 数据源、数据源分类（`Python` / `HTTP` / 决策集 / 评分卡 / 自定义 `HTTP`） | 屏蔽数据来源差异，统一为可引用字段 |
| 名单与处置 | 名单管理、处置动作管理 | 命中后自动执行入名单、通知、人工审核等动作 |
| 发布与监控 | 发布 `DIFF`、一键发布/回滚、流量重放、自动化测试、场景监控、请求可视化、`DAG`、操作日志 | 变更可对比、可回滚，效果可度量 |
| AI 与集成 | AI 密钥管理、MCP 服务、标签插件、自动入黑、白名单、流程标记 | 用标准协议把引擎能力开放给 AI 客户端 |

## 系统架构

![系统架构](./images/struct.png)

图注：自上而下依次为业务线、场景、分流器、策略集、规则、产品与数据源。分流器通过准入策略集判断是否进入，再由风控策略集产出引擎结果与产品结果，数据源与特征为规则提供判定依据。

## 快速开始

**1. 环境要求**

| 组件 | 版本要求 |
| --- | --- |
| JDK | 21 |
| Spring Boot | 3.5.16 |
| MySQL | 8.x |
| Redis | 6.x 及以上 |
| Node.js | >= 20.12.0 |
| pnpm | 10.x |

**2. 初始化数据库**

```bash
mysql -uroot -p -e "CREATE DATABASE IF NOT EXISTS v_rule DEFAULT CHARSET utf8mb4;"
# 再导入表结构 SQL
```

**3. 启动后端**

```bash
cd v_rule
mvn spring-boot:run
# 或
mvn clean package -DskipTests && java -jar target/v_rule.jar
```

默认监听 `http://localhost:8080`，关键配置项：

| 配置 | 默认值 |
| --- | --- |
| 服务端口 | `8080` |
| MySQL | `jdbc:mysql://localhost:3306/v_rule`，账号 `root` |
| Redis | `localhost:6379` |

**4. 启动前端控制台**

```bash
cd v_rule-web
pnpm install
pnpm dev
```

默认访问 `http://localhost:8001`。

**5. 完成首条策略**

按以下顺序配置即可跑通一次决策：

```
业务线 → 数据源 → 特征 / 模型 → 规则 → 策略集 → 分流器 → 产品
```

> 完整部署与配置说明见 [部署文档](./deploy.md)。

## 工程结构

| 模块 | 职责 | 启动方式 |
| --- | --- | --- |
| `v_rule` | 后端决策引擎，提供规则执行、配置管理与全部 `REST` 接口 | `mvn spring-boot:run`（`:8080`） |
| `v_rule-web` | 前端控制台，基于 `Vue 3` + `Element Plus`，承载全部可视化配置 | `pnpm dev`（`:8001`） |
| `v_rule-mcp` | MCP 服务，以 `STDIO` 对外暴露引擎能力，需配合 AI 密钥使用 | `java -jar v-rule-mcp-0.0.1-SNAPSHOT.jar` |

调用关系：`v_rule-web` 与 `v_rule-mcp` 都通过 `HTTP` 访问 `v_rule`；其中 `v_rule-mcp` 需先用 AI 密钥换取访问令牌。

## MCP 服务

`vRule` 提供独立的 MCP 服务，把规则引擎能力以 `Model Context Protocol` 暴露给 AI 客户端。

- 认证：使用 AI 密钥（`vk_` 开头）调用 `POST /user/mcp/login` 换取令牌，失效自动重登一次
- 规模：117 个工具（55 只读 / 58 写 / 4 高风险），默认注册 113 个
- 授权：只读、写、高风险三级，各级由「总开关 + 操作白名单」控制，未放行工具不注册

<details>
<summary>客户端配置示例</summary>

```json
{
  "mcpServers": {
    "v-rule": {
      "command": "java",
      "args": ["-jar", "<绝对路径>/v-rule-mcp-0.0.1-SNAPSHOT.jar"],
      "env": {
        "VRULE_BASE_URL": "http://localhost:8080",
        "VRULE_KEY": "vk_你的密钥"
      }
    }
  }
}
```

</details>

> 密钥生成与白名单配置见 [AI 密钥管理](./ai_key.md)。

## 文档导航

在线文档：**https://truerule.github.io/v_rule-doc/**

<details>
<summary>展开全部章节</summary>

| 章节 | 说明 |
| --- | --- |
| [系统管理](./line.md) | 业务线、场景、用户与权限、[名单管理](./list_manage.md)、[处置动作管理](./result_action.md)、[AI 密钥管理](./ai_key.md) |
| [数据管理](./data_source.md) | 数据源与数据源分类（`Python`、`HTTP`、决策集、评分卡、自定义 `HTTP`） |
| [策略](./rule.md) | [规则](./rule.md)、[规则集](./rule_set.md)、[规则树](./rule_tree.md)、[策略集](./strategy.md)、[分流器](./divide.md) |
| [产品](./limit.md) | [额度](./limit.md)、[利率](./interest.md)、[账期](./period.md)、[自定义](./custom.md)、[动态额度](./dynamic_limit.md)、[动态账期](./dynamic_period.md) |
| [特征与模型](./feature_sql.md) | [SQL 特征](./feature_sql.md)、[模型平台](./model.md) |
| [发布与监控](./deploy.md) | [部署](./deploy.md)、[DAG](./dag.md)、[场景监控](./scene_monitor.md)、[请求可视化](./req.md)、[流量重放](./rerun.md)、[自动化测试](./autotest.md)、[操作日志](./operation_log.md) |
| [接口文档](./api.md) | 引擎对外接口说明 |
| [常见问题](./question.md) | 配置与使用中的高频问题 |

</details>

## 常见问题

<details>
<summary>前端启动后接口报 404 或无响应？</summary>

先确认后端 `v_rule` 已在 `8080` 启动；前端请求统一走 `/api` 前缀，代理目标需指向后端地址。
</details>

<details>
<summary>MCP 客户端看不到某个工具？</summary>

工具采用默认拒绝策略，未在白名单中的工具不会注册，客户端无法发现；高风险（D 级）工具默认关闭，需同时打开总开关并加入白名单。
</details>

<details>
<summary>SQL 特征保存报「SQL 参数与特征依赖字段检查异常」？</summary>

`SQL` 中的 `#{参数名}` 占位符必须与「依赖数据源」中配置的字段名完全一致，多一个或少一个都会校验失败。
</details>

## 技术栈

| 层次 | 选型 |
| --- | --- |
| 后端 | `Java 21`、`Spring Boot 3.5.16`、`MyBatis-Plus`、`MySQL`、`Redis` |
| 前端 | `Vue 3`、`Element Plus`、`Vben Admin`、`pnpm` |
| AI 集成 | `Spring AI`、`Model Context Protocol`（`STDIO`） |
| 文档 | `Docsify` |

## 贡献指南

1. 提交前请确保功能与文档保持一致，新增能力需同步更新对应 `md` 并在 `_sidebar.md` 注册
2. 代码遵循现有目录结构与命名习惯，提交信息保持语义清晰
3. 欢迎通过 Issue 反馈问题、通过 Pull Request 贡献改进

## License

本项目基于 [Apache License 2.0](./LICENSE) 开源。

## 作者

[vgbhfive](https://blog.vgbhfive.com) · vgbhfive@foxmail.com

如果 `vRule` 对你有帮助，欢迎 Star 支持。
