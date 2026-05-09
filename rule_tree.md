规则树是将多条具有逻辑相关性的【规则】、【规则集】、【规则树】打包在一起的规则集合。在实际业务中，单靠一条、两条规则很难判定风险，需要多维度制定策略规则。

#### 字段含义
1. 联合条件<br>
顾名思义，即将多个判断进行联合，目前仅支持以下两种：
	 - `AND` 表示【与】
	 - `OR` 表示【或】

2. 条件<br>
规则树的条件与规则、规则集的条件由于阈值的关系，其包含的条件很少，目前共支持以下几种：
	 - 等于
	 - 不等于
	 - `in`
	 - `not in`
	 - 空跑

3. 阈值<br>
该阈值表示 `A` 与 `B` 通过联合条件得到的结果与之比较。与结果字段一致，目前共支持以下三种：
	 - `Accept` 通过
	 - `Review` 人审/机审
	 - `Reject` 拒绝

4. 结果<br>
规则结果目前支持以下三种：
	 - `Accept` 通过
	 - `Review` 人审/机审
	 - `Reject` 拒绝

<hr>

#### 列表
![rule_tree_list](./images/rule_tree_list.png)

#### 新增
<img src="./images/rule_tree_create.png" width="50%" heigh="50%" />

![rule_tree_create_1](./images/rule_tree_create_1.png)

规则树支持多层级、多类型、多规则的规则配置。

#### 修改
<img src="./images/rule_tree_update.png" width="50%" heigh="50%" />

![rule_tree_update_1](./images/rule_tree_update_1.png)

#### 详情
<img src="./images/rule_tree_info.png" width="50%" heigh="50%" />

![rule_tree_info_1](./images/rule_tree_info_1.png)
