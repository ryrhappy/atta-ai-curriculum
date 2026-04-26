<div align="center">

# 🤖 ATTA AI创客实战营

### 面向 12-18 岁青少年的开源 AI 教育课程体系

**AI Education Infrastructure for the Next Generation**

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Curriculum](https://img.shields.io/badge/Tracks-3%20Age%20Groups-blue)](./curriculum/)
[![Made with ❤️](https://img.shields.io/badge/Made%20with-ATTA-orange)](https://github.com/ryrhappy/atta-ai-curriculum)

<img src="https://raw.githubusercontent.com/ryrhappy/atta-ai-curriculum/main/assets/atta-banner.png" alt="ATTA - AI Teaching & Training Assistant" width="600"/>

*ATTA（阿塔）— 你的 AI 学习伙伴，液态金属球体中的蓝橙光芒，照亮每一个创意*

</div>

---

## 🎯 项目定位

**ATTA AI创客实战营** 是一套开源的 AI 青少年教育基础设施——我们不办学，让所有人都能办学。

类比：**ATTA 做的是 AI 教育界的 Kubernetes**。

### 核心差异化

| 维度 | 传统 AI 课 | ATTA AI创客实战营 |
|------|-----------|------------------|
| 教学方式 | 讲理论+做练习 | 解决真实问题+产出真实项目 |
| 作品类型 | 课堂小作业 | 可访问网站/可运行 APP/可参赛作品 |
| 伦理位置 | 最后一节课提一下 | 每节课 3-5 分钟+独立伦理课+项目伦理审查 |
| 教师背景 | 教育学背景 | 独立开发者，做真实产品的人 |
| 竞赛衔接 | 泛泛而谈 | 每课标注赛事能力项+专属竞赛冲刺模块 |

---

## 📚 分龄三轨体系

```
┌─────────────────────────────────────────────────┐
│           ATTA AI创客实战营 · 三阶九级体系          │
├─────────────┬──────────────┬────────────────────┤
│  启蒙轨道    │   进阶轨道     │    竞赛轨道         │
│  3-4年级    │   5-6年级     │    7-9年级         │
│  (8-10岁)   │  (10-12岁)   │   (12-15岁)        │
├─────────────┼──────────────┼────────────────────┤
│ 可视化成果   │ 项目制作品    │ 竞赛级作品          │
│ 发朋友圈     │ 可展示+可参赛  │ 直接对标赛事        │
│ 培养兴趣     │ 建立能力      │ 冲击奖项            │
└─────────────┴──────────────┴────────────────────┘
```

| 轨道 | 年龄 | 课时 | 核心产出 | 对标赛事 |
|------|------|------|---------|---------|
| 🌱 启蒙 | 8-10 岁 | 12课×60min | 可视化作品(发朋友圈) | NOC 数字创作初级 |
| 🔨 进阶 | 10-12 岁 | 18课×90min | 3个真实项目+竞赛冲刺 | NOC/蓝桥杯 |
| 🏆 竞赛 | 12-15 岁 | 12课×120min | 竞赛级作品+参赛全程 | NOC/蓝桥杯/宋庆龄奖 |

👉 完整课程大纲: [curriculum/outline.md](./curriculum/outline.md)

---

## 🏗️ 项目结构

```
atta-ai-curriculum/
├── README.md                    # 你正在看的这个文件
├── LICENSE                      # CC BY-NC-SA 4.0
├── curriculum/                  # 课程体系
│   ├── outline.md               # 分龄三轨完整大纲
│   ├── starter/                 # 🌱 启蒙轨道 (8-10岁)
│   │   ├── overview.md          # 轨道概述+技能树
│   │   └── lessons/             # 12课教案
│   ├── builder/                 # 🔨 进阶轨道 (10-12岁)
│   │   ├── overview.md          # 轨道概述+技能树
│   │   ├── module-a-creative/   # AI创意工坊 (6课)
│   │   ├── module-b-dev/        # AI开发工坊 (6课)
│   │   └── module-c-contest/    # 竞赛冲刺 (6课)
│   └── champion/                # 🏆 竞赛轨道 (12-15岁)
│       ├── overview.md          # 轨道概述+技能树
│       └── lessons/             # 12课教案
├── trial-classes/               # 体验课设计
│   ├── starter-magic-studio.md  # AI魔法画室 (启蒙)
│   ├── builder-creator.md       # AI造物主 (进阶)
│   └── champion-hackathon.md    # AI黑客马拉松 (竞赛)
├── ethics/                      # AI伦理教育模块
│   ├── framework.md             # 伦理教育框架
│   └── cases/                   # 伦理案例库
├── ai-toolkit/                  # AI辅助课件生成工具
│   ├── prompt-templates/        # Prompt模板库
│   └── curriculum-generator/    # 课程大纲自动生成器
├── assets/                      # 品牌素材
│   └── atta-banner.png          # ATTA品牌图
└── CONTRIBUTING.md              # 贡献指南
```

---

## 🤖 ATTA — AI Teaching & Training Assistant

ATTA（阿塔）是本课程的 AI 助手，贯穿所有教学环节：

- **课前**: 自动生成教案、PPT、任务单
- **课中**: 实时答疑、Prompt 辅导、作品点评
- **课后**: 生成学习报告、推荐练习、追踪进度

ATTA 的核心能力来自 **AI 辅助批量课件生成引擎**——基于开源并行计算框架，让一个老师也能产出整套课程资源。

---

## 🔧 AI 辅助课件生成（OPC 定位）

本项目在 OPC（开放并行计算）赛道的核心贡献：

1. **开源课程框架** — 标准化的课程接口，任何人可扩展新轨道
2. **AI 批量课件生成** — 输入课程大纲 → 自动生成教案/PPT/任务单/评价量表
3. **教育基础设施标准接口** — 定义 AI 教育工具的通用数据格式

```
输入: 课程大纲 YAML
  ↓ ATTA Engine (并行处理)
输出: 教案.md + PPT.pptx + 任务单.pdf + 评价量表.json
```

---

## 🚀 快速开始

### 使用课程

1. Clone 本仓库
2. 阅读 [curriculum/outline.md](./curriculum/outline.md) 选择适合的轨道
3. 按照教案顺序开课

### 贡献课程

1. Fork 本仓库
2. 在对应轨道目录下添加/修改教案
3. 提交 PR（详见 [CONTRIBUTING.md](./CONTRIBUTING.md)）

---

## 📜 政策依据

- 教育部《中小学人工智能通识教育指南》(2025)
- 教育部《中小学生成式人工智能使用指南》(2025)
- 白名单赛事: 蓝桥杯、NOC、宋庆龄奖、青少年 AI 创新挑战赛

---

## 📄 License

本课程内容采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 协议。

- ✅ 可自由分享和改编
- ✅ 必须署名 (ATTA AI创客实战营)
- ❌ 不可商用（B2B 授权请联系作者）
- ✅ 相同协议共享

代码部分（AI 工具、生成器）采用 MIT 协议。

---

<div align="center">

**ATTA AI创客实战营** — 让每个孩子都能用 AI 创造未来

Made with 💙 by [伊阿雅](https://github.com/ryrhappy)

</div>
