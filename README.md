

# qiandao

`qiandao` 是一个面向 Minecraft Java Edition 的 Fabric 服务器功能模组，提供每日签到、在线时长奖励、内部货币、配置化商店、称号与称号效果，以及按玩家独立保存的云端储存。所有会影响奖励、余额、物品和权限的操作都由服务器校验并持久化。

## 快速开始

1. 在服务器与每位玩家的客户端安装相同版本的 `qiandao`、Fabric Loader 与 Fabric API。
2. 启动服务器一次，让模组生成 `config/qiandao-rewards.json`、`config/qiandao-shop.json`、`config/qiandao-titles.json`、`config/qiandao-title-effects.json` 和 `config/qiandao-cloud-storage.json`。
3. 按需编辑这些服务器端配置文件，并使用 `/qiandao reload` 重新加载，无须重启服务器。
4. 玩家使用 `/qiandao` 打开签到日历，使用 `/qiandao online` 领取在线时长奖励，使用 `/qiandao shop` 消费货币；拥有云端储存权限的玩家使用 `/qiandao storage` 管理自己的物品。

## 功能

- **签到系统**：5×9 月历界面，支持每日签到、名次显示、连续天数统计；首次签到全服广播。
- **在线时长奖励**：每日按档位累计在线时间并领取奖励，三档奖励每日可各领一次。
- **内部货币**：签到奖励、月度里程碑、在线时长奖励和商店消费共享同一货币余额。
- **配置化商店**：最多两页、45 个商品槽，支持普通物品和完整 NBT 堆叠；购买由服务器校验并掉落物品。
- **称号系统**：管理员授予称号，玩家自行选择佩戴；普通、稀有、传说三级分别显示于聊天、Tab 列表和头顶。
- **称号效果**：称号可关联药水效果、属性修正、移动粒子和自定义权限；每个玩家可独立开关效果。
- **云端储存**：每名玩家 1 页免费储存，解锁第 2 页需支付内部货币；物品和余额跨服保留。
- **服务端持久化**：使用世界 `SavedData` 保存签到、货币和云端储存，重启后数据不丢失。

## 运行环境

| 组件 | 版本要求 |
| --- | --- |
| Minecraft Java Edition | `1.21.11` |
| Fabric Loader | `0.19.3` 或更高 |
| Fabric API | `0.141.6+1.21.11` 或兼容更新 |
| Java | `21` 或更高 |

**双端模组**：服务器和所有连接的客户端必须安装相同版本的 `qiandao` 与兼容的 Fabric API；版本不匹配时无法正常连接或打开界面。

## 安装

