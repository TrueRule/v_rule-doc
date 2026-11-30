部署上线即将配置完成的策略规则应用于实际线上生产环境，立即响应，无需重启。

#### 字段含义
1. `DIFF`<br>
展示场景当前版本与历史最后一次版本修改内容的【差异点】。差异点主要分为以下几点：
	 - 场景
	 - 分流器
	 - 策略集
	 - 额度产品
	 - 动态额度产品
	 - 利率产品
	 - 账期产品
	 - 动态账期产品
	 - 自定义产品
	 - 规则
	 - 规则集
	 - 规则树
	 - 数据源
	 - 数据源分类

<hr>

#### 列表
待上线列表：
![deploy_will_list](./images/deploy_will_list.png)

已上线列表：
![deploy_history_list](./images/deploy_history_list.png)

#### 上线
上线场景时，需要确认当前上线与历史最后一次上线之间所有修改的【差异点】和填写本次【上线记录说明】。之后在版本回滚时可对照历史上线说明。<br>
场景在上线部署时会使用到业务线配置的 `URL` 参数，由该参数指定场景部署引擎的所在。
![deploy_pass](./images/deploy_pass.png)

#### `DIFF`
仅查看本次场景上线与历史最后一次上线之间所有修改的【差异点】。
![deploy_diff](./images/deploy_diff.png)

#### 回滚
<img src="./images/deploy_rollback.png" width="40%" heigh="50%" />