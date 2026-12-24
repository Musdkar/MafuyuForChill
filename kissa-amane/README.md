# 喫茶 雨音（Kissa Amane）— 日式咖啡馆 3D 场景 Mod

《放松时光：与你共享 Lo-Fi 故事》非官方 3D 场景插件，适用于 Windows x64。本 Mod 与真冬角色包**完全独立**，原版角色（聪音）及其他自定义模型均可直接使用。

- **独立下载**：[下载 Kissa Amane v0.5.1.1](https://github.com/Musdkar/MafuyuForChill/releases/tag/kissa-v0.5.1.1)
- **前置要求**：[BepInEx 5.4.23.6（Windows x64）](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6)

---

## v0.5.1.1 更新 · 真冬的视线

在咖啡馆使用笔记本打字时，真冬会根据屏幕位置略微垂眼，眨眼时调整会减弱。按 F6 回到原房间，或者切换到看书、休息等动作时，视线恢复原样。两种窗景均支持这项调整。聪音的动作保持不变。

搭配 [Mafuyu for Chill](../mafuyu-character/README.md) 的白发版或原色版即可生效，无需重新下载角色或修改预设。咖啡馆仍可独立使用。

## 核心特性

1. **完整 3D 日式喫茶店实景**：深色木作、彩色玻璃吊灯、复古吧台与三头意式机、手冲区、日文菜单板、桌面樱桃布丁，原版台式机与键鼠替换为笔记本电脑。
2. **完整适配游戏原生环境系统**：窗外直接透出游戏全部昼夜天空（白天 / 黄昏 / 阴天 / 夜晚）与 29 种窗外景观/天气（樱花、下雪、小雨/大雨/雷雨、烟花、极光、深海、温泉、新绿、流星雨、摩天轮、宇宙等），并兼容 `RealTimeWeatherMod`。
3. **四套独立烘焙昼夜室内光影**：随游戏时段自动切换白天、黄昏、阴天、夜晚室内光影——白天自然天光射入并自动熄灭吊灯/台灯，黄昏暖橙斜阳，夜晚点亮暖光。
4. **双窗景模式与一键切换**：书桌视角按 **`F6`** 切换咖啡馆与原版房间；按 **`F7`** 切换「原版环境窗景（默认）」与「内置雨夜町屋街景」。
5. **自动避让过场镜头**：切到沙发、床边或 DLC 等其他镜头时自动恢复原场景，保留原版番茄钟、音乐、计时器、环境音与打字/阅读/喝水交互。

---

## 游戏实机效果（多环境与昼夜适配）

> 注：实机截图中的真冬为单独安装的角色 Mod（[Mafuyu for Chill](../mafuyu-character/README.md)），本场景包不含角色模型。

| 黄昏 · 暖橙天光与柔和吊灯 | 白天 + 樱花 · 自然日光与熄灯状态 |
| :---: | :---: |
| ![黄昏实机](assets/09-env-sunset.jpg) | ![白天樱花实机](assets/10-env-sakura.jpg) |
| **夜晚 + 极光 · 星空极光窗景** | **白天 + 新绿 · 夏日绿意窗景** |
| ![夜晚极光实机](assets/11-env-aurora.jpg) | ![白天新绿实机](assets/12-env-greenery.jpg) |
| **夜晚 + 大雨 · 原版雨丝与玻璃水滴** | **夜晚 + 深海 · 荧光鱼群窗景** |
| ![夜晚大雨实机](assets/13-env-rain.jpg) | ![夜晚深海实机](assets/14-env-deepsea.jpg) |
| **F7 内置模式 · 雨夜町屋街景（打字）** | **F7 内置模式 · 雨夜町屋街景（阅读）** |
| ![雨夜街景打字](assets/01-in-game-typing.jpg) | ![雨夜街景阅读](assets/02-in-game-reading.jpg) |

---

## 3D 场景多角度展示（离线模型渲染）

> 以下 6 张图由同一套 `Amane.mesh` 模型换机位离线渲染，展示平时坐席视角看不到的吧台、菜单板与窗台细节。

| 店内全景 · 客席与吧台 | 菜单板与靠窗座位 |
| :---: | :---: |
| ![店内全景](assets/03-room.jpg) | ![菜单板与座位](assets/04-seat.jpg) |
| **坐席视角 · 隔着笔记本看雨窗** | **吧台特写 · 意式机与手冲架** |
| ![坐席雨窗视角](assets/05-window.jpg) | ![吧台特写](assets/06-counter.jpg) |
| **桌面甜点 · 樱桃焦糖布丁** | **窗台一角 · 褶纸灯、藏书与花瓶** |
| ![布丁特写](assets/07-pudding.jpg) | ![窗台褶纸灯](assets/08-lamp.jpg) |

---

## 安装与配置

**从 v0.5.0 升级**　退出游戏。如果原有模型和四张贴图齐全，解压新版后只需替换 `BepInEx/plugins/KissaAmane/KissaAmane.dll`。从更早版本升级时，请先把原来的 `KissaAmane` 文件夹移到游戏目录外备份，再完整安装。

**首次安装**

1. 先安装 [BepInEx 5.4.23.6（x64）](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) 到游戏根目录（已安装过可跳过）。
2. 在[发布页](https://github.com/Musdkar/MafuyuForChill/releases/tag/kissa-v0.5.1.1)的 **Assets** 中下载 `KissaAmane-v0.5.1.1.zip`，解压后打开 `KissaAmane-v0.5.1.1` 文件夹，阅读「安装说明.txt」。
3. 退出游戏，将解压后的 `BepInEx` 文件夹复制到游戏根目录（`Chill With You.exe` 所在文件夹）合并即可。
4. 启动一次游戏后自动生成配置文件 `BepInEx/config/local.chillwithyou.kissa.cfg`（退出游戏后可编辑）：
   - `Enabled = true`：默认是否开启咖啡馆
   - `Toggle = F6`：切换咖啡馆 / 原版房间的快捷键
   - `StreetMode = false`：是否默认开启内置雨夜町屋街景
   - `StreetToggle = F7`：切换原版环境窗景 / 内置雨夜街景的快捷键
   - `Rain = true`：内置雨夜街景模式下是否开启雨丝动画
5. 回到书桌，按 `F6` 切换房间，进店后按 `F7` 切换窗景。想确认版本，可在 `BepInEx/LogOutput.log` 中搜索 `Kissa Amane 0.5.1.1`。

**卸载**　退出游戏，将 `BepInEx/plugins/KissaAmane` 文件夹移出游戏目录即可。

---

## 声明与条款

非官方二次创作内容，与游戏官方（株式会社ネストピ / Nestopi）无关。请遵守[游戏条款](https://www.nestopi.co.jp/chillwithyou-terms-of-service/)。