1. 为目标实例安装 Java 21、Fabric Loader 和 Fabric API。
2. 从 `build/libs/` 获取 `qiandao-<版本>.jar`，或按[构建](#构建)章节自行编译。
3. 将 JAR 同时放入服务器和客户端的 `mods/` 目录。
4. 启动服务器和客户端，确认日志出现 `qiandao initialized` 且没有依赖错误。

首次启动后，模组会在服务器 `config/` 目录自动创建默认配置文件：`qiandao-rewards.json`、`qiandao-shop.json`、`qiandao-titles.json`、`qiandao-title-effects.json` 和 `qiandao-cloud-storage.json`。

## 配置总览

| 文件 | 用途 |
| --- | --- |
| `config/qiandao-rewards.json` | 每日签到、月度里程碑和在线时长奖励的货币数量 |
| `config/qiandao-shop.json` | 商店商品、物品数据、价格与页面槽位 |
| `config/qiandao-titles.json` | 称号定义与玩家所有权、佩戴状态、效果开关 |
| `config/qiandao-title-effects.json` | 称号可引用的药水、属性、粒子和权限效果 |
| `config/qiandao-cloud-storage.json` | 云端储存扩展价格与页数上限 |

编辑后执行 `/qiandao reload` 即可刷新，无需重启；称号显示与效果会立即更新，商店和云端储存的新配置在重新打开界面后生效。

## 玩家使用

### 打开签到界面

执行以下任一命令（由玩家执行）：

```
/qiandao /qiandao open /checkin
```

### 在线时长奖励

```
/qiandao online /qiandao online rewards /checkin online
```

### 完成签到

打开界面后点击今天的日期槽位。成功签到后槽位变为附魔书，显示当天名次并发放奖励。重复点击不会重复签到。

### 查看今日记录

点击签到界面底部的时钟图标打开记录界面。记录按签到时间排序，每页 45 条，显示玩家头像、名次和时间。悬停头像可查看详细信息。

### 云端储存

需拥有 `qiandao:cloud_storage` 权限或管理员权限：

```
/qiandao storage /cloudstorage /cstorage
```

默认 1 页免费，解锁第 2 页需支付配置的价格。界面为 54 格存储，最后一行是功能栏。

## 奖励配置

文件：`config/qiandao-rewards.json`

```json
{
  "dailyCoins": 100,
  "monthlyRewards": {
    "5": 500, "10": 1000, "15": 2000, "25": 5000
  },
  "onlineTimeRewards": [
    { "minutes": 30, "coins": 50 },
    { "minutes": 60, "coins": 100 },
    { "minutes": 120, "coins": 250 }
  ]
}
```

- `dailyCoins`：每次签到奖励
- `monthlyRewards`：本月累计签到天数对应的里程碑奖励
- `onlineTimeRewards`：在线时长档位（必须恰好 3 个，按分钟升序）

修改后执行 `/qiandao reload`。

## 商店配置

文件：`config/qiandao-shop.json`

根节点为商品数组：

```json
[
  {
    "index": 0,
    "item": "minecraft:diamond",
    "count": 1,
    "price": 20
  }
]
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `index` | 是 | 全局槽位编号，`0-44` 为第一页，`45-89` 为第二页 |
| `item` | 普通写法必填 | Minecraft 物品注册 ID |
| `count` | 普通写法必填 | 购买数量，正整数 |
| `price` | 是 | 价格，非负整数 |
| `components` | 否 | Minecraft 1.21.11 物品组件字符串 |
| `nbt` | 否 | 完整物品堆叠 SNBT；设置后优先使用 |

编辑后执行 `/qiandao reload`。

## 权限

云端储存使用权限节点：

```
qiandao:cloud_storage
```

管理员（权限等级 2）默认拥有。普通玩家需通过权限系统或称号效果授予。称号效果示例：

```json
{
  "cloud_storage_access": {
    "name": "云端储存权限",
    "type": "PERMISSION",
    "permission": "qiandao:cloud_storage",
    "display": "§b可使用云端储存"
  }
}
```

## 称号

称号独立于货币奖励，管理员负责授予与回收，玩家自行选择佩戴。

### 使用称号

```
/qiandao title /title
```

界面每页显示最多 45 个已解锁称号，点击佩戴或卸下。

### 稀有度显示

| 稀有度 | 聊天 | 玩家列表 | 头顶名称 |
| --- | --- | --- | --- |
| `common` | ✓ | ✗ | ✗ |
| `rare` | ✓ | ✓ | ✗ |
| `legendary` | ✓ | ✓ | ✓ |

### 称号效果

称号的显示与效果是独立状态。玩家可点击底栏染料图标开关效果；关闭后仍显示称号，但不应用药水、属性、粒子和权限效果。

效果类型包括 `POTION`（药水）、`ATTRIBUTE`（属性）、`PARTICLE`（粒子）和 `PERMISSION`（权限）。

### 称号配置

文件：`config/qiandao-titles.json`

```json
{
  "titles": [
    {
      "id": "geologist",
      "display": "§7[§r地质学家§7] §r",
      "rarity": "common",
      "effects": ["health_2"],
      "tooltip": ["§7佩戴效果：", "§c♥ 生命上限 +4"]
    }
  ],
  "players": {}
}
```

### 称号效果配置

文件：`config/qiandao-title-effects.json`

```json
{
  "speed_1": {
    "name": "速度 I",
    "type": "POTION",
    "effect": "minecraft:speed",
    "amplifier": 0,
    "duration": -1,
    "display": "§a移动速度提升 20%"
  }
}
```

### 称号命令

授予：`/qiandao title give <玩家> <称号ID>`
回收：`/qiandao title remove <玩家> <称号ID>`

## 命令

### 玩家命令

| 用途 | 命令 |
| --- | --- |
| 签到界面 | `/qiandao`、`/checkin` |
| 在线奖励 | `/qiandao online` |
| 商店 | `/qiandao shop` |
| 称号界面 | `/qiandao title`、`/title` |
| 云端储存 | `/qiandao storage`、`/cloudstorage` |
| 查询余额 | `/qiandao balance`、`/money`、`/balance` |

### 管理员命令

| 用途 | 命令 |
| --- | --- |
| 查询玩家余额 | `/qiandao balance <玩家>` |
| 增加余额 | `/qiandao add <玩家> <数量>` |
| 扣除余额 | `/qiandao remove <玩家> <数量>` |
| 清除今日签到 | `/qiandao clear` |
| 重载配置 | `/qiandao reload` |

## 数据与备份

| 数据 | 位置 |
| --- | --- |
| 签到、余额、在线时长 | `<世界目录>/data/qiandao_data.dat` |
| 云端储存物品 | `<世界目录>/data/qiandao_cloud_storage.dat` |
| 称号配置 | `config/qiandao-titles.json` |
| 称号效果配置 | `config/qiandao-title-effects.json` |
| 云端储存配置 | `config/qiandao-cloud-storage.json` |

迁移前停止服务器并备份上述文件。只备份配置文件不会保留签到历史、余额或储存物品。

## 常见问题

**命令没有打开界面**：命令必须由玩家执行，确认服务端和客户端都安装了本模组和 Fabric API。

**奖励配置没有生效**：确认编辑的是服务器端配置文件，JSON 格式有效，执行 `/qiandao reload`。

**商店没有商品**：确认 `index` 不重复，物品 ID 可被解析；错误商品会使商店临时禁用。

**称号效果不生效**：确认已佩戴称号且效果开关开启，配置文件中的效果 ID 必须一致。

**重启后数据消失**：确认使用原来的世界目录；恢复 `data/qiandao_data.dat` 和 `data/qiandao_cloud_storage.dat`。

## 构建

项目使用 Gradle Wrapper，无需单独安装 Gradle：

```bash
# Linux/macOS
./gradlew build

# Windows
.\gradlew.bat build
```

产物位于 `build/libs/`：`qiandao-<版本>.jar` 为可安装模组，`qiandao-<版本>-sources.jar` 为源码。

## 项目结构

```
src/main/java/dev/modmind/qiandao/
├── ModMindEntry.java              # 初始化、命令注册、签到提醒
├── ModMindClient.java             # 客户端 GUI 注册
├── CheckinData.java               # SavedData、签到统计与余额
├── CheckinRewardConfig.java       # 奖励配置读取
├── CheckinRewardService.java      # 每日及月度奖励发放
├── OnlineTimeRewardService.java   # 在线时长累计与奖励
├── OnlineTimeRewardScreenHandler.java
├── OnlineTimeRewardScreen.java
├── ShopConfig.java                # 商店配置解析
├── ShopScreenHandler.java         # 商店菜单与购买校验
├── ShopScreen.java
├── CloudStorageConfig.java        # 云端储存配置
├── CloudStorageData.java          # 云端储存 SavedData
├── CloudStorageScreenHandler.java # 储存菜单与翻页
├── CloudStorageScreen.java
├── CheckinScreenHandler.java      # 签到菜单
├── CheckinScreen.java             # 签到界面渲染
├── CheckinRecordsScreenHandler.java # 记录分页
├── CheckinRecordsScreen.java      # 记录界面渲染
├── LegacyTitleText.java           # 传统颜色代码解析
├── TitleConfig.java               # 称号定义与玩家数据
├── TitleDisplayService.java       # 聊天、Tab、头顶称号显示
├── TitleEffectConfig.java         # 称号效果配置
├── TitleEffectService.java        # 效果应用与移除
├── TitleRarity.java               # 稀有度定义
├── TitleScreenHandler.java        # 称号菜单
├── TitleScreen.java               # 称号界面渲染
└── mixin/
    ├── ServerPlayerPermissionMixin.java      # 称号权限混入
    ├── ServerPlayerTabListMixin.java         # Tab 列表称号显示
    └── client/PlayerNameTagMixin.java        # 头顶传说称号
```

## 许可证

本项目使用 [MIT License](LICENSE) 发布。