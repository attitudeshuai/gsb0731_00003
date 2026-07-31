# 项目：卡牌构筑 Roguelike 地牢探险

## 项目概述

构建一个单人卡牌构筑（Deck-Building）Roguelike 地牢探险游戏。玩家选择角色后进入随机生成的地图，沿路径选择前进节点（战斗/商店/休息/随机事件），通过回合制卡牌战斗击败敌人、获取新卡牌和遗物来构筑牌组。每局游戏过程支持中途存档与读档，死亡后根据进度计算积分进入排行榜。全部游戏逻辑在后端运算，前端仅负责渲染展示。

## 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | Vue 3 + TypeScript + Vite + Pinia |
| UI 渲染 | CSS 动画 + SVG 图标（自研卡牌/地图组件） |
| 后端 | Java 17 + Spring Boot 3.x + Maven |
| 数据库 | MySQL 8.0 |
| 持久层 | Spring Data JPA (Hibernate) |
| 通信 | RESTful API（无 WebSocket） |

## 核心功能模块

### 1. 用户系统
- 用户注册/登录（JWT 认证）
- 个人中心：历史对局、胜率、最高分、解锁进度

### 2. 角色系统
- 初始可选 3 个角色，各有不同的初始牌组和血量
- 角色特殊能力（被动技能），如：每回合多抽 1 张牌、战斗后回血等
- 更多角色通过达成特定成就解锁

### 3. 地图生成
- 每局随机生成多层地图（3 层，每层 6-8 个节点）
- 节点类型：普通战斗、精英战斗、商店、休息点、随机事件、Boss
- 路径选择：从底部出发，每层只能选择相邻上层节点前进
- 每层终点为 Boss 战

### 4. 卡牌系统
- 攻击牌：造成伤害（含基础攻击、连击、穿透等）
- 技能牌：加护甲、抽牌、加能量、上 Buff/Debuff
- 能力牌：本场战斗永久生效的被动效果
- 每张卡有费用（0-3 点能量）、稀有度（普通/罕见/稀有）
- 初始牌组约 10 张，战斗奖励选牌、商店购牌扩充

### 5. 回合制战斗
- 每回合玩家获得 3 点能量
- 手牌上限 10 张，每回合抽 5 张（可被能力牌/遗物影响）
- 出牌消耗能量，回合结束弃掉手牌，重新抽牌
- 敌人有意图提示（下回合将攻击/防御/强化）
- 护甲在回合开始时清零（保留机制除外）
- 战斗胜利获得金币 + 选牌奖励（3 选 1）

### 6. 遗物系统
- 遗物提供全局被动加成（如：初始手牌+1、战斗后回血、金币加成等）
- 获取途径：精英/Boss 掉落、商店购买、随机事件
- 遗物效果叠加

### 7. 商店与事件
- 商店：花金币买卡牌、遗物、药水，也可删牌
- 随机事件：多选一决策，可能获得/失去卡牌、遗物、金币、血量

### 8. 存档与排行榜
- 每层结束后自动存档（仅保留最近一局）
- 手动读档从最近存档继续
- 通关后结算分数（血量剩余、金币、遗物数量加权）
- 全服排行榜：最高分、通关次数、连胜纪录

## 数据库核心表设计

```
users              - 用户表
characters         - 角色定义表（名称、初始血量、初始牌组、被动技能）
cards              - 卡牌定义表（名称、类型、费用、稀有度、效果描述、数值）
relics             - 遗物定义表（名称、稀有度、效果描述、数值）
enemies            - 敌人定义表（名称、类型、血量、行动模式 JSON）
events             - 随机事件定义表（描述、选项、结果 JSON）
user_unlocks       - 用户解锁表（角色/成就）
game_saves         - 存档表（用户、角色、当前层、地图 JSON、牌组 JSON、遗物 JSON、血量、金币）
leaderboard        - 排行榜表（用户、分数、通关层数、日期）
```

## 关键约束

- 全部游戏逻辑（战斗结算、随机数、卡牌效果）必须在后端 Spring Boot 中运算，前端仅做状态展示
- 游戏随机性必须使用后端 `SecureRandom` 并传入种子，保证存档读档后随机序列一致
- 卡牌/遗物/敌人/事件的数值配置全部存储在 MySQL 中，前端通过 API 获取
- 地图生成算法在后端实现，以 JSON 返回节点图结构
- 存档以 JSON 快照形式存储于 `game_saves` 表，读档时完整恢复状态
- 后端 API 必须符合 RESTful 规范
- 所有日期时间字段使用 UTC 存储

## Docker 要求

项目必须提供完整的 Docker 化部署方案，使用 `docker-compose.yml` 编排以下服务：

| 服务 | 说明 |
|------|------|
| `mysql` | MySQL 8.0，数据持久化到 named volume，预置全部游戏数据 |
| `backend` | Spring Boot 应用，多阶段 Dockerfile 构建 |
| `frontend` | Vue 前端，多阶段构建 + Nginx 托管 |

### docker-compose.yml 结构要求

```
project-root/
├── docker-compose.yml          # 根级编排文件
├── Dockerfile.backend           # 后端多阶段构建
├── Dockerfile.frontend          # 前端多阶段构建
├── nginx/
│   └── default.conf             # 前端 Nginx 配置（API 代理到 backend）
├── mysql/
│   └── init.sql                 # 建库建表 + 预置角色/卡牌/遗物/敌人/事件数据
└── .dockerignore
```

### 约束

- 后端 Dockerfile 必须使用多阶段构建（Maven 构建阶段 + JRE 运行阶段）
- 前端 Dockerfile 必须使用多阶段构建（Node 构建阶段 + Nginx 运行阶段）
- MySQL 初始化脚本须包含至少 30 张卡牌、10 个遗物、10 种敌人、8 个事件
- `docker-compose up -d` 一键启动全部服务
- 服务间通过 Docker 内部网络通信，不暴露多余端口到宿主机

## .gitignore

```gitignore
# === IDE ===
.idea/
*.iml
.vscode/
*.swp
*.swo
*~

# === Java / Maven ===
target/
*.class
*.jar
*.war
!.mvn/wrapper/maven-wrapper.jar

# === Node / Vue ===
node_modules/
dist/
.vite/
*.local

# === Environment ===
.env
.env.*
!.env.example

# === Docker ===
.dockerignore

# === OS ===
.DS_Store
Thumbs.db
desktop.ini

# === Logs ===
logs/
*.log

# === Temp ===
tmp/
temp/
*.tmp
```
