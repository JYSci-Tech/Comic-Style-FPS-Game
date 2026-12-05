<div align="center">

<img src="assets/icon-192.png" alt="INK & IRON 3D 图标" width="108" height="108" />

# INK & IRON 3D · 墨水与钢铁

**美式漫画风真 3D 第一人称射击（FPS）游戏**

*3 阶赛璐璐着色 · 厚黑墨线描边 · XIII 风格三格爆头分镜 · 9 期连载战役 · 2–4 人局域网联机*

<p>
  <a href="https://jysci-tech.github.io/Comic-Style-FPS-Game/">
    <img src="https://img.shields.io/badge/▶_在线开玩-GitHub_Pages-FFE01B?style=for-the-badge&labelColor=111318" alt="Play Online on GitHub Pages" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Version-2.0.0-E63946?style=flat-square" alt="Version 2.0.0" />
  <img src="https://img.shields.io/badge/Three.js-0.170%20WebGL-111318?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js WebGL" />
  <img src="https://img.shields.io/badge/Audio-Web_Audio_API-00B4D8?style=flat-square" alt="Web Audio API" />
  <img src="https://img.shields.io/badge/Multiplayer-LAN_2--4P_WebSocket-FF7A00?style=flat-square" alt="LAN Multiplayer" />
  <img src="https://img.shields.io/badge/Mobile-iPhone_PWA_%2B_Touch-38E54D?style=flat-square&logo=apple&logoColor=111111" alt="iPhone PWA Touch" />
</p>

<p>
  <a href="#-核心特色">核心特色</a> ·
  <a href="#-武器与装备库">武器库</a> ·
  <a href="#-9-期连载战役">9 期关卡</a> ·
  <a href="#-局域网联机">局域网联机</a> ·
  <a href="#-操作指南与移动端">操作指南</a> ·
  <a href="#-快速开始">快速开始</a> ·
  <a href="#-目录结构">目录结构</a>
</p>

</div>

---

## 🎨 核心特色

| 维度 | 亮点说明 |
| :--- | :--- |
| **真 3D 赛璐璐美漫视觉** | Three.js 高清 DPR 渲染，3 阶硬切 Cel-Shading + 反向法线厚黑墨线描边（Inverted Hull）+ 半调网点（Halftone）与程序化高清漫画贴图；独立 2D 叠加层实时投影 3D 拟声词气泡（`BLAM!` `KRAK-BOOM!` `POW!` `HEADSHOT!` `KABOOM!` `K.O.!`）及冲刺速度线。 |
| **立体战斗与三格爆头分镜** | 3D 关节建模敌人（礼帽黑帮 `Goon`、重装猛汉 `Brute`、赛博狙击手 `Sniper`、终极 Boss `DR. HALFTONE`）拥有独立头部碰撞盒，爆头触发高额暴击与 **XIII 风格三格漫画分镜**；支持翻越掩体、踩弹跳板、战术滑铲、无敌帧冲刺与 `TNT` 油桶连锁引爆。 |
| **9 期连载战役与自动存档** | 共 **9 期（Issue #1 – #9）** 风格迥异的漫画街区与 Boss 战，每期通过 `localStorage` 自动存档；阵亡或暂停均可满血重开本关，刷新页面后可在封面「继续存档」无缝续战。 |
| **零素材音效与全端体验** | 纯 Web Audio API 实时合成枪声、爆炸与打击音效，零外部音频依赖；支持自定义键位、25%–300% 全局灵敏度、iPhone 触控操作与 PWA 主屏幕游玩，以及基于 WebSocket 的局域网 2–4 人联机。 |

---

## 🔫 武器与装备库

全武器均采用 3D 赛璐璐与黑墨描边建模，支持右键平滑机瞄（ADS）与动态 FOV 缩放：

