# Neon Swarm Survivor / 霓虹潮汐 · 弹幕幸存者

A pure front-end, single-file **Touhou-style vertical bullet-hell (STG) × Vampire Survivors** web game engineered to sustain **2,000+ simultaneous bullets at 60 FPS**.

一款纯前端单文件 **东方 Project 风格纵版弹幕 × 吸血鬼幸存者构筑** 网页游戏，专为 **同屏 2000+ 弹幕稳定 60 FPS** 而设计。

---

## English

### Features
- **High-Performance 2000+ Bullet Engine**
  - **SoA TypedArray Object Pools** (`Float32Array` / `Uint8Array` / `Uint16Array`) with `O(1)` swap-remove — zero GC stalls during dense curtains.
  - **Pre-rendered Offscreen Sprite Atlas** — bright, high-contrast radial glow orbs drawn with pure `drawImage()`, zero `shadowBlur` in the hot loop.
  - **Spatial Hash Grid** (`48px` uniform cells via `Int32Array` linked lists) for fast bullet-enemy collision checks.
- **Touhou-Style Vertical STG Gameplay**
  - Characters always face upward with flanking **Option drones**, a glowing **tiny hitbox dot (`5px`)**, and a rotating focus ring.
  - **Graze System**: brushing near enemy bullets (`26px`) grants bonus XP, sparks, and a live graze counter.
  - **Top-Down Choreographed Formations**: fairy arcs, diving sweepers, hover casters, and scrolling parallax flight background.
- **6 Unique Major Bosses & Warning Lasers**
  - On Boss arrival, all fire stops, regular enemies flee off-screen, and the Boss flies in with a magic circle, Boss HP bar, multi-speed geometric curtains, and screen-spanning **telegraphed laser beams** (warning line → bright active beam).
  - Defeating a Boss drops a **Treasure Chest** (huge gold + 1–3 upgrades for owned skills) and escalates all enemies' HP by **1 Tier (`×1.45^tier`)**.
- **Mouse / Touch Follow & Catch-Up State Machine**
  - `FOLLOW` mode tracks the cursor/finger 1:1 at close range.
  - Sudden jumps past `JUMP_THRESHOLD` switch to `CATCH_UP`, chasing in a straight line at `MAX_CATCHUP_SPEED` until within `ARRIVE_TOLERANCE`. All three parameters are live-tunable in the Pause menu.
- **Persistent Meta Progression & Character Unlocks**
  - Gold earned in runs and chests is saved in `localStorage`.
  - Unlock 2 additional characters (**Starlight Witch**, **Lunar Knight**) for **600 Gold** each.
  - Buy **6 permanent upgrades** on the home screen and **Reset All** anytime for a **100% full gold refund**.
- **Built-in Bilingual Support**: Click `EN` / `中文` in the top-right bar to switch languages instantly.

### Boss Roster
| # | Boss | Base HP | Pattern & Lasers |
| :-: | :--- | :-: | :--- |
| 1 | **Crimson Lotus** | 2,700 | Dual-speed lotus spirals + rotating cross beams |
| 2 | **Chrono Clock** | 3,450 | 12-way alternating fast/slow ring + vertical prison beams |
| 3 | **Azure Wing** | 4,140 | Variable-speed feather fan + 3 converging diagonal beams |
| 4 | **Prism Kaleido** | 4,860 | Counter-rotating flower curtains + X-cross laser grid |
| 5 | **Solar Corona** | 5,700 | Pulsing sine-speed solar waves + horizontal scanning beams |
| 6 | **Night Butterfly** | 6,750 | Symmetric interlaced wing ribbons + pincer & center beams |

### Quick Deploy (GitHub Pages / Cloudflare Pages)
1. Place the game file in your repo root and rename it to `index.html`.
2. Enable **GitHub Pages** (`Settings → Pages → Deploy from a branch → main / (root)`), or drag the folder onto **Cloudflare Pages** / **Netlify Drop**.
3. If returning players still see an older cached version after you push an update, share the URL with a cache-busting query string (e.g. `?v=2`) — their `localStorage` gold and unlocks stay completely intact.

