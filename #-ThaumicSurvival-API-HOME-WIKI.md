# ThaumicSurvival Addon (1.7.10)

> 一个基于 **Thaumcraft 4 (TC4)** 的 Minecraft 1.7.10 附属 Mod。
> 除了 Mod 本体，本仓库还附赠一套**面向 Mod 作者的 API 工具包**和**本地开发工具箱**（PowerShell 一键脚本），用来把 TC4 开发里最烦的"背 meta、背矿辞、背音效名"全部自动化。

---

## 目录

- [一、这个仓库里有什么](#一这个仓库里有什么)
- [二、环境要求](#二环境要求)
- [三、仓库结构](#三仓库结构)
- [四、API 工具包](#四api-工具包)
  - [4.1 类总览](#41-类总览)
  - [4.2 TCAspects —— 要素大词典](#42-tcaspects--要素大词典)
  - [4.3 TCItems —— 物品大词典](#43-tcitems--物品大词典)
  - [4.4 TCBlocks —— 方块大词典](#44-tcblocks--方块大词典)
  - [4.5 TCOreDict —— 矿辞名大词典](#45-tcoredict--矿辞名大词典)
  - [4.6 TCEntities —— 实体名大词典](#46-tcentities--实体名大词典)
  - [4.7 TCParticles —— 粒子大词典](#47-tcparticles--粒子大词典)
  - [4.8 TCSounds —— 音效大词典](#48-tcsounds--音效大词典)
- [五、配方注册（TCRecipes）](#五配方注册tcrecipes)
- [六、研究节点（TCResearchHelper）](#六研究节点tcresearchhelper)
- [七、完整示例：从 0 加一个"注魔铁砧"](#七完整示例从-0-加一个注魔铁砧)
- [八、Mod 开发工具箱](#八mod-开发工具箱)
  - [8.1 启动工具箱.ps1（主控台）](#81-启动工具箱ps1主控台)
  - [8.2 Gradle脚本.ps1（构建 / 运行）](#82-gradle脚本ps1构建--运行)
  - [8.3 GitHub脚本.ps1（提交 / 推送 / Release）](#83-github脚本ps1提交--推送--release)
  - [8.4 反编译脚本.ps1（CFR 反编译 / 目录树）](#84-反编译脚本ps1cfr-反编译--目录树)
- [九、TC4 研究树可视化工具](#九tc4-研究树可视化工具)
- [十、常见问题 FAQ](#十常见问题-faq)
- [十一、贡献指南](#十一贡献指南)

---

## 一、这个仓库里有什么

仓库由三块**互相独立、可分开使用**的内容组成：

| 模块 | 作用 | 面向人群 |
|------|------|---------|
| **Mod 本体** | 具体的玩法代码 | 玩家、整合包作者 |
| **API 工具包** | 把 TC4 反人类的 `ConfigItems.itemXxx meta=N` 封装成有名字的方法，让写配方、写研究不再靠"背 meta" | 所有写 TC4 附属的 Mod 作者 |
| **开发工具箱** | 一组 PowerShell 脚本，把 Gradle / Git / GitHub Release / CFR 反编译这些操作变成菜单 | 不想记命令行的开发者 |

> ⚠️ **API 工具包的设计前提**：TC4 停留在 1.7.10 最终版，`meta` / 矿辞 / `Thaumcraft.XXX` 前缀这类"魔法字符串"**永远不会再变**，所以封装是安全的。如果你做的是 TC6 或更高版本，部分常量需要重写。

---

## 二、环境要求

| 项目 | 要求 |
|------|------|
| Minecraft | 1.7.10 |
| Forge | 1.7.10-10.13.4.1614 或更新 |
| Java | **JDK 8**（1.7.10 不支持更高版本） |
| 前置 Mod | **Thaumcraft 4.2.3.5**（编译期需 `deobf` jar） |
| 构建工具 | Gradle Wrapper（仓库自带 `gradlew.bat`） |
| 工具箱 | Windows + **PowerShell 5.1+**（脚本里用了 `Tee-Object -Variable` 等特性） |
| 可选 | **GitHub CLI (`gh`)** —— 只在用 `[6] 打标签 + 自动 Release` 时需要 |

---

## 三、仓库结构

```
ThaumicSurvival-Addon-1.7.10-Mod/
├── src/main/java/
│   └── com/kongtai/thaumicsurvival/
│       ├── api/thaumcraft/
│       │   ├── tcapiusetools/      ← 物品/方块/要素等"词典"
│       │   │   ├── TCAspects.java
│       │   │   ├── TCItems.java
│       │   │   ├── TCBlocks.java
│       │   │   ├── TCOreDict.java
│       │   │   ├── TCEntities.java
│       │   │   ├── TCParticles.java
│       │   │   └── TCSounds.java
│       │   └── thaumcrafttools/     ← 配方 / 研究工具
│       │       ├── TCRecipes.java
│       │       └── TCResearchHelper.java
│       ├── thaumcraftwork/          ← Mod 本体逻辑
│       └── ...
├── 启动工具箱.ps1        ← 主控台
├── Gradle脚本.ps1        ← Gradle 模块
├── GitHub脚本.ps1        ← GitHub 模块
├── 反编译脚本.ps1        ← CFR 模块
├── tc4_tree.html         ← 研究树可视化
└── build.gradle
```

> 💡 两个包名分得很清楚：
> - `tcapiusetools` = **"查表工具"**（把 TC 里的东西翻译成人类名字）
> - `thaumcrafttools` = **"操作工具"**（帮你注册配方、注册研究）

---

## 四、API 工具包

### 4.1 类总览

| 类 | 一句话说明 |
|----|-----------|
| `TCAspects` | 要素别名 + `getTag()` 拉丁文常量 + `AspectList` 快捷构造 |
| `TCItems` | `ConfigItems.itemXxx + meta` → 有名字的静态方法 |
| `TCBlocks` | `ConfigBlocks.blockXxx + meta` → 有名字的静态方法 |
| `TCOreDict` | `"oreIron"` 这类矿辞字符串 → 常量 + `dye(meta)` 辅助 |
| `TCEntities` | 研究/实体触发的实体名 → 字符串常量（原版 + `Thaumcraft.` 前缀） |
| `TCParticles` | `client.fx` 下所有 `FXxxx` 类 → `@SideOnly(CLIENT)` 静态方法 |
| `TCSounds` | `sounds.json` 里 66 个事件 → 常量 + 播放方法（**两端都能调**） |
| `TCRecipes` | `ThaumcraftApi` 注册方法封装，参数顺序更清晰 |
| `TCResearchHelper` | 研究文本页拼串、镜像研究、分类 key 常量 |

---

### 4.2 TCAspects —— 要素大词典

**解决什么问题**：写配方时总是记不住 `Aspect.FIRE` 的 tag 是 `"ignis"`，写 NBT 时又得手拼字符串。

```java
import static com.kongtai.thaumicsurvival.api.thaumcraft.tcapiusetools.TCAspects.*;

// 1. 直接使用 Aspect 对象（等价于 Aspect.FIRE）
AspectList list = of(FIRE, 16, MAGIC, 8);

// 2. 写 NBT 时用拉丁文 tag 常量（避免手拼）
nbt.setString("aspect", TAG_FIRE);   // → "ignis"

// 3. 常用构造快捷方式
primal(8);                   // 六原质各 8 点
single(FIRE, 100);           // 只有火 100
each(FIRE, WATER, AIR);      // 每种 1 点

// 4. 预置模板（写注魔配方时直接拿来用）
infusionAnvilBase();         // 金属 8 / 工具 4 / 工艺 4 / 地 4 / 火 2
greedyAppleBase();           // 火 32 / 生命 48 / 魔力 64 / 贪婪 64 / 饥饿 32
```

> 支持的要素全部来自 TC4 的 `Aspect` 类，一共 6 个原质 + 40+ 复合要素，已按中文拼音排序。

---

### 4.3 TCItems —— 物品大词典

**解决什么问题**：`new ItemStack(ConfigItems.itemResource, 1, 2)` 你永远想不起来 `meta 2` 是神秘锭。

```java
import static com.kongtai.thaumicsurvival.api.thaumcraft.tcapiusetools.TCItems.*;

// 旧写法（反人类）
new ItemStack(ConfigItems.itemResource, 1, 2);

// 新写法（一眼看懂）
thaumiumIngot();
quicksilver();
knowledgeFragment();
shardFire();
wandCapGold();
golemCoreHarvest();
```

**分组索引**（类里也分好了 Section）：

| Section | 内容 | 示例方法 |
|---------|------|---------|
| 1 | `itemResource` 通用资源 | `alumentum()`, `nitor()`, `thaumiumIngot()` |
| 2 | 原始碎片 | `shardAir()`, `shardBalanced()` |
| 3 | 金属粒 / 矿簇 | `nuggetIron()`, `clusterGold()` |
| 4 | 源质安瓿 | `phialEmpty()`, `phialFilled()` |
| 5–7 | 元始之矢 / 法杖杖端 / 杖柄 | `primalArrowFire()`, `wandCapVoidCharged()` |
| 8–11 | 傀儡核心 / 傀儡 / 升级 / 饰件 | `golemCoreSorting()`, `golemThaumium()` |
| 12 | 邪术物品 | `eldritchEye()`, `primalPearl()` |
| 13 | 饰品坯料 | `baubleRing()` |
| 14–15 | 藏宝袋 / 钥匙 | `lootBagRare()`, `keyGold()` |
| 16 | 符文护盾 / 魔力存储 | `amuletRunic()`, `ringRunicCharged()` |
| 17–24 | 单品 / 工具 / 盔甲 / 法杖核心 | `thaumometer()`, `pickVoid()`, `focusFire()` |
| 25 | **原版**物品快捷方式 | `diamond()`, `goldIngot()`, `blazeRod()` |

> 💡 **每个方法都返回新实例**，不存在"共享 ItemStack 被改坏"的问题。

---

### 4.4 TCBlocks —— 方块大词典

用法跟 `TCItems` 完全一致：

```java
import static com.kongtai.thaumicsurvival.api.thaumcraft.tcapiusetools.TCBlocks.*;

crucible();
arcaneWorkbench();
infusionMatrix();
jar();
table();
```

**注意**：每个方法返回的是 **`ItemStack`（`ItemBlock` 形式）**，不是 `Block` 对象。
- 写配方 → 直接用（配方接口要 `ItemStack`）
- 直接放方块 → 用 `ConfigBlocks.blockXxx`，不要用这个类

**不封装的方块**（没有正常物品形式）：
- `blockFluidPure` / `blockFluidDeath` → 用 `TCItems.bucketPure()` / `bucketDeath()`
- `blockDoubleSlabWood` / `Stone` → 用 `slabWood()` / `slabStone()`
- `blockEldritchPortal` / `blockNothing` → 技术性方块

---

### 4.5 TCOreDict —— 矿辞名大词典

**解决什么问题**：矿辞名拼错不会报错，只会在运行时静默失败 —— 这是最恶心的 bug。

```java
import static com.kongtai.thaumicsurvival.api.thaumcraft.tcapiusetools.TCOreDict.*;

// 拼错也是 null，但不报错
new ShapedOreRecipe(output, "SSS", "SSS", 'S', "ingotThaumiun"); // ❌ 拼错

// 用常量，IDE 会帮你补全
new ShapedOreRecipe(output, "SSS", "SSS", 'S', INGOT_THAUMIUM); // ✅
```

**特殊用法：按 meta 取染料**

```java
dye(0);   // → "dyeBlack"
dye(15);  // → "dyeWhite"
dye(99);  // → "dyeWhite"（越界保护）
```

**易混淆的两个常量**：
- `DUST_GLOWSTONE = "dustGlowstone"`（TC4 写法）
- `GLOWSTONE = "glowstone"`（原版写法）

写 TC4 配方时用前者，写原版配方时用后者。

---

### 4.6 TCEntities —— 实体名大词典

写研究触发、刷怪时用：

```java
import static com.kongtai.thaumicsurvival.api.thaumcraft.tcapiusetools.TCEntities.*;

// 原版实体（纯类名，不加前缀）
research.setEntityTriggers(new String[]{ ZOMBIE, SKELETON, ENDERMAN });

// TC 实体（带 "Thaumcraft." 前缀）
research.setEntityTriggers(new String[]{ TC_WISP, TC_FIREBAT, TC_PECH });

// 内部注册名（不带前缀，一般用在 registerModEntity / 刷怪蛋）
REG_GOLEM   // → "Golem"
```

**易踩坑**：`WITHER_SKELETON` 的实体名其实还是 `"Skeleton"`，要靠 NBT `SkeletonType=1` 区分，不要写成 `"WitherSkeleton"`。

---

### 4.7 TCParticles —— 粒子大词典

**重要特性**：所有方法都带 `@SideOnly(CLIENT)` + `if (!w.isRemote) return;` 双保险。
- **客户端**调 → 出粒子
- **服务端**调 → 静默跳过，不会崩

```java
import static com.kongtai.thaumicsurvival.api.thaumcraft.tcapiusetools.TCParticles.*;

// 最常用：闪光
sparkle(w, x, y, z, COLOR_YELLOW, 4);

// 组合场景（一次出多个）
critAtEntity(target);            // 暴击
spellCast(w, x, y, z);           // 施法
fireHit(w, x, y, z, lookVec);    // 火焰命中
killFeedback(w, x, y, z);        // 击杀反馈

// 光束 / 闪电
beamWand(w, player, tx, ty, tz, 0.6F, 0.2F, 0.8F, 20, 0, 0.15F);
lightningAttack(w, x1, y1, z1, x2, y2, z2);

// 从 Aspect 取颜色
aspectBurst(w, x, y, z, TCAspects.FIRE);
```

> 💡 **服务端要出粒子怎么办**？
> 需要自己加网络包：`服务端判定 → 发包 → 客户端 onMessage 里调 TCParticles.xxx(...)`。
> TC4 自带的 `PacketFXZap` / `PacketFXBlockSparkle` 可以照抄。

---

### 4.8 TCSounds —— 音效大词典

**和粒子的关键区别**：音效**两端都能调**。
- 服务端调 → 原版网络自动同步给附近玩家
- 客户端调 → 只有自己听到

```java
import static com.kongtai.thaumicsurvival.api.thaumcraft.tcapiusetools.TCSounds.*;

// 最常用
swing(w, x, y, z);          // 挥击
crit(w, x, y, z);           // 暴击（血肉命中，gore 音效）
spellCast(w, x, y, z);      // 施法
bubble(w, x, y, z);         // 坩埚冒泡

// 组合场景（配合粒子用）
combatCrit(w, x, y, z);             // 配 TCParticles.critAtEntity(target)
combatSpellCast(w, x, y, z);        // 配 TCParticles.spellCast(...)
```

**注意**：事件名**必须带 `thaumcraft:` 前缀**，这就是为什么用常量而不是手拼字符串。

---

## 五、配方注册（TCRecipes）

把 `ThaumcraftApi` 的方法包了一层，**参数顺序固定为：研究 key → 输出 → 消耗/风险 → 材料**。

### 5.1 注魔配方

```java
import static ...thaumcrafttools.TCRecipes.*;
import static ...tcapiusetools.TCAspects.*;

infusion(
    "THAUMICSURVIVAL_ANVIL",              // 研究 key
    new ItemStack(ModBlocks.anvil),       // 输出
    4,                                    // 不稳定度
    of(METAL, 8, TOOL, 4, CRAFT, 4, EARTH, 4, FIRE, 2), // 源质
    TCBlocks.anvil(),                     // 中心物品
    new ItemStack[] {                     // 基座材料
        TCItems.thaumiumIngot(),
        TCItems.thaumiumIngot(),
        TCItems.diamond(),
        new ItemStack(Blocks.obsidian)
    }
);
```

### 5.2 坩埚配方

```java
// 催化剂是 ItemStack
crucible("MY_KEY", output, TCItems.thaumiumIngot(), of(FIRE, 4, MAGIC, 2));

// 催化剂是矿辞（自动兼容其他模组的铁锭）
crucibleOre("MY_KEY", output, TCOreDict.INGOT_IRON, of(FIRE, 4));
```

### 5.3 奥术工作台

```java
// 有序
arcaneShaped("MY_KEY", output, of(AIR, 20, ORDER, 10),
    new Object[] {
        "ABA",
        "BCB",
        "ABA",
        'A', TCItems.goldIngot(),
        'B', TCItems.ironIngot(),
        'C', TCItems.diamond()
    });

// 无序
arcaneShapeless("MY_KEY", output, of(FIRE, 10),
    TCItems.ironIngot(),
    TCItems.ironIngot(),
    TCItems.goldIngot());
```

### 5.4 原版工作台 / 熔炉

```java
workbenchOre(output, new Object[]{ "SSS", "SSS", 'S', TCOreDict.INGOT_THAUMIUM });
workbenchOreShapeless(output, TCItems.thaumiumIngot(), new ItemStack(Blocks.obsidian));
smelting(input, output, 0.5F);
```

---

## 六、研究节点（TCResearchHelper）

`ResearchItem` 的参数太多，本项目**不强行封装**，只把两个真正痛的点包了一下：文本页拼串、镜像研究。

### 6.1 创建研究节点（原生写法 + Helper）

```java
ResearchItem research = new ResearchItem(
    "MY_KEY",                              // 研究 key
    CATEGORY_MY_MOD,                       // 分类（Helper 提供常量）
    of(METAL, 4, MAGIC, 2),                // 要素
    3, 2,                                  // 坐标（col, row）
    TCItems.thaumiumIngot()                // 图标
).setTitle("tc.research_name.MY_KEY")
 .setText("tc.research_text.MY_KEY")
 .setParents(RESEARCH_INFUSION)          // 前置研究（Helper 提供常量）
 .setPages(TCResearchHelper.textPages("MY_KEY", 3))  // 3 页文本
 .registerResearchItem();
```

### 6.2 镜像研究（借用原版研究）

```java
// 把原版的"炽心镐"研究，复制一份到你的分类里
TCResearchHelper.mirror(
    "MIRROR_PICK",          // 新 key
    CATEGORY_MY_MOD,        // 你的分类
    "ARTIFICE",             // 原分类
    "ELEMENTALPICK",        // 原 key
    3, 2,                   // 坐标
    TCItems.pickElemental() // 图标
);
```

> ⚠️ 镜像研究必须在 `postInit` 阶段调用，`init` 阶段原研究还没加载完。

### 6.3 扭曲值

```java
TCResearchHelper.warp("MY_KEY", 3);          // 给研究加扭曲
TCResearchHelper.warpItem(stack, 2);         // 给物品加扭曲
```

---

## 七、完整示例：从 0 加一个"注魔铁砧"

```java
// 1. 定义方块/物品
public static Block myAnvil;
public static Item myAnvilItem;

// 2. init 阶段注册
myAnvil = new BlockMyAnvil().setBlockName("my_anvil");
GameRegistry.registerBlock(myAnvil, "my_anvil");

// 3. 加配方
TCRecipes.infusion(
    "MY_ANVIL_RESEARCH",
    TCBlocks.anvil(),                 // 复用 TC 原版铁砧物品作输出
    4,
    TCAspects.infusionAnvilBase(),    // 预置模板
    TCItems.thaumiumIngot(),          // 中心
    new ItemStack[] {
        TCItems.thaumiumIngot(), TCItems.thaumiumIngot(),
        TCItems.diamond(),       TCItems.diamond()
    }
);

// 4. postInit 阶段加研究
ResearchItem r = new ResearchItem(
    "MY_ANVIL_RESEARCH",
    TCResearchHelper.CATEGORY_MY_MOD,
    TCAspects.of(TCAspects.METAL, 4, TCAspects.CRAFT, 2),
    0, 0,
    TCBlocks.anvil()
)
.setTitle("tc.research_name.MY_ANVIL")
.setText("tc.research_text.MY_ANVIL")
.setParents(TCResearchHelper.RESEARCH_INFUSION)
.setPages(TCResearchHelper.textPage("MY_ANVIL", 1))
.registerResearchItem();
```

再配上语言文件：

```
tc.research_name.MY_ANVIL=注魔铁砧
tc.research_text.MY_ANVIL=砧上生花。
tc.research_page.MY_ANVIL.1=用稀有材料强化的铁砧……
```

完工。

---

## 八、Mod 开发工具箱

一套 PowerShell 脚本，把命令行操作变成菜单。**双击 `启动工具箱.ps1` 即可**。

> 前置：Windows + PowerShell 5.1+（Win10/11 自带）。首次运行可能需要执行策略放行：
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```

### 8.1 启动工具箱.ps1（主控台）

```
 [1] 进入 Gradle 模块（构建 / 运行 / 编译）
 [2] 进入 GitHub 模块（提交 / 推送 / 发布）
 [3] 进入反编译模块（CFR 反编译 / 目录树生成）
 [q] 退出主控台
```

只是**路由**，实际功能都在下面三个子脚本里。

---

### 8.2 Gradle脚本.ps1（构建 / 运行）

```
 [0] stop           停止 Gradle 守护进程（手动兜底）
 [1] clean build    重置并重新编译（失败自动诊断 + 必要时 stop 重试）
 [2] build          常规编译 + 打包（产物在 build/libs/）
 [3] spotlessApply  自动格式化代码（GTNH 必跑，提交前必用）
 [4] runClient      启动 Minecraft 客户端进行测试
 [5] runServer      启动 Minecraft 服务端
 [6] clean          清理 build/ 文件夹
 [7] dependencies   查看依赖树（排查冲突）
 [8] --stacktrace   带完整错误堆栈的构建（定位报错首选）
 [9] tasks          查看当前项目所有可执行任务
```

**`[1] clean build` 的智能之处**：

```
跑 clean build
  ├─ 成功 → 完事
  └─ 失败 → 扫日志里的关键词
              ├─ 出现 "being used by another process" / "无法删除" / "拒绝访问"
              │    → 判定为 Gradle 守护进程锁文件
              │    → 自动执行 --stop
              │    → 自动重试一次
              └─ 没有锁文件关键字
                   → 判定为代码/依赖问题，不重试
                   → 提示你用 [8] --stacktrace 排查
```

> 为什么需要这个？因为 Windows 下 `build/` 文件夹被 Gradle daemon 锁住是**最常见的假失败**。手动处理要依次输入 `gradlew --stop`、`gradlew clean build`，脚本帮你自动化了。

---

### 8.3 GitHub脚本.ps1（提交 / 推送 / Release）

```
 [1]  首次初始化仓库          ← 新项目第一次推送到 GitHub
 [2]  日常上传               ← 改了代码，提交并推送
 [3]  拉取远程更新           ← 别人改了仓库，或你在别的电脑改了
 [4]  查看当前状态
 [5]  生成/更新 .gitignore  ← Minecraft 项目专用
 [6]  打版本标签并推送      ← 可选：自动创建 Release 上传 jar
 [7]  新建/切换分支
 [8]  撤销最近一次提交      ← 保留改动，仅撤销 commit
 [9]  彻底放弃本地改动      ← 危险，需二次确认
 [10] 查看/修改远程地址
 [11] 用浏览器打开 GitHub 仓库页面
 [12] 检查 Git 环境
 [13] 更多工具（小抽屉）
```

**几个亮点**：

- **`[1] 首次初始化`** 会自动写入一份 Minecraft Mod 专用 `.gitignore`，包含 `.gradle/`、`build/`、`run/`、`.idea/`、`*.log`、`reference/` 等规则，避免一上来就把 `build/` 传上去。
- **`[6] 打版本标签`** 有**双模式**：
  - 模式 1（默认）：只打 tag 并 push
  - 模式 2：打 tag + 自动创建 GitHub Release + 上传 `build/libs/` 下的 jar（自动排除 `-sources` / `-dev` / `-javadoc`）
  - 模式 2 需要 `gh` CLI：`winget install --id GitHub.cli` 然后 `gh auth login`。**没装也不影响模式 1**。
- **`[13] 小抽屉`** 里还有：查看/删除 Release、上传额外文件、`git log --graph`、清理已合并分支、查看 jar 产物、`git gc` 优化。

**`.gitignore` 里 `reference/` 的意义**：你自己放的"参考源码"文件夹不进版本控制，避免误传别人的代码。

---

### 8.4 反编译脚本.ps1（CFR 反编译 / 目录树）

```
 [1] CFR 反编译（批量 jar / 自定义输出名 / 高级选项）
 [2] 生成目录结构树（自定义文件名，存当前目录）
 [3] 设置 / 修改 CFR 路径
 [4] CFR 功能说明 & 新手常见问题
```

**核心流程**（`[1]`）：

1. 设置 CFR 路径（`[3]`，可以拖拽 `cfr-0.152.jar` 到窗口自动填路径）
2. 扫描目标目录下所有 `.jar`
3. 选择处理全部 / 指定编号
4. 指定输出根目录（默认 `./decompiled`）
5. 选命名方式（自动 / 加前缀）
6. **高级选项**：
   - 直接回车 = 默认推荐配置（utf8 / 不生成注释 / 静默）
   - 需要时再开：`--extraclasspath`（解决"找不到类"）、`--enableclassfilter`（跳过第三方库加速）

**常见问题**：

| 现象 | 处理 |
|------|------|
| 中文乱码 | 编码从 `utf8` 改成 `GBK` |
| 大量"找不到类" | 设置 `--extraclasspath` 指向模组 `libs/` 或依赖目录 |
| 超大 fat jar 反编译很慢 | 开 `--enableclassfilter`（但可能跳过你想看的库） |
| 代码里变量名很怪（`var1$`） | 开 `--renameillegalidents` |

**`[2] 生成目录树`** 会在当前目录输出一个 `.txt`，格式类似：

```
目录树: C:\projects\MyMod
生成时间: 2026-01-01 12:00:00
============================================================
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── kongtai/
└── build.gradle
```

用来贴到 Wiki / Issue 里描述结构特别方便。

---

## 九、TC4 研究树可视化工具

`tc4_tree.html` 是一个**单 HTML 文件**，浏览器直接打开就能用，专门用来规划 TC4 研究节点坐标。

**功能**：

| 操作 | 说明 |
|------|------|
| **双击空白处** | 新建节点，弹窗输入名字 |
| **双击节点** | 改名 |
| **右键节点/连线** | 删除 |
| **拖拽模式**（默认） | 拖动节点移动位置 |
| **连线模式** | 点 A 再点 B，画一条线 |
| **拖拽空白处** | 平移整个画布 |
| **📥 导出坐标** | 按 F12 打开控制台，复制导出文本 |

**导出的文本长这样**：

```
// === 节点坐标列表 ===
注魔铁砧 => X: 3, Y: 2
魔铸金苹果 => X: 4, Y: 2

// === 连线关系 (谁连谁) ===
注魔铁砧 --> 魔铸金苹果
```

把这段直接翻译成 `new ResearchItem(..., col, row, ...)` 和 `.setParents(...)` 就行，不用再靠纸笔算坐标了。

---

## 十、常见问题 FAQ

### Q1: 编译时报 `ConfigItems.itemXxx` 找不到？

TC4 的 `ConfigItems` / `ConfigBlocks` 是 `thaumcraft.common.config` 包下的类。检查两点：
1. `build.gradle` 里是否引了 TC4 的 deobf jar
2. import 是否正确：`import thaumcraft.common.config.ConfigItems;`

### Q2: 我的工具类包名要不要改？

**建议保留 `tcapiusetools` / `thaumcrafttools`**，跟本项目保持一致，方便别人直接拷贝你的类到自己的项目。

### Q3: `TCParticles` 里的 `@SideOnly(CLIENT)` 方法被服务端调用会崩吗？

**不会**。方法内还做了 `if (!w.isRemote) return;` 双保险，服务端调用 = 空操作。但**方法本身**在有 `@SideOnly(CLIENT)` 的情况下被服务端**直接**（非反射）调用会 `NoClassDefFoundError`。正确的做法是：服务端只调 `TCSounds`，或者通过包转发到客户端再调 `TCParticles`。

### Q4: `TCAspects.primal(int base, int... multipliers)` 怎么用？

第一个参数是基准值，后面是 6 个倍率（AIR / EARTH / FIRE / WATER / ORDER / ENTROPY）：

```java
primal(10, 1, 2, 3, 4, 5, 6);
// AIR 10, EARTH 20, FIRE 30, WATER 40, ORDER 50, ENTROPY 60
```

### Q5: 工具箱报 "无法加载文件 … 未对文件进行数字签名"？

执行策略问题。在 PowerShell 里跑一次：

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

之后这个用户下都不用再设。

### Q6: `[6] Release 模式` 报 `gh: command not found`？

装 GitHub CLI：

```powershell
winget install --id GitHub.cli
# 然后重启终端，执行：
gh auth login
```

登录后 `[6]` 模式 2 才可用。**不装也不影响模式 1（纯打 tag + push）**。

### Q7: `[9] 彻底放弃本地改动` 是不是很危险？

是。它会执行 `git reset --hard HEAD` + `git clean -fd`，**所有未提交改动全部丢失，无法恢复**。脚本里已经要求**大写 `YES`** 二次确认，还是建议你操作前先跑一遍 `[4]` 看看有哪些改动。

### Q8: 反编译出来的代码为什么不能直接编译？

反编译是"猜"源码，不是还原源码。变量名、注释、泛型细节可能丢失，`Lambda` / `switch` 的还原也可能和原写法不同。**用来读逻辑、抄思路没问题**，想直接扔回项目里编译通常还要手动修类型错误。

---

## 十一、贡献指南

- **提交代码前**：
  1. 跑 `Gradle脚本.ps1` → `[3] spotlessApply`（GTNH 项目必跑）
  2. 跑 `Gradle脚本.ps1` → `[1] clean build` 确认能过
  3. 用 `GitHub脚本.ps1` → `[2] 日常上传` 提交
- **新 API 方法**：请加到对应类的正确 Section，并在 JavaDoc 里写上 TC4 依据（翻译 key / `ConfigItems` 行号等）
- **工具脚本**：请保持"傻瓜式"原则 —— 能按回车就别让人记参数
- **提交 Issue**：请附上 `[12] 检查 Git 环境` 的输出，以及完整的报错信息

---

*ThaumicSurvival Addon — 让写 TC4 附属不再靠背 meta。*