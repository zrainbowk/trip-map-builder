# trip-map-builder

> 🗺️ 一个基于 MapLibre GL JS 的交互式旅行地图生成器技能，用于 Operit AI 平台

## 📌 项目说明

本项目基于 [hiyeshu/trip-map-builder](https://github.com/hiyeshu/trip-map-builder) 修改和增强。

## ✨ v2.0.0 修改内容

在原项目基础上，本版本进行了以下修改和增强：

### UI 增强
- **底部导航栏**：新增固定在底部的导航栏，支持在每日行程之间快速切换
- **地图飞行动画（flyTo）**：切换目的地时自动平滑飞行到目标位置
- **详情始终展开**：景点详情默认展开显示，无需额外点击
- **警告框（Alert）**：支持显示重要提示信息（如天气预警、注意事项等）
- **导航 Action Sheet**：支持调用 Apple Maps / Google Maps / 高德地图进行导航

### 深度链接集成
- **小红书深度链接**：点击即可跳转至小红书 App 查看相关笔记
- **大众点评深度链接**：点击即可跳转至大众点评 App 查看商户详情

### 数据结构增强
- **Days 数据结构**：新增 `day` 字段，用于标识行程天数
- **默认支付方式**：新增 `defaultPayment` 字段，标识当地推荐的支付方式
- **环境检测**：自动检测 iOS/Android/微信环境，智能适配深度链接调用方式

## 📁 项目结构

```
trip-map-builder/
├── SKILL.md                  # 技能描述与配置
├── _meta.json                # 技能元数据
├── README.md                 # 项目说明
├── assets/
│   └── template.html         # 地图模板（v2 版本）
└── references/
    ├── trip-planning.md      # 行程规划参考
    └── xhs-research.md       # 小红书研究参考
```

## 🔧 技术栈

- **MapLibre GL JS** — 开源地图渲染引擎
- **Vanilla JS** — 无框架依赖，轻量高效
- **CSS3 Animations** — 流畅的过渡动画

## 📄 License

本项目遵循原项目 [hiyeshu/trip-map-builder](https://github.com/hiyeshu/trip-map-builder) 的许可证。
