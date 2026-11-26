<div align="center">

# 秘密酷跑 · Secret Dash

**像素风横版跑酷 + 异步攻防对战**

用 Godot 4 写的游戏本体，用 PocketBase 写的服务端。一个进程同时提供网页、接口和数据库。

![Godot](https://img.shields.io/badge/Godot-4.7-478CBF?logo=godotengine&logoColor=white)
![PocketBase](https://img.shields.io/badge/PocketBase-0.40-B8E986)
![GDScript](https://img.shields.io/badge/GDScript-100%25-355570)
![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Windows%20%7C%20Linux-lightgrey)

[玩法](#玩法) · [截图](#截图) · [快速开始](#快速开始) · [技术设计](#技术设计) · [产品文档](PRD.md) · [部署](docs/DEPLOY.md)

</div>

![草原关卡](docs/images/gameplay-grass.png)

## 这是什么

一个可以四个人挤在一台电脑前轮流玩、也可以各自在家用浏览器联机对战的跑酷游戏。

玩法核心很简单：**跳跃、二段跳、滑铲、吃星星、别撞死**。但在这之上叠了三层东西——20 关的闯关模式、越跑越快的无尽模式，以及一套**异步攻防（PvP）**：你先跑一遍，你的成绩和赛道会被打包成"挑战"发给朋友；朋友必须在你跑过的那条赛道上跑，分数比你低就要开一个真心话大冒险宝箱。

值得一说的是**这个仓库里没有任何图片和音频资源文件**。所有像素图（角色、地面、仙人掌、炸弹、云、远山、四套地貌天空）都是运行时用 `Image` 逐像素画出来的，音效是运行时合成的方波和噪声。仓库里只有两个字体（中文像素字体 + Emoji 补字），总共 9MB，剩下的全是代码。

## 玩法

### 🗺 闯关模式（20 关）

每 5 关一个难度档位，风格跟着档位变：

| 关卡 | 风格 | 地图长度 | 难度系数 | 新增元素 |
|---|---|---|---|---|
| 1 – 5 | 🌿 草原 | 420 m → 572 m | 1.00 → 1.19 | 尖刺、砖墙、断崖 |
| 6 – 10 | ❄ 冰川 | 610 m → 762 m | 1.24 → 1.43 | 空中跑道、仙人掌 |
| 11 – 15 | 🏜 沙漠 | 800 m → 952 m | 1.48 → 1.67 | 草丛、长条平台 |
| 16 – 20 | 🌋 火山 | 990 m → 1142 m | 1.72 → 1.91 | 幻影墙、炸弹 |

元素是**逐个解锁**的，不是一次性全给你：第一关只有最基础的三种障碍，玩家先学会跳和滑，后面才慢慢加"会突然出现的东西"和"会突然飞过来的东西"。

### ♾ 无尽模式

分块无限生成，每过一段速度上浮、天色渐深、地貌在四套配色之间过渡。死亡即结算，记录最高分。

### ⚔ 攻防对战（异步 PvP）

```
玩家 A 跑一局  ──►  服务端锁分 + 存赛道种子  ──►  生成"挑战"
                                                      │
玩家 B 收到挑战 ──► 用同一个种子生成同一条赛道 ──► 跑一局 ──► 比分
                                                      │
                                              B 输了 → 开宝箱：真心话 / 大冒险
```

关键点是**同一种子 = 同一条赛道**。双方跑的坑、尖刺、平台位置完全一致，比分才有意义。速度档位由挑战方决定，防守方不可改。

### 其他

- **社区**：一个服务器可以有多个社区，每个社区有自己的成员、分数榜和挑战池
- **形象编辑**：昵称、配色、帽子、宝箱外观，纯像素拼装
- **本地热座**：一台电脑上两个人轮流玩，不需要服务器

## 截图

| 选关（四档位配色） | 冰川 |
|---|---|
| ![选关](docs/images/stage-select.png) | ![冰川](docs/images/gameplay-ice.png) |

| 沙漠（空中跑道） | 火山（断崖 + 倒刺） |
|---|---|
| ![沙漠](docs/images/gameplay-desert.png) | ![火山](docs/images/gameplay-volcano.png) |

<details>
<summary>素材是怎么生成的（点击展开）</summary>

![像素素材](docs/images/sprites.png)

这张图由 `tests/showcase.gd` 在真实引擎里渲染，不是手工画的 PNG。改配色或改形状后跑一次就能看到新素材。
</details>

## 快速开始

### 方式一：本地跑起来（1 分钟）

1. 安装 [Godot 4.7](https://godotengine.org/download) 标准版（不需要 .NET）
2. 启动器里点「导入」→ 选中本仓库的 `project.godot` → F5

**不连服务器也能玩**：主菜单选「🏠 本地热座」或「🗺 闯关模式」。闯关、无尽、热座三块完全离线可用，在线对战才需要服务端。

### 方式二：起服务端（在线对战 / 网页版）

```bash
# 1) 下载 PocketBase（本仓库不含二进制）
#    https://github.com/pocketbase/pocketbase/releases
#    解压后把 pocketbase / pocketbase.exe 放进 server/

# 2) 导出网页版（想玩网页版才需要；只玩桌面版可跳到第 3 步）
godot --headless --path . --export-release "Web" server/pb_public/index.html

# 3) 启动：一个进程同时提供网页、接口、数据库
cd server
./pocketbase serve --http=0.0.0.0:8090
# 浏览器打开 http://127.0.0.1:8090
```

首次启动会自动执行 `pb_migrations/` 建表、加载 `pb_hooks/` 注册 17 个接口。

> 导出会在 `server/pb_public/` 生成 4 个文件（`index.html` / `index.js` / `index.wasm` / `index.pck`，约 44 MB）。它们**不进仓库**——`.gitignore` 已排除，属于每台机器自己构建的产物。

## 项目结构

```
secret-dash/
├── project.godot           Godot 工程配置（480×270 画布，gl_compatibility 渲染）
├── export_presets.cfg      网页导出预设
├── scenes/                 场景与界面（8 个 .tscn + 对应 .gd）
│   ├── main_menu           主菜单
│   ├── stage_select        选关（20 格网格）
│   ├── runner              跑酷主场景（四种模式共用）
│   ├── net_login           注册 / 登录
│   ├── community_hub       社区大厅（排行榜、挑战列表）
│   ├── challenge_view      挑战详情
│   ├── chest_open          开宝箱
│   └── profile_editor      形象编辑
├── scripts/
│   ├── course_gen.gd       赛道生成器（纯静态函数，可脱离引擎测试）
│   ├── stages.gd           20 关数据定义（纯数据）
│   ├── pixel_art.gd        所有像素素材的程序化绘制
│   ├── player.gd           角色物理（跳跃/二段跳/滑铲/无敌帧）
│   ├── game_data.gd        存档 + 进度合并
│   ├── net.gd              网络层（自动推导 API 地址）
│   ├── sfx.gd              程序合成音效
│   └── bot.gd              自动演示玩家（端到端自测用）
├── tests/                  14 个可执行测试脚本
├── server/
│   ├── pb_hooks/sd.pb.js   17 个 HTTP 接口
│   ├── pb_hooks/sd_lib.js  业务逻辑（对战结算、进度合并）
│   └── pb_migrations/      4 个建表迁移
└── docs/
    ├── ARCHITECTURE.md     架构与设计决策
    ├── DEPLOY.md           部署到公网服务器
    └── images/
```

## 技术设计

### 缺口宽度是算出来的，不是拍出来的

跑酷游戏最常见的事故是"这个坑跳不过去"。这里的做法是反推：

```gdscript
const GRAVITY := 1500.0
const JUMP_V  := 400.0
const BASE_SPEED := 230.0

static func jump_reach(speed_mult: float) -> float:
    var air_time := 2.0 * JUMP_V / GRAVITY      # 0.533 s
    return BASE_SPEED * maxf(0.5, speed_mult) * air_time   # 标准速度下 122.7 px
```

单跳滞空 0.533 秒、标准速度下水平可达 122.7 px（跳高 53 px，二段跳 93 px）。生成本身只取这个距离的 **34% ~ 72%**，速度倍率一变，坑宽跟着变，慢速档不会出现"永远过不去"的坑。

另外两个约束：起跑后 300 px 内不生成缺口（给反应时间），每个缺口落地后 78 px 内不生成障碍（"安全带"）。

这三条都有测试守着，见下面的测试表格。

### 同种子 = 同赛道

`CourseGen.generate(seed, ...)` 用 `RandomNumberGenerator` 显式播种，同一组参数必然产出同一组坐标。攻防对战因此不需要把整条赛道的坐标存进数据库——只存一个 seed 和难度参数，客户端各自生成，位置完全一致。省带宽，也省得被人改包。

### 服务端权威

分数不信任客户端：跑完 POST 一局结果，服务端自己按难度倍率、速度倍率、上限校验后写入，并把挑战标记为已结算。客户端改内存改不出成绩。

### 单一分辨率，四套皮肤

整个游戏固定 480×270 画布，`canvas_items` 拉伸。桌面窗口默认 3 倍（1440×810），网页版跟随容器。四套地貌共用一套绘制函数，只换配色表：

```gdscript
BIOMES["ice"] = {
    "g_top": Color("#dfe9f5"), "g_body": Color("#7b8fa8"),
    "sky1": Color("#0d1b2a"),  "hill": Color("#2b3f57"), ...
}
```

### 进度同步只增不减

跨设备同步最容易出的问题是"旧设备把新进度覆盖了"。合并规则写死为取大：

```gdscript
func merge_progress(unlocked: int, best: Dictionary) -> bool
```

服务器端还有一道一致性校验：`unlocked` 不能超过「已通关最高关 + 1」，伪造 `unlocked=20` 会被打回去。

## 测试

没有引入测试框架，每个文件都是可以直接跑的 `--script` 入口：

```bash
# 1) 8 个场景能不能正常加载、有没有脚本报错
godot --headless --path . --script tests/smoke_all.gd

# 2) 地形可玩性：坑跳得过去吗、落地点安全吗、平台够得着吗
godot --headless --path . --script tests/gen_test.gd

# 3) 进度合并：只增不减、脏数据过滤
godot --headless --path . --script tests/progress_test.gd
```

实测输出（第 2 项）：

```
[缺口] 取样 5661 个，最宽占单跳可达距离 68.6%（上限 80%）
[落地] 检查 927 个落点，安全带违规 0 处
[平台] 156 个，高度 46~71 px（单跳 53px、双跳 93px 之内）
[关卡] 第1关 420m / 第20关 1142m，难度 1.00→1.91，第20关风格 火山
ALL PASS
```

| 脚本 | 管什么 |
|---|---|
| `smoke_all.gd` | 8 个场景逐个实例化，捕获脚本错误 |
| `gen_test.gd` | 缺口可达性、落地安全带、平台高度、关卡曲线 |
| `progress_test.gd` | 跨设备进度合并的 19 项断言 |
| `net_sync_test.gd` | 客户端真实连服务器的端到端（需本地起 PocketBase） |
| `logic_test.gd` / `flow_test.gd` / `seed_save.gd` | 对战规则、流程、存档 |
| `dump_course.gd` / `showcase.gd` | 导出赛道剖面图 / 渲染素材总览 |

## 已实现 / 待做

- [x] 跳跃、二段跳、滑铲、无敌帧、星星收集
- [x] 20 关闯关模式 + 进度存档 + 解锁
- [x] 无尽模式（无限分块、加速、地貌过渡）
- [x] 异步攻防、社区、真心话大冒险宝箱
- [x] 四套地貌皮肤、空中跑道、幻影墙、炸弹
- [x] 跨设备进度同步
- [x] 网页 / Windows / Linux 三端
- [ ] 手机触屏操作优化（目前是键盘 + 网页虚拟键盘）
- [ ] 关卡编辑器
- [ ] 音效音量设置
- [ ] 排行榜分页（现在一次返回全部）

## 致谢

- [Godot Engine](https://godotengine.org/) — MIT
- [PocketBase](https://pocketbase.io/) — MIT
- [缝合像素字体 Fusion Pixel Font](https://github.com/TakWolf/fusion-pixel-font) — OFL 1.1
- [Noto Emoji](https://github.com/googlefonts/noto-emoji) — OFL 1.1

## 许可证

[MIT](LICENSE) © 2026 Silas-Syl