| 槽位 | 武器 / 装备 | 弹匣 / 备弹 | 基础伤害 | 爆头倍率 | 拟声词 | 定位与特点 |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `1` | **THE EQUALIZER**（.44 左轮） | `6 / ∞` | `45` | `2.2x` | `BLAM!` | 高精度、无限备弹，全距离可靠副手 |
| `2` | **THE BOOMSTICK**（双管霰弹） | `6 / 24` | `20 × 8` | `1.6x` | `KRAK-BOOM!` | 8 弹丸近距轰击，强力后坐力与清场能力 |
| `3` | **ZAP-O-MATIC**（科幻射线枪） | `24 / 72` | `22` | `1.8x` | `ZAP!` | 全自动高速能量连射，中近距火力压制 |
| `4` | **DEADEYE .50**（栓动狙击枪） | `4 / 16` | `95` | `2.5x` | `KRAK!` | 高倍开镜精准狙击，爆头一枪秒杀重装 |
| `G` | **手雷（GRENADE）** | 投掷物 | 范围高爆 | — | `KABOOM!` | 按住预瞄抛物线、松开投掷，可引爆连锁油桶 |
| `E` | **漫画重拳（MELEE PUNCH）** | 无限制 | 近战高伤 | — | `POW!` | 近身重拳出击，强力击退贴脸敌人 |

---

## 📖 9 期连载战役

| 期号 | 关卡代号 | 战场主题与剧情节点 |
| :---: | :--- | :--- |
| **ISSUE #1** | `DOWNTOWN ALLEY` | 市中心暗巷 — 街头黑帮遭遇战与高爆油桶街区清剿 |
| **ISSUE #2** | `CHINATOWN DRAGON BEND` | 唐人街盘龙弯道 — 落日街区追击，截获翡翠茶楼货运线索 |
| **ISSUE #3** | `THE INK FACTORY` | 墨水工厂 — 重装敌人、赛博狙击手与弹跳板立体混战 |
| **ISSUE #4** | `BROOKLYN HARBOR & RAIL` | 布鲁克林高架铁道与海港 — 迷雾码头与铁道防线突破 |
| **ISSUE #5** | `NEON ROOFTOP EXPRESS` | 霓虹高空天台 — 搭乘货运索道展开天际线激战 |
| **ISSUE #6** | `METROPOLIS BANK ROTUNDA` | 大都会金融环形广场 — 突破半调博士精锐封锁线 |
| **ISSUE #7** | `NEON KOWLOON LABYRINTH` | 霓虹九龙城夜市迷宫 — 高密度立体巷战追击亲卫队 |
| **ISSUE #8** | `OLD QUARTER CANALS & GRAND BAZAAR` | 老城运河与大巴扎钟楼区 — 史诗级街头总攻 |
| **ISSUE #9** | `DR. HALFTONE'S LAIR` | 半调博士地下实验室 — 三连发弹幕终极 Boss 决战 |

---

## 🌐 局域网联机

支持 **2–4 名玩家**在同一 Wi‑Fi 或有线局域网内通过 WebSocket 实时联机，同一服务可同时开启多个房间（房主离开时权限自动移交至最早加入的队友）：

| 模式 | 规则与玩法 |
| :--- | :--- |
| **合作闯关（Co-op）** | 多人联手攻略连载关卡，伤害、道具与团队得分实时同步；队友存活时倒地 6 秒复活，全队倒下可由房主重开本关。 |
| **玩家对战（PvP）** | 自由乱斗对抗，先击倒对手 **10 次**者获胜；倒下后 3 秒复活并获得短暂无敌保护。 |

**3 步开黑流程：**
1. 房主运行 `npm run dev`，从封面进入「局域网联机」，输入昵称并创建房间。
2. 将邀请链接发给同网队友（或打开房主终端显示的局域网地址并输入 5 位房间码）。
3. 房主点击「开始游戏」，全员点击「进入战斗」锁定鼠标即可开战（按 `ESC` 释放鼠标不会暂停他人）。

> [!TIP]
> 若队友无法打开页面，请确认使用的是终端输出的**局域网 IP 地址**，并允许房主电脑防火墙放行 TCP `8080` 端口；也可通过环境变量 `PORT=3000 npm run dev` 自定义端口。

---

## 🎮 操作指南与移动端

> 所有战斗与移动键位均可在封面或暂停菜单的**「操作设置」**中自由改键，并支持 **25%–300%** 全局灵敏度调节（同步生效于腰射、机瞄与狙击开镜，自动保存至浏览器）。

| 默认按键 | 功能说明 |
| :---: | :--- |
| `W` `A` `S` `D` | 移动走位 |
| `SPACE` | 跳跃（可翻越矮木箱，踩绿色弹跳板腾空） |
| `L-SHIFT` | 闪避冲刺（带短暂无敌帧与漫画速度线） |
| `C` | 战术滑铲 |
| `鼠标移动` / `左键` / `右键` | 自由视角瞄准 / 开火射击 / 机瞄缩放（ADS）与狙击开镜 |
| `1` `2` `3` `4` / `滚轮` | 切换左轮 / 霰弹枪 / 射线枪 / 狙击枪 |
| `G` | 手雷（按住拖动预瞄，松开投掷） |
| `E` | 漫画重拳近战击退（`POW!`） |
| `R` / `M` / `ESC` | 更换弹夹 / 静音开关 / 暂停菜单 |

