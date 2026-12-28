# 安装教程 | Installation Guide

[← 返回项目主页](../README.md) · [汉化文件下载](https://github.com/Lsummerin/Witchcraft-and-Wizardry-zh-CN/releases)

本文介绍 Witchcraft and Wizardry 简体中文汉化的安装方法，适用于单人游戏、局域网联机及独立服务器。

## 目录

- [游戏环境与文件下载](#requirements)
- [单人游戏安装](#singleplayer)
- [局域网联机](#lan)
- [独立服务器安装](#server)
- [联机玩家：安装资源包](#client-resourcepack)
- [汉化更新与已有存档](#update)
- [常见问题](#faq)

<a id="requirements"></a>

## 01. 游戏环境与文件下载

| 项目 | 要求 |
| :--- | :--- |
| 游戏平台 | Minecraft Java Edition |
| 原地图支持版本 | 1.16–1.16.5 |
| 推荐版本 | **1.16.3** |
| 客户端 | 对应游戏版本的 OptiFine |
| 游戏人数 | 1–4 人 |
| 汉化语言 | 简体中文 |

- [下载原版地图（The Floo Network / Gumroad）](https://floonetwork.gumroad.com/l/floomap)
- [下载 OptiFine](https://optifine.net/downloads)
- [下载汉化数据包及资源包（GitHub Releases）](https://github.com/Lsummerin/Witchcraft-and-Wizardry-zh-CN/releases)

> [!IMPORTANT]
> 请勿使用基岩版或 Minecraft 1.20 等未适配版本打开此地图。安装或更新汉化之前，请退出游戏并备份存档。

<a id="singleplayer"></a>

## 02. 单人游戏安装

### Step 1. 安装 Minecraft 与 OptiFine

安装 Minecraft Java Edition 1.16.3，并安装相应版本的 OptiFine。在启动器中选择 OptiFine 游戏配置，启动一次游戏后退出。

### Step 2. 安装原版地图

1. 从原作者页面下载原版地图。
2. 解压地图压缩包。
3. 将包含 `level.dat` 的地图文件夹复制至当前游戏实例的 `saves` 目录。

默认存档路径：

| 系统 | 路径 |
| :--- | :--- |
| Windows | `%APPDATA%\.minecraft\saves` |
| macOS | `~/Library/Application Support/minecraft/saves` |
| Linux | `~/.minecraft/saves` |

如果使用 PCL、HMCL、Prism Launcher 等启动器并开启了版本隔离，请以当前游戏实例中的 `saves` 文件夹为准。

以下示例统一将地图文件夹称为 `Witchcraft and Wizardry`，实际名称可以不同。

### Step 3. 安装汉化数据包

1. 下载汉化数据包并解压。
2. 找到汉化数据包内的 `hp` 文件夹。
3. 打开地图存档的 `datapacks` 文件夹。
4. 将汉化后的 `hp` 文件夹复制进去，与原有 `hp` 文件夹合并，并覆盖同名文件。请勿删除其他数据包或未包含在补丁内的原始文件。

目标路径：

```text
.minecraft/saves/Witchcraft and Wizardry/datapacks/hp/
```

正确的目录层级应为：

```text
datapacks/
└── hp/
    ├── pack.mcmeta
    └── data/
        └── hp/
            └── functions/
```

避免出现 `datapacks/hp/hp/` 等重复嵌套目录。

<!-- 数据包发布包的实际结构待最终确认；如采用不同封装方式，应同步更新本步骤。 -->

### Step 4. 安装汉化资源包

1. 下载简体中文汉化资源包 ZIP 文件。
2. 将该文件重命名为 `resources.zip`。
3. 打开地图存档根目录，即 `level.dat` 所在目录。
4. 用汉化资源包替换原有的 `resources.zip`。

目标路径：

```text
.minecraft/saves/Witchcraft and Wizardry/resources.zip
```

**资源包无需解压。** ZIP 内应直接包含 `assets/` 和 `pack.mcmeta` 等文件，而不是再套一层目录。

Windows 用户请确认已显示文件扩展名，避免误命名为 `resources.zip.zip`。

### Step 5. 检查安装结果

```text
Witchcraft and Wizardry/
├── datapacks/
│   └── hp/
│       ├── pack.mcmeta
│       └── data/
├── region/
├── data/
├── level.dat
└── resources.zip
```

以上仅列出主要文件及文件夹；其他原地图文件保持不变。

### Step 6. 调整游戏设置并进入地图

| 设置 | 推荐选项 |
| :--- | :--- |
| 游戏语言 | 简体中文（中国） |
| 强制使用 Unicode 字体 | 关闭 |
| 自定义字体（Custom Fonts） | 开启 |
| 自定义物品（Custom Items） | 开启 |
| 自定义界面（Custom GUIs） | 开启 |

进入单人游戏，选择地图存档。游戏应自动加载存档目录内的 `resources.zip`，无需额外在资源包菜单中启用它。

<a id="lan"></a>

## 03. 局域网联机（LAN）

房主按照单人游戏教程安装地图、数据包及资源包，进入地图后按 Esc，选择「对局域网开放」。其他玩家通过多人游戏界面加入房主的世界。

其他玩家需使用相同的游戏版本及对应 OptiFine，并按照[客户端资源包安装](#client-resourcepack)下载、启用汉化资源包。不需要重复下载地图存档或安装数据包。

<a id="server"></a>

## 04. 独立服务器安装（Dedicated Server）

建议使用 Minecraft 1.16.3 原版服务端（Vanilla Server）。Paper、Spigot 等第三方服务端尚未进行完整兼容性验证。

### Step 1. 导入地图存档

1. 下载并配置对应版本的 Minecraft 服务端，按官方要求完成 EULA 确认及初始化，然后关闭服务器。
2. 按照单人安装教程准备已应用汉化数据包的完整地图存档。
3. 将整个地图文件夹上传或复制至服务器工作目录（`server.properties` 所在目录）。
4. 可将地图文件夹重命名为 `Witchcraft-and-Wizardry`，也可以保留原名。

如果使用服务器托管面板，可使用其世界上传或存档导入功能。确认导入后的世界目录中直接包含 `level.dat`，而不是额外嵌套一层。

```text
Minecraft-Server/
├── server.jar
├── server.properties
├── eula.txt
└── Witchcraft-and-Wizardry/
    ├── datapacks/
    │   └── hp/
    ├── region/
    ├── data/
    ├── level.dat
    └── resources.zip
```

服务端中的 `resources.zip` 可以保留，但它不会作为独立服务器的资源包自动发送给玩家。

### Step 2. 修改服务器配置

在服务器关闭时编辑 `server.properties`。以下为推荐配置示例，如原作者提供额外配置要求，请一并遵循。

```properties
level-name=Witchcraft-and-Wizardry
enable-command-block=true
allow-flight=true
spawn-protection=0
max-players=4
pvp=false
view-distance=10
```

| 配置项 | 说明 |
| :--- | :--- |
| `level-name` | 与实际地图文件夹名称完全一致 |
| `enable-command-block` | 启用命令方块 |
| `allow-flight` | 避免飞行玩法触发原版服务端飞行限制 |
| `spawn-protection` | 关闭原版出生点保护 |
| `max-players` | 推荐最多 4 名玩家 |
| `pvp` | 建议关闭玩家间伤害 |
| `view-distance` | 服务器视距，推荐设置为 10 个区块 |

**关于视距设置：**

本地图包含大量复杂建筑、自定义模型、实体及持续运行的数据包指令，对服务器及客户端均有一定的性能要求。

服务器视距推荐设置为 **10 个区块，建议尽量不低于 8 个区块**，以兼顾游戏流畅度、地图机制及建筑远景的观赏体验。

请根据服务器性能、玩家电脑配置及实际游玩体验酌情增减视距。性能充足时可适当提高至 12–16 个区块，但过高的视距可能导致服务器卡顿或客户端帧率下降。

客户端渲染距离可根据个人电脑性能单独调整，但实际可见范围受服务器视距限制。

保存并重启服务器。若服务器加载的是新生成的普通世界，请检查 `level-name` 和存档目录层级。

### Step 3. 玩家加入服务器

所有玩家使用与服务器一致的游戏版本和对应的 OptiFine，安装并启用相同版本的汉化资源包，再加入服务器。建议玩家到齐后再正式开始剧情。

> [!IMPORTANT]
> 独立服务器不需要安装客户端 OptiFine。汉化数据包由服务器加载；汉化资源包则需要玩家客户端加载。除非管理员另行配置了资源包自动分发，否则每位玩家都必须单独下载并启用资源包。

<a id="client-resourcepack"></a>

## 05. 联机玩家：安装资源包

1. 从 [GitHub Releases](https://github.com/Lsummerin/Witchcraft-and-Wizardry-zh-CN/releases) 下载与房主或服务器汉化版本对应的资源包。
2. 启动 Minecraft，打开「选项」→「资源包」→「打开资源包文件夹」。
3. 将下载的 ZIP 文件复制至该目录。
4. 返回游戏，将汉化资源包移动至已选用的资源包列表并应用。
5. 确认资源包已加载，再进入服务器。

默认资源包目录：

| 系统 | 路径 |
| :--- | :--- |
| Windows | `%APPDATA%\.minecraft\resourcepacks` |
| macOS | `~/Library/Application Support/minecraft/resourcepacks` |
| Linux | `~/.minecraft/resourcepacks` |

使用版本隔离的启动器时，以当前实例目录为准。

**多人游戏客户端的资源包不需要解压，也不需要重命名为 `resources.zip`。** 避免同时启用原版英文资源包或不匹配的旧版汉化资源包。

### 安装方式对照

| 安装内容 | 单人 / LAN 房主 | 独立服务端 | 联机玩家 |
| :--- | :---: | :---: | :---: |
| 原版地图 | 需要 | 需要 | 不需要 |
| 汉化数据包 | 需要 | 需要 | 不需要 |
| 汉化资源包 | 存档内 | 无需客户端加载 | 客户端内 |
| OptiFine | 需要 | 不需要 | 需要 |
| 资源包重命名为 `resources.zip` | 需要 | 不适用 | 不需要 |
| 手动启用资源包 | 通常不需要 | 不适用 | 需要（未自动分发时） |

<a id="update"></a>

## 06. 汉化更新与已有存档

1. 完全退出游戏或关闭服务器。
2. 备份整个地图存档。
3. 使用新版汉化数据包覆盖对应文件，并更新资源包。
4. 重新进入游戏，检查任务、物品、界面及对话是否正常。

已有存档可能保存旧版本的文字或剧情状态，兼容性取决于实际游戏进度及补丁版本。首次游玩建议使用全新的原版地图存档。

<a id="faq"></a>

## 07. 常见问题

| 问题 | 排查方法 |
| :--- | :--- |
| 单人游戏找不到地图 | 检查 `saves` 目录及 `level.dat` 所在层级 |
| 对话仍为英文 | 检查汉化数据包是否正确合并至 `datapacks/hp/`，以及是否使用匹配的地图版本 |
| 单人界面仍为英文 | 检查存档根目录中的 `resources.zip`，确认未解压或重复添加扩展名 |
| 联机界面乱码或缺少材质 | 检查客户端是否单独安装并启用了正确版本的汉化资源包 |
| 图标显示为小方块 | 检查 OptiFine、自定义字体及「强制使用 Unicode 字体」设置 |
| 按 F 无法开始游戏或交互 | 检查游戏控制设置中的按键绑定 |
| 服务端加载了普通世界 | 检查 `level-name` 及导入存档目录层级 |
| 游戏机制或任务无法触发 | 检查游戏版本、数据包结构及服务端命令方块设置 |

如仍有问题，请通过 [GitHub Issues](https://github.com/Lsummerin/Witchcraft-and-Wizardry-zh-CN/issues) 提交游戏版本、汉化版本、客户端或服务端环境、问题描述与截图。

[← 返回项目主页](../README.md)
