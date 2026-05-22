# 数据源分级引用规范

供 SKILL.md 查阅。所有论证必须标注数据来源，本文件定义了数据源的分级体系和引用格式。

---

## 分级体系

### T1 — 权威数据源（首选引用）

直接引用，无需额外验证。

| 平台 | 网址 | 覆盖范围 | 适用场景 |
|------|------|----------|----------|
| **FBref** | fbref.com | 球员/球队详细统计、高级指标 | xG、xAG、progressive passes/carries、pressures、SCA/GCA |
| **StatsBomb** | statsbomb.com | 高级数据分析（通过FBref访问） | 事件级数据、定位球分析 |
| **Transfermarkt** | transfermarkt.com | 转会费、球员身价、合同、伤病史 | 转会讨论、薪资对比、伤病数据 |
| **Premier League 官网** | premierleague.com | 官方联赛统计、历史记录 | 联赛排名、进球、助攻等基础统计 |
| **UEFA 官网** | uefa.com | 欧战记录、排名 | 欧冠/欧联数据 |
| **The FA 官网** | thefa.com | 足总杯、社区盾官方记录 | 杯赛历史 |

### T2 — 可靠数据源（推荐引用）

可直接引用，但建议与T1交叉验证。

| 平台 | 网址 | 覆盖范围 | 适用场景 |
|------|------|----------|----------|
| **WhoScored** | whoscored.com | 比赛评分、基础数据、热图 | 单场表现评估、球员对比 |
| **SofaScore** | sofascore.com | 实时评分、详细比赛统计 | 比赛数据速查 |
| **Understat** | understat.com | xG模型、射门地图 | 进攻效率分析 |
| **Swiss Ramble** | @SwissRamble (X/Twitter) | 英超/欧洲俱乐部财务分析 | 财务讨论、营收对比 |
| **Deloitte Football Money League** | deloitte.com | 全球俱乐部营收排名 | 商业规模对比 |
| **CIES Football Observatory** | football-observatory.com | 球员估值、联赛分析 | 市场价值讨论 |
| **Capology** | capology.com | 薪资数据估算 | 工资结构讨论 |

### T3 — 参考数据源（辅助引用）

需标注"据报道"或"参考来源"。

| 平台 | 类型 | 适用场景 |
|------|------|----------|
| **The Athletic** | 深度报道 | 更衣室内幕、战术分析、管理层决策 |
| **arseblog** | 球迷分析 | 球迷视角、比赛复盘 |
| **Arsenal Vision Podcast** | 球迷媒体 | 战术讨论、赛季回顾 |
| **Tifo Football / The Athletic** | 视频分析 | 战术可视化讲解 |
| **David Ornstein** | 转会记者 | 转会/合同的可靠消息来源 |
| **Charles Watts** | 阿森纳跟队记者 | 日常新闻、训练信息 |
| **Amy Lawrence** | 阿森纳历史作家 | 俱乐部历史、温格时代 |

---

## 引用格式规范

### 基本格式

```
[数据内容]（来源平台，赛季/日期）
```

### 示例

```
萨卡在2023-24赛季贡献了16球11助攻（FBref，2023-24英超）

阿森纳2023-24赛季的xG为78.2，联赛第二（Understat，2023-24）

赖斯的转会费为1.05亿英镑（Transfermarkt，2023年7月）

阿森纳2022-23赛季总营收约5.3亿英镑（Swiss Ramble，2023）
```

### 引用规则

1. **每个关键数据点必须标注来源** — 不标注来源的数据不用于论证
2. **优先引用T1来源** — T2用于补充，T3用于佐证
3. **标注赛季/日期** — 数据有时效性，必须明确时间范围
4. **交叉验证** — 关键论点建议同时引用2个以上数据源
5. **承认数据局限** — 如果数据不完整或有争议，明确说明

---

## 常用指标速查

### 进攻指标

| 指标 | 英文 | 含义 | 来源 |
|------|------|------|------|
| 预期进球 | xG (Expected Goals) | 射门质量的量化 | FBref, Understat |
| 预期助攻 | xAG (Expected Assisted Goals) | 关键传球质量 | FBref |
| 射门创造行为 | SCA (Shot-Creating Actions) | 导致射门的行为总数 | FBref |
| 进球创造行为 | GCA (Goal-Creating Actions) | 导致进球的行为总数 | FBref |
| 渐进传球 | Progressive Passes | 向前推进的有效传球 | FBref |
| 渐进持球 | Progressive Carries | 向前推进的有效带球 | FBref |

### 防守指标

| 指标 | 英文 | 含义 | 来源 |
|------|------|------|------|
| 压迫次数 | Pressures | 对持球人施压次数 | FBref |
| 拦截 | Interceptions | 切断传球线路 | FBref |
| 抢断 | Tackles | 直接争抢成功 | FBref |
| 解围 | Clearances | 清除危险区域的球 | FBref |
| PPDA | Passes Per Defensive Action | 允许对手传球次数/防守行为 | FBref |

### 财务指标

| 指标 | 含义 | 来源 |
|------|------|------|
| 净转会支出 | 转会费支出 - 转会费收入 | Transfermarkt |
| 薪资占收入比 | 工资总额 / 总营收 | Swiss Ramble |
| 比赛日收入 | 门票+球场日商业收入 | Deloitte |
| 商业收入 | 赞助+球衣+合作伙伴 | Deloitte |
| EBITDA | 息税折旧摊销前利润 | Swiss Ramble |

---

## 使用指南

### 场景一：回应质疑

优先使用 T1 数据。例如，回应"阿森纳不行了"：
1. FBref 联赛积分和排名趋势（T1）
2. Transfermarkt 转会投入对比（T1）
3. Swiss Ramble 财务健康数据（T2）

### 场景二：球员讨论

混合使用 T1 + T2。例如，讨论萨卡的水平：
1. FBref 进球/助攻/SCA数据（T1）
2. WhoScored 赛季评分（T2）
3. Transfermarkt 身价走势（T1）

### 场景三：产业分析

优先使用 T2 财务数据。例如，评价俱乐部经营：
1. Swiss Ramble 营收/利润分析（T2）
2. Deloitte Football Money League 排名（T2）
3. Transfermarkt 薪资数据（T1）

### 场景四：历史回顾

混合使用所有层级。例如，讲述温格时代：
1. Premier League 官网历史记录（T1）
2. Amy Lawrence 的著作《Invincible》（T3）
3. FBref 历史数据（T1）

---

## 数据时效性提醒

- 球员数据每赛季更新
- 财务数据通常滞后一年（年报发布周期）
- 转会费数据可能因附加条款而不精确（标注"据报道"/"初始费用"）
- 高级指标（xG等）的计算模型因平台而异，引用时标注平台名称