<details>
<summary><b>📱 iPhone 触控操作与 PWA 主屏幕安装</b></summary>

- **安装为网页 App**：在 iPhone Safari（建议 iOS 16.4+，支持 WebGL 2 与 Import Map）打开 [在线版本](https://jysci-tech.github.io/Comic-Style-FPS-Game/) 或房主局域网地址，点击「分享」→「添加到主屏幕」，保留「作为网页 App 打开」。
- **触控布局**：左下虚拟摇杆移动、上方冲刺；滑动空白区域转动视角（按住右侧开火 / 机瞄键同样支持拖动瞄准）；右下为跳跃、滑铲、近战与武器栏；按住手雷可拖动预瞄，松手投掷。
- **单人与联机**：GitHub Pages 直接畅玩单人战役；如需联机，房主运行 `npm run dev` 后，iPhone 通过同网局域网地址即可加入。

</details>

---

## 🚀 快速开始

### 环境要求
- 现代浏览器（Chrome / Edge / Firefox / Safari，支持 WebGL 与 Pointer Lock）
- **Node.js 18+**（用于启动本地服务与局域网联机）

### 本地运行

```bash
# 安装依赖
npm ci

# 启动本地游戏与局域网联机服务（默认监听 8080 端口）
npm run dev
```

启动后在浏览器访问 `http://127.0.0.1:8080/` 即可开玩（亦可直接运行 `node server.js`）。

### 构建 GitHub Pages 静态产物

```bash
npm ci
npm run build:pages
```

构建产物输出至 `pages-dist/`。仓库在 **Settings → Pages** 中将来源设为 **GitHub Actions** 后，推送至 `main` 会由 [`.github/workflows/pages.yml`](.github/workflows/pages.yml) 自动构建并发布至 [GitHub Pages](https://jysci-tech.github.io/Comic-Style-FPS-Game/)。

---

## 📂 目录结构

<details>
<summary><b>点击展开完整项目目录</b></summary>

```text
Comic-Style-FPS-Game/
├── index.html                  # 游戏入口、Import Map、封面与 HUD 结构
├── style.css                   # 美式漫画 UI、半调网点与三格分镜样式
├── mobile.css                  # 移动端横屏与触控 HUD 适配样式
├── manifest.webmanifest        # PWA 应用清单
├── assets/                     # 应用图标 (180 / 192 / 512 px)
├── server.js                   # HTTP 静态服务、WebSocket 联机与房间管理
├── lan-match.js                # 多人对局逻辑与服务端状态同步
├── scripts/
│   └── build-pages.mjs         # GitHub Pages 静态构建脚本
├── .github/workflows/
│   └── pages.yml               # GitHub Pages 自动部署工作流
├── package.json
└── js/
    ├── main.js                 # 游戏状态机、按局存档、输入与 HUD 同步
    ├── engine.js               # Three.js 3D 场景、物理碰撞、AI 弹幕、粒子与拟声词投影
    ├── weapons.js              # 4 把 3D 武器建模、ADS 机瞄、狙击开镜与重拳
    ├── weapon-art.js           # 武器 HUD 漫画线稿与图标渲染
    ├── textures.js             # 赛璐璐色阶贴图、黑墨描边工具与程序化漫画纹理
    ├── scenery.js              # 街区建筑、招牌、道具与环境装饰生成
    ├── levels.js               # 9 期连载关卡地图、敌人波次、道具与视觉主题
    ├── keybinds.js             # 自定义键位映射与持久化管理
    ├── touch-controls.js       # 移动端虚拟摇杆与触控手势系统
    ├── lan.js                  # 局域网大厅、房间连接与输入上报
    ├── lan-rules.js            # 联机房间人数、击杀上限与动作常量
    ├── lan-avatar.js           # 联机队友/对手 3D 角色模型
    ├── lan-view.js             # 联机界面与记分板视图
    └── audio.js                # Web Audio API 零依赖实时合成音效引擎
```

</details>