### License
Free to play, modify, and extend. Adding a new skill is as simple as calling `registerSkill({...})`, and custom character sprites can be plugged into `CHARACTER_SLOTS`.

---

## 中文说明

### 核心特色
- **2000+ 同屏弹幕 60 FPS 引擎**
  - **SoA 类型化数组对象池**（`Float32Array` / `Uint8Array` / `Uint16Array`）配合 $O(1)$ Swap-Remove 回收，战斗全程零 GC 卡顿。
  - **离屏精灵图集缓存**：高饱和辉光弹体预先渲染，热循环纯 `drawImage()` 绘制，消除昂贵的 `shadowBlur`。
  - **空间哈希网格**：`48px` 均匀网格 + `Int32Array` 链表加速碰撞检测。
- **东方 Project 风格纵版弹幕玩法**
  - 自机始终面朝正上方，自带两侧悬浮**子机**、醒目**小判定点（`5px`）**与旋转判定环。
  - **擦弹系统（Graze）**：贴近敌弹（`26px`）不中弹即可触发火花、音效与额外经验。
  - **传统上方编队进场**：妖精弧线编队、S 型俯冲刺客、悬停蝶妖，搭配双层视差滚动飞行背景。
- **6 位大型 Boss 与贯穿预警激光**
  - Boss 登场前双方停火清场、常规敌机迅速飞离屏幕，随后 Boss 伴随魔法阵入场，展开顶部血条、双速/变速规律弹幕以及贯穿屏幕的**预警激光线（虚线提示 → 高亮判定）**。
  - 击破 Boss 必掉**符卡宝盒**（大量金钱 + 1~3 个已有技能升级），并使后续所有敌人生命值提升一个 Tier（`×1.45^tier`）。
- **鼠标 / 触屏跟随与追赶状态机**
  - 近距离为 `FOLLOW`（1:1 紧跟）；指针远距离瞬时跳变时切入 `CATCH_UP`（以预设最快速度直线追赶，重合后恢复跟随）。三个核心参数均可在暂停菜单实时调节。
- **持久化金钱、角色解锁与可重置强化**
  - 金钱与进度通过 `localStorage` 本地永久保存，阵亡不丢失。
  - 初始解锁**绯樱巫女**，**星屑魔导**与**月冕银骑士**各需 **600 金币**解锁。
  - 首页可购买 **6 项永久强化 Buff**，支持一键**重置强化并全额退还金钱**。
- **内置中英双语切换**：点击右上角 `EN` / `中文` 按钮即时切换界面语言。

### 6 大 Boss 一览
| 序号 | Boss 名称 | 基础血量 | 弹幕与激光特色 |
| :-: | :--- | :-: | :--- |
| 1 | **绯莲镜姬** | 2,700 | 双速莲华螺旋 + 旋转十字贯穿激光 |
| 2 | **星穹时钟** | 3,450 | 12 方向快慢交替钟表轮 + 4 道竖向牢笼激光 |
| 3 | **苍雷天羽** | 4,140 | 变速羽毛扇形狙 + 3 束追踪斜角雷光 |
| 4 | **幻紫万华** | 4,860 | 正反双层花瓣万花筒 + X 型交错光刃阵列 |
| 5 | **曜金日冕** | 5,700 | 正弦快慢交替日冕波 + 3 道横向扫描线 |
| 6 | **夜樱幽蝶** | 6,750 | 蝴蝶双翼对称交错弹幕 + 两侧夹击与中央宽光束 |

### 部署到 GitHub Pages
1. 将游戏文件重命名为 `index.html`，上传至 GitHub 公开仓库根目录。
2. 进入仓库 **Settings → Pages**，在 **Source** 选择 **Deploy from a branch**（`main` / `/ (root)`）并保存。
3. 后续覆盖更新时，如老浏览器仍读取旧缓存，可按 `Ctrl+F5` 强制刷新或在链接后加 `?v=2`（同域名下 `localStorage` 金钱存档会完整保留）。

### 扩展说明
- **新增技能**：调用 `registerSkill({...})` 即可插件化接入，无需改动核心循环。
- **替换角色美术**：在 `CHARACTER_SLOTS` 中填入精灵图 URL 或 Base64 DataURI 即可自动替代默认矢量渲染。
