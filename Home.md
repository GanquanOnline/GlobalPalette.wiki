# GlobalPalette

Nukkit-MOT 组网服的全网自定义物品/方块调色板插件。

玩家经 WaterdogPE_Netease 进服后，客户端会锁定第一次收到的物品调色板。各下游 MOT 如果各自按本机注册顺序从 10000 编号，看起来像“不显示”，实际是串号。本插件不改 MOT / WDPE 源码，也不在转服时重发调色板；它只让每台 MOT 使用同一张编号表。

## 行为

- 组网的每台 MOT 只装本插件 + 同一套三份配置：items.yml、blocks.yml、settings.yml
- 玩家必须先过大厅；大厅按表发出全集
- 其它服按同一张表占号，本机没有的用 ghost 补定义
- 没装本插件时，自定义物品/方块插件必须和现在一模一样工作
- 其它插件只用软依赖，禁止 import 本插件任何类

## 构建

需要 Java 17 和 Maven。

    mvn -q -DskipTests package

产物：target/GlobalPalette.jar

把 jar 放进组网服的 plugins/。首次启动会在 plugins/GlobalPalette/ 生成三份带中文注释的示例。

也可以直接从 [Releases](https://github.com/GanquanOnline/GlobalPalette/releases) 下载自动构建的 jar。

## 安装约定

1. 新物品/新方块：原服注册 -> /gpalette 导出 -> 分别合并进 items.yml / blocks.yml 并分配新编号 -> 只升高 settings.yml 里同一个 注册表版本，三文件成套下发 -> 先更新大厅再更新下游 -> 全服重启
2. 只更下游、不更大厅：客户端永远看不到新物品
3. 大厅必须拥有全集（本插件 ghost 即可，不必装齐玩法 jar）
4. WDPE 默认入口必须是大厅
5. 自定义物品贴图放 WDPE 登录资源包（或 MOT JarPluginResourcePackLoader），登录时一次发齐，不跟转服走
6. 不组网的服不要装本插件，自定义物品保持原注册方式
7. 全网必须同一套三文件；统一 格式版本、注册表版本 只存在于 settings.yml
8. 以后云端更新必须三份成套下发，禁止只更其中一个导致设置与注册表分裂

## 配置

文件名是英文，键名是中文。版本号、严格模式和下一个编号只允许出现在 settings.yml。

items.yml：

    物品:
      survival:coin:
        物品编号: 10001
        来源插件: economy
        种类: 普通
        显示名: 金币
        贴图: coin
        创造栏分类: 物品
        组件模式: true
        定义文件: items/survival_coin.snbt

blocks.yml：

    方块:
      lobby:portal:
        方块编号: 10000
        来源插件: lobby
        显示名: 传送门
        定义文件: blocks/lobby_portal.snbt

settings.yml：

    格式版本: 1
    注册表版本: "1.0.0"
    物品严格模式: true
    方块严格模式: true
    下一个物品编号: 10200
    下一个方块编号: 10050
    启用: false
    云端地址: ""
    检查间隔秒: 3600
    启动时检查: true
    自动应用: false
    当前校验和: ""

加载失败、格式版本不认识、或把版本字段写回物品/方块表，都会明确报文件名/字段名并拒启。

## 命令

主命令：/gpalette
权限：globalpalette.command，默认 op / 控制台。

| 子命令 | 别名 | 作用 |
|---|---|---|
| 导出 | dump | 分别导出本机实际物品表、方块表，不带版本号 |
| 审计 | audit | 打印缺失 / 多余 / ID 冲突 |
| 校验和 | hash | 输出统一格式版本、注册表版本、物品+方块合并指纹 |
| 检查更新 | check | 走更新扩展点；未启用时中文提示 |
| 重载 | reload | 只重载 settings.yml 的开关、地址、间隔 |

格式版本、注册表版本、两个严格模式、两个下一个编号，或 items.yml / blocks.yml 的任何编号变更，必须重启。有玩家在线改编号会直接拒绝。

## 生命周期

1. onLoad：读三份配置、校验、预占物品编号和方块编号
2. 其它插件照常注册真物品/真方块
3. 全部 STARTUP 插件 enable 后、closeRegistry() 前补 ghost 方块
4. 全部插件 enable 后的下一 tick 补 ghost 物品，并做审计
5. 严格模式失败停服；非严格模式警告并 dump 差额-物品.yml / 差额-方块.yml

## 不装本插件时

不占号，不补 ghost，不做审计。自定义物品/方块继续由 Nukkit-MOT 从 10000 按本机注册顺序自己分配。单机服和测试服可以不装。

## 已知限制

- 不改 Nukkit-MOT / WaterdogPE 源码
- 不转服重发 ItemComponentPacket
- 不在 WDPE 侧重写物品 runtimeId
- 当前不实现真正的联网覆盖
- ghost 只保证客户端认识 identifier 和编号，不执行原玩法

更细的对接步骤、schema 和云端清单预留见 [对接文档](对接文档)。

已对照 Nukkit-MOT 与 WaterdogPE_Netease 的公开实现编写。目标 API：1.0.0 / cn.nukkit:Nukkit:MOT-SNAPSHOT。

## 相关链接

- 仓库：[GanquanOnline/GlobalPalette](https://github.com/GanquanOnline/GlobalPalette)
- 对接文档：[对接文档](对接文档)
- Releases：[github.com/GanquanOnline/GlobalPalette/releases](https://github.com/GanquanOnline/GlobalPalette/releases)
