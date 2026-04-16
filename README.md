# 鸿蒙 HarmonyOS NEXT 应用开发技能 (harmonyos-app-dev)

> WorkBuddy / CodeBuddy AI Agent 的专属开发技能库，萃取自 OpenHarmony 官方文档、一线实战经验及真实项目踩坑记录，覆盖从环境搭建到上架审核的全链路。

[📖 在线阅读 SKILL.md](./SKILL.md) · [🚀 快速上手](#快速上手) · [📋 章节导航](#章节导航) · [🔗 关联项目](#关联项目)

---

## ✨ 核心特色

| 特色 | 说明 |
|------|------|
| 🏗️ **全链路覆盖** | 22 个章节，从技术选型 → 环境搭建 → ArkTS 开发 → 调试排坑 → 上架审核 |
| 🛠️ **真实踩坑** | 来自 OpenClaw 鸿蒙版 App 的 **40+ 实战问题**：27 个 ArkTS 编译错误 + 7 个构建配置错误 + 5 个运行时错误 |
| ⚡ **V1/V2 决策树** | 帮你判断项目应使用 `@Observed`/`@State`（V1）还是 `@ObservedV2`/`@Trace`（V2），并提供混用崩溃的完整修复方案 |
| 🔍 **ArkTS 严格模式手册** | 对象字面量/for...in/动态 import/弃用 API 的正确写法对照表 |
| 📱 **Stage 模型 + 卡片开发** | UIAbility 生命周期、跨设备流转、元服务开发的完整指南 |
| 🚀 **性能优化 & hdc 调试** | 实机测试技巧、内存优化、hvigor 构建调参、hilog 日志抓取 |

---

## 📋 章节导航

| # | 章节 | 核心内容 |
|---|------|---------|
| 一 | 技术栈全景 | ArkTS / 仓颉、Stage / FA 模型、工具链全景 |
| 二 | 环境搭建与项目创建 | DevEco Studio / SDK / HUAWEI DevEco Loader / 创建第一个应用 |
| 三 | ArkTS 语言核心 | 类型系统 / 接口 / 泛型 / 模块系统 / 装饰器 |
| 四 | Stage 模型与 UIAbility 生命周期 | Stage vs FA、Ability 生命周期、跨设备拉起 |
| 五 | ArkUI 声明式开发 | @Component / @Builder / @Extend / 动画 / 手势 |
| 六 | 路由与导航 | Router / Navigation / HPP 跨语言调用 |
| 七 | 网络请求与数据存储 | HTTP / WebSocket / AppStorage / Preferences / RDB |
| 八 | 线程模型与并发 | TaskPool / Worker / Sendable / 主线程安全 |
| 九 | 权限与安全 | 权限分类 / ACL 申请 / 加密 / 生物特征识别 |
| 十 | 元服务与卡片开发 | FormExtensionAbility / 卡片模板 / 卡片事件 |
| 十一 | 分布式能力 | 分布式调度 / 跨设备文件访问 / 流转接续 |
| 十二 | 性能优化 | 渲染优化 / 启动优化 / 内存管理 / 包体积控制 |
| 十三 | 调试与排坑 | DevEco 调试器 / hdc / hilog / ArkTS 常见错误 |
| 十四 | WebView 开发 | Web 组件 / JS 交互 / 安全策略 |
| 十五 | 第三方库与 SDK | ohpm 使用 / NPM 包兼容 / 常见 SDK 集成 |
| 十六 | 应用上架审核 | 应用签名 / 上架指南 / 审核规避 |
| 十七 | 学习路径与资源 | 官方文档 / 社区 / 开源项目推荐 |
| 十八 | 速查清单 | Top 30 避坑要点速查表 |
| 十九 | 仓颉编程语言 | 仓颉语法速览 / 与 ArkTS 对比 / 前瞻规划 |
| 二十 | 版本历程参考 | HarmonyOS 历史版本演进 |
| 二十一 | **OpenClaw 踩坑①：27 个 ArkTS 编译错误** | 对象字面量/for...in/动态 import/弃用 API 的完整修复对照表 |
| 二十二 | **OpenClaw 踩坑②：构建配置 & 运行时测试** | hvigor/ohpm/build-profile 错误 + V1/V2 混用崩溃 + @Track getter + hdc 排查命令 |

---

## 🔥 重点章节：OpenClaw 踩坑实战（第二十一 / 二十二章）

这两章是本 Skill 区别于其他鸿蒙开发资料的核心价值——**来自真实项目的完整错误记录**。

### 第二十一章：27 个 ArkTS 编译错误

> 来自 OpenClaw 鸿蒙版 App 迁移至 DevEco 6.0.2 时的实战修复记录。

| 错误类型 | 数量 | 示例 |
|---------|------|------|
| 对象字面量类型错误 | 6+ | `LocalProviderConfig` 等接口必须显式声明 |
| `for...in` 禁止 | 3 | 改用 `Object.keys()` + `for...of` |
| 动态 `import` 不支持 | 2 | 改用静态 `import` |
| 弃用/改名 API | 10+ | `background` → `backgroundColor`、`FontWeight.SemiBold` → `FontWeight.Medium` |
| `@Builder` 链式调用 | 1 | Builder 返回 void，不可链式调用 |
| 路径/文件引用错误 | 3+ | `EntryAbility.ts` vs `.ets` 后缀问题 |

### 第二十二章：构建配置 & 运行时测试

> 四阶段完整踩坑链路，从 hvigor 配置到实机测试。

```
阶段一：构建配置（7个问题）
  hvigorfile.ts 导入路径 → build-profile.json5 → $media:app_icon → module.json5 → EntryAbility 后缀 → JVM 内存 → ohpm 版本冲突

阶段二：ArkTS 编译（27个问题，详见第廿一章）

阶段三：运行时测试（5个问题）
  @ObservedV2 + @State 混用崩溃
  @Track 不追踪 getter（→ UI 不更新）
  @Watch 在 @Observed 类中无效
  Preferences 首次读取 undefined
  HTTP 请求 INTERNET 权限被拒绝

阶段四：V1 vs V2 决策树
  ┌─ Index.ets 使用 @Component + @State
  │   └─ 所有 ViewModel 必须用 @Observed + @Track（V1）
  └─ Index.ets 使用 @ComponentV2 + @Provider
      └─ 所有 ViewModel 必须用 @ObservedV2 + @Trace（V2）
  ⚠️ 两套严禁混用，编译通过但运行时崩溃
```

---

## 🚀 快速上手

### 在 CodeBuddy / WorkBuddy 中使用

当 AI 对话中出现以下触发词时，skill 会自动激活：

```
鸿蒙开发 / HarmonyOS / ArkTS / ArkUI / 鸿蒙避坑
hvigor / ohpm / 鸿蒙编译错误 / ArkTS严格模式
ObservedV2 / Track / Trace / 装饰器混用
鸿蒙运行时错误 / DevEco Studio / Stage模型
```

### 本地安装（离线使用）

```bash
# 方式一：复制到 ~/.workbuddy/skills/（推荐）
cp -r harmonyos-app-dev ~/.workbuddy/skills/

# 方式二：克隆到项目内
git clone https://github.com/zhuang-HE/harmonyos-app-dev.git \
  <your-project>/.workbuddy/skills/harmonyos-app-dev
```

### 离线使用（无需 AI 平台）

```bash
# 查看全部内容（Less 风格）
less SKILL.md

# 搜索关键字
grep -n "ObservedV2" SKILL.md
grep -n "hvigor" SKILL.md

# 导出为 PDF（需要 pandoc）
pandoc SKILL.md -o harmonyos-app-dev.pdf --pdf-engine=xelatex
```

---

## 🔗 关联项目

| 项目 | 说明 |
|------|------|
| [OpenClaw 鸿蒙版 App](https://github.com/zhuang-HE/harmonyos-app-dev) | 本 Skill 的实战来源项目，含完整编译错误修复记录 |
| [OpenHarmony 官方文档](https://docs.openharmony.cn/) | 权威参考 |
| [WorkBuddy](https://www.codebuddy.cn/) | AI Agent 平台，本 Skill 的运行环境 |
| [ArkTS 语法参考](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-writing-arkts-ohos-0000001908875605) | 华为官方 ArkTS 规范 |

---

## 📝 版本历史

| 版本 | 日期 | 更新内容 |
|------|------|---------|
| v1.1.0 | 2026-04-16 | 新增第二十二章「构建配置 & 运行时测试完整踩坑」；新增 hvigor/ohpm/ObservedV2/Track/hdc 等触发词 |
| v1.0.0 | 2026-04-11 | 初始版本，包含 1-21 章；含 OpenClaw 27 个 ArkTS 编译错误实战记录 |

---

## 🤝 贡献

本 Skill 持续更新，欢迎提交 Issue 或 PR：

- **发现错误** → 提 Issue（请附上 DevEco 版本号、错误日志）
- **补充内容** → 直接编辑 `SKILL.md`，遵循现有章节格式
- **踩坑投稿** → 提交 PR，格式参照第二十一 / 二十二章

---

## 📄 许可

MIT License · 欢迎自由使用，但请注明来源。

---

> **维护者**：zhuang-HE  
> **仓库**：https://github.com/zhuang-HE/harmonyos-app-dev  
> **最后更新**：2026-04-16 · v1.1.0
