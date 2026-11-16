# Zephyr Shader / Zephyr 光影

> 中文正文见下，[English](#english) 见文末。

Zephyr 是面向 Minecraft Java Edition 的开源 Iris 光影包，把自然的光照、稳定的时域效果与电影化成像结合在一个可配置、可自由分发的包里。水体与水下光学是本次文档重点描述的部分，其余能力一并列出以便对照。

## 特性 / Features

### 光照与天气 / Lighting & weather
- PCF 软阴影、半透明与彩色阴影、动态手持光。
- 雷雨与厚云、闪电、雨雾、湿滑表面与水洼。

### 天空 / Sky
- 解析大气、程序化夜空、星星、带月相的月亮与月晕、体积云。

### 材质 / Materials
- 彩色与低饱和染色玻璃、遮光玻璃、边缘高光。
- 植被摇曳、叶片与玻璃次表面散射、表面凹凸细节。

### 成像 / Imaging
- AgX 与 ACES 色调映射、自动曝光、柔和高光。
- 可调节的泛光与光晕、时间抗锯齿（TAA）、低调饱和度调色。

### 水体光学 / Water optics
- **分层成像**：界面反射（天空、云、周围景物与屏幕空间射线）与穿过水柱的水体透射分别计算。水雾只衰减水面以下的内容，不再抹去水面倒影与太阳闪光。
- **掠射角门控**：俯视等大入射角场景下抑制屏幕空间假倒影，斜视与掠射方向保留真实反射带。
- **深水浑浊**：随实测水程让固定屏幕倒影与环境混合逐步让位于波长吸收与散射；近岸窄带不会被拉成无限延伸的倒影竖条。
- **水面高光**：使用独立的波纹高光法线生成细碎的太阳闪光带（glitter path），与整体环境反射解耦，掠射方向更明显。
- **水下观感**：水下使用独立于岸上雾的弱消光与散射参数，配合视角相关的水面窗口近似与玩家入水深度调光，近处更清透。
- **水下微粒**：程序化 raymarched 微粒与气泡，呈蓝青色调并与水体消光共同衰减，可用开关一键关闭。
- **统一流速**：波纹、坡度、浪尖与焦散共用同一时间源，流速集中在一个参数，便于整体调快或调慢。

### 可配置 / Configurable
- 游戏内光影包设置提供中英文标签与悬停说明，以及四档性能预设。

## 支持范围 / Requirements

| 项目 | 版本 |
| --- | --- |
| Minecraft | 1.21.1 |
| Mod loader | Fabric 0.18.4 |
| Shader loader | Iris 1.8.x |

其它版本组合未验证，不保证可运行。

## 安装 / Installation

1. 将 `Zephyr` 目录放入 `.minecraft/shaderpacks/`，或将其打包为 zip。
2. 游戏内依次打开 **选项 → 视频设置 → 光影包**，选择 `Zephyr` 并应用。
3. 修改配置后重新选择一次光影包；若调整了选项布局，需要重新选择光影包或重启游戏，加载器会缓存选项定义。

## 光影包设置 / Shader Options

「光影包配置」提供 **四档性能预设**（低 / 中 / 高 / 极致）。预设只调整公开选项，逐档继承，应用后每一项仍可单独修改。设置分为七页，页面顺序与 `shaders/shaders.properties` 一致：

| 页面 | 内容 |
| --- | --- |
| 画质与性能 | TAA、环境光遮蔽、屏幕空间反射、体积光、阴影、云、水洼、闪电、TAA 最小混合 |
| 光照与阴影 | 动态手持光、发光体亮度上限、太阳与天空强度、彩色阴影、阴影柔和度、夜间环境光下限 |
| 天空与大气 | 夜空、星星、月亮与月晕、云量、云密度、大气密度 |
| 泛光与色彩 | 泛光强度与光晕范围、阈值、曝光、饱和度、对比度、色调映射、TAA 抖动 |
| 材质与动画 | 玻璃染色与吸收、磨砂玻璃、边缘高光、波浪、植被与玻璃次表面散射、表面起伏 |
| 天气 | 水洼、雨雾、雷雨云、闪电强度、雾密度 |
| 水体 | 水体体积与吸收、水下雾与能见度、水底可见度与近远层次、波纹与太阳碎闪、焦散与体积光、水下微粒、环境反射与屏幕空间反射 |

水体页选项较多，按功能分组如下（名称以界面标签为准）：

| 分组 | 对应选项 |
| --- | --- |
| 体积与消光 | 水体体积渲染、水下雾密度、水体吸收速率、水体散射速率、水体混合 |
| 水底与层次 | 深水散射色、近场去饱和、近场提亮、水底可见度、岸上焦散 |
| 波纹与高光 | 程序化水面波纹、波纹太阳闪光、闪光强度、水体次表面散射、散射强度 |
| 焦散与光束 | 水体焦散、焦散强度、水下体积光、体积光强度 |
| 水下微粒 | 水下悬浮粒子、粒子密度、粒子亮度、粒子夜间荧光 |
| 水面倒影 | 水面环境反射、反射强度、景物倒影、近处透视保留、云影反射、远场反射让位、屏幕空间反射 |

界面文本与悬停说明提供英文与简体中文，位于 `shaders/lang/`，随游戏语言自动选择，缺失时回退英文。选项定义以 `shaders/shaders.properties` 为准；部分内部常量不出现在界面中，因此不在此逐项列出。

## 仓库结构 / Repository Layout

```text
Zephyr/
├─ shaders/                 # 可分发的 Iris 光影源码
│  ├─ lib/                  # 公共 GLSL 模块与集中参数
│  ├─ lang/                 # en_US.lang / zh_CN.lang
│  ├─ block.properties      # 自定义方块标识
│  ├─ shaders.properties    # 管线配置与选项界面定义
│  └─ *.vsh / *.fsh         # 各渲染阶段程序
├─ CONTRIBUTING.md          # 贡献规范
├─ CODE_OF_PRODUCT.md       # 产品行为准则
├─ NOTICE.md                # 归属与第三方边界
├─ LICENSE                  # Apache License 2.0
└─ README.md
```

## 参与贡献 / Contributing

欢迎通过 Issue 与 Pull Request 反馈问题或提交改进。开发、验证与提交约定见 [`CONTRIBUTING.md`](CONTRIBUTING.md)，产品承诺见 [`CODE_OF_PRODUCT.md`](CODE_OF_PRODUCT.md)，第三方归属见 [`NOTICE.md`](NOTICE.md)。

## 已知限制 / Known Limitations

- 树叶等镂空材质的边缘在远处仍可能有轻微闪烁。
- 阴影分辨率与距离受加载器实际分配限制，相关设置项可能不生效。
- 水下微粒与气泡是加性程序化体积效果，不是对原版气泡粒子的 alpha 折射替换。
- 极低掠射角、头顶水面窗口，以及非默认天气或太阳角度下的水面表现尚未全面复验，实际观感可能随视角变化。
- 完整视差映射、真前向半透明、接触硬化阴影、反射与环境光遮蔽的时域降噪仍在开发中。

## 许可 / License

Zephyr 自有源码与文档以 [Apache License 2.0](LICENSE) 发布。参考光影仅用于技术学习与对比，不属于本仓库的代码或资源来源，详见 [`NOTICE.md`](NOTICE.md)。

---

<a id="english"></a>

## English

Zephyr is an open-source Iris shaderpack for Minecraft Java Edition, combining natural lighting, stable temporal effects and filmic imaging in a configurable, freely redistributable package. Water and underwater optics are described in more detail below; the remaining capabilities are listed for reference.

**Highlights**

- *Lighting & weather:* PCF soft shadows with translucent and coloured casters, dynamic held-item light, storm weather with volumetric clouds, lightning, rain fog and wet-surface puddles.
- *Sky:* an analytic atmosphere with a procedural night sky, stars and a phased moon with halo, plus volumetric clouds.
- *Materials:* stained, low-chroma and tinted glass with edge highlights, waving foliage, leaf and glass subsurface scattering, and surface relief.
- *Imaging:* AgX and ACES tonemapping, auto-exposure, adjustable bloom and halo, temporal anti-aliasing and restrained colour grading.
- *Water optics:*
  - *Layered imaging* — interface reflection (sky, clouds, surroundings and screen-space rays) is computed separately from the water-column transmission, so water fog attenuates only what lies beneath the surface instead of wiping out surface reflections and sun glints.
  - *Grazing-angle gate* — false screen-space reflections are suppressed in top-down views while real reflections are kept at oblique and grazing angles.
  - *Deep-water turbidity* — as measured water path length grows, fixed screen reflections and environment mixing progressively give way to wavelength absorption and scattering, so narrow near-shore bands are no longer stretched into endless reflection columns.
  - *Surface glints* — a dedicated wave-normal term forms a broken sun-glitter path independent of the environment reflection, most visible at grazing angles.
  - *Underwater look* — underwater uses its own weak extinction and scattering instead of the shore fog, with a view-dependent surface-window approximation and player-depth tinting for a clearer near field.
  - *Underwater motes* — procedural raymarched motes and bubbles are tinted cyan, attenuated together with the water, and can be switched off entirely.
  - *Unified flow speed* — wave slope, crests and caustics share a single time source, so flow speed is controlled in one place.
- *Configurable:* four performance presets and bilingual labels/tooltips in the in-game shader options.

**Requirements:** Minecraft 1.21.1, Fabric 0.18.4, Iris 1.8.x. Other combinations are unverified.

**Install:** place the `Zephyr` folder in `.minecraft/shaderpacks/` (or zip it), then enable it under Options → Video Settings → Shader Packs. Re-select the pack after changing configuration; after changing the options layout, re-select the pack or restart the game because the loader caches option definitions.

**Shader Options:** four performance presets (Low / Medium / High / Ultra), each inheriting from the previous one and only touching public options. There are seven pages, in the same order as `shaders/shaders.properties`: Quality & Performance, Lighting & Shadows, Sky & Atmosphere, Bloom & Colour, Materials & Animation, Weather, and Water Volume. The Water Volume page covers volume extinction and fog, water-bottom visibility and near/far layering, ripples and sun glints, caustics and light shafts, underwater motes, and environment and screen-space reflections. A few internal constants do not appear in the interface and are intentionally omitted here. All labels and tooltips are available in English and Simplified Chinese under `shaders/lang/`, selected automatically from the game language with an English fallback.

**Known limitations:** slight distant shimmer on cutout foliage edges; shadow resolution/distance is bounded by the loader's actual allocation; underwater motes and bubbles are additive procedural volumes rather than an alpha-refraction replacement for vanilla bubble particles; water appearance at very low grazing angles, at the surface window overhead, and under non-default weather or sun angles has not been comprehensively re-verified and may vary with viewpoint; full parallax mapping, true forward translucency, contact-hardening shadows and temporal denoising for reflections/AO are still in development.

**Contributing:** see `CONTRIBUTING.md`, `CODE_OF_PRODUCT.md` and `NOTICE.md`. Original code and documentation are licensed under [Apache-2.0](LICENSE).
