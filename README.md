# Minecraft-Mod

[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-62b47a)](https://www.minecraft.net/)
[![Fabric](https://img.shields.io/badge/Fabric-0.16.14%2B-dbd0b4)](https://fabricmc.net/)
[![License](https://img.shields.io/badge/License-CC0--1.0-lightgrey)](https://creativecommons.org/publicdomain/zero/1.0/)

一些我的世界（Minecraft）Fabric 模组合集，作者 **lazyfox**。

本仓库以发布构建产物（可直接安装的 `.jar`）为主，每个模组对应一个独立目录，暂不包含 Java 源代码。

## 模组列表

| 模组 | 中文名 | 版本 | 文件 |
| --- | --- | --- | --- |
| [better-catches](better-catches) | 更好的渔获 | 1.20.1-fabric-1.2.4 | `better-catches-1.20.1-fabric-1.2.4.jar` |
| [better-recipes](better-recipes) | 更好的配方 | 1.20.1-fabric-1.1.8 | `better-recipes-1.20.1-fabric-1.1.8.jar` |
| [uncrafting-table](uncrafting-table) | 拆解台 | 1.20.1-fabric-1.2.5 | `uncrafting-table-1.20.1-fabric-1.2.5.jar` |

上表为 **v1.1.0** 发行版包含的最新构建；各模组目录下同时保留历史版本，方便回退。

三个模组均为 **Fabric** 模组，面向 **Minecraft 1.20.1**，且都经过一定程度的游戏平衡调整。

## 环境要求

- Minecraft **1.20.1**
- [Fabric Loader](https://fabricmc.net/use/) **>= 0.16.14**
- [Fabric API](https://modrinth.com/mod/fabric-api)（必需前置）
- Java **17** 或更高版本
- 客户端与服务端通用（`environment: "*"`）

## 安装方法

1. 安装对应 1.20.1 的 Fabric Loader。
2. 将 [Fabric API](https://modrinth.com/mod/fabric-api) 放入 `mods` 文件夹。
3. 下载所需模组的 `.jar` 文件，放入 `.minecraft/mods`（服务端为服务器根目录下的 `mods`）。
4. 启动游戏或服务器即可。

> 模组之间互不依赖，可以单独安装，也可以一起使用。

## 模组详情

### 更好的渔获 · better-catches

> More resources, better catches! —— 更多资源，更好的渔获！

以「捕鱼笼」为核心的钓鱼扩展：放置捕鱼笼后即可自动捕鱼，产出受所处环境与放入的饵料影响。

**主要内容**

- **捕鱼笼（Fish Trap）**：可放置的方块，拥有独立 GUI、饵料槽位与掉落物逻辑，依据所处环境与饵料决定渔获。
- **饵料（Bait）**：放入捕鱼笼以提升渔获，也可用作物与骨粉合成。
- 对原版钓鱼节奏与产出做了平衡调整，避免收益过高。
- 完整的中英文文本（`zh_cn` / `en_us`）。
- 自 **1.2.4** 起精简玩法，移除蠕虫与蠕虫饵料，聚焦捕鱼笼与饵料体系。

**关键配方**

| 物品 | 配方 |
| --- | --- |
| 捕鱼笼 | 木棍 ×4 + 线 ×4 + 铁锭 ×1 |
| 饵料 ×2 | 骨粉 ×4 + 饵料原料 ×4（胡萝卜/马铃薯/甜菜根/发光浆果/甜浆果）+ 面包 ×1 |

### 更好的配方 · better-recipes

> You can have a better recipes! —— 拥有更好的配方！

新增 23 个更贴近原版、更实用的合成与烧炼配方，减少「有材料却做不出」的尴尬。

**新增配方**

| 物品 | 配方 |
| --- | --- |
| 锁链头盔 | 铁链 ×5 |
| 锁链胸甲 | 铁链 ×8 |
| 锁链护腿 | 铁链 ×7 |
| 锁链靴子 | 铁链 ×4 |
| 鞘翅 | 幻翼膜 ×5 + 铁锭 ×2 + 钻石 ×1 |
| 玻璃 | 沙子 / 红沙（高炉烧炼） |
| 石头 | 圆石（高炉烧炼） |
| 灯笼 | 铜锭 ×8 + 火把 ×1 |
| 皮革 | 腐肉 / 鞍（熔炉或烟熏炉） |
| 纸 ×3 | 竹子 ×3 |
| 纸 | 线 ×2 |
| 线 ×2 | 羽毛 ×3 |
| 小麦 | 小麦种子 ×9 |
| 下界合金升级模板 | 钻石 ×7 + 下界合金锭 ×1 + 下界岩 ×1 |
| 开裂的铁砧 | 铁块 ×2 + 铁锭 ×4 |
| 损坏的铁砧 | 铁块 ×1 + 铁锭 ×4 |
| 铁马铠 | 铁锭 ×7 |
| 金马铠 | 金锭 ×7 |
| 钻石马铠 | 钻石 ×7 |

### 拆解台 · uncrafting-table

> Turning waste into treasure —— 变废为宝，这就是拆解台。

新增「拆解台」方块，可将合成好的物品按配方逆向拆解，返还大部分原材料。

**主要内容**

- **拆解台（Uncrafting Table）**：工作台风格的方块，拥有独立 GUI。
- 按原配方逆向拆解，返还材料，并可通过「上一个 / 下一个配方」按钮在多个可用配方间切换。
- 拆解需要消耗**经验值**，界面会显示具体消耗（`消耗经验: N 点`），以维持游戏平衡。
- **1.2.5** 为体验优化版本，操作更顺手。
- 完整的中英文文本（`zh_cn` / `en_us`）。

**关键配方**

| 物品 | 配方 |
| --- | --- |
| 拆解台 | 铁锭 ×4 + 钻石 ×1 + 工作台 ×1 + 木板 ×3 |

## 仓库结构

```text
Minecraft-Mod/
├── better-catches/          # 更好的渔获
│   ├── better-catches-1.20.1-fabric-1.2.4.jar   # 最新
│   ├── better-catches-1.20.1-fabric-1.2.0.jar   # 历史版本
│   └── version.txt
├── better-recipes/          # 更好的配方
│   ├── better-recipes-1.20.1-fabric-1.1.8.jar   # 最新
│   ├── better-recipes-1.20.1-fabric-1.1.7.jar   # 历史版本
│   └── version.txt
├── uncrafting-table/        # 拆解台
│   ├── uncrafting-table-1.20.1-fabric-1.2.5.jar # 最新
│   ├── uncrafting-table-1.20.1-fabric-1.2.3.jar # 历史版本
│   └── version.txt
└── README.md
```

每个模组目录下的 `version.txt` 记录了该模组的简介与发布文件，历史构建会保留在仓库中。

## 更新日志

### v1.1.0（2026-12-07）

- **更好的渔获 1.2.4**：精简玩法，移除蠕虫与蠕虫饵料，聚焦捕鱼笼与饵料体系。
- **更好的配方 1.1.8**：新增开裂/损坏铁砧、铁/金/钻石马铠共 5 个配方，配方总数达到 23 个。
- **拆解台 1.2.5**：体验优化版本，操作更顺手。

### v1.0.0（2026-12-05）

- 首次正式发布，包含更好的渔获 1.2.0、更好的配方 1.1.7、拆解台 1.2.3。

## 分支说明

| 分支 | 用途 |
| --- | --- |
| `dev` | 默认分支，日常开发与最新构建 |
| `main` | 稳定分支，仅保留经过验证的发布内容 |

提交代码时请基于 `dev` 分支开发，稳定后再合并到 `main`。

## 下载

- 最新版本与历史版本请前往 [Releases](https://github.com/sczerofox/Minecraft-Mod/releases) 页面下载。
- 当前发行版：**v1.1.0**

## 许可证

本项目采用 **CC0-1.0** 许可协议（公有领域贡献），可自由使用、修改与分发。

各模组 jar 内均附带对应的 `LICENSE_*` 文件。

## 作者

**lazyfox** · [@sczerofox](https://github.com/sczerofox)

> Minecraft 是 Mojang Studios 的商标。本项目与 Mojang Studios 及 Fabric 官方无隶属关系。
