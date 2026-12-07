<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/monis-labs-wordmark-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/monis-labs-wordmark-light.png">
    <img alt="Monis Labs" src="assets/monis-labs-wordmark-light.png" height="30">
  </picture>
</p>

[English](README.md) · **简体中文** · [monislabs.com](https://monislabs.com/zh-hans/) · [X (@monislabs)](https://x.com/monislabs) · [技术支持](mailto:support@monislabs.com) · [安全上报](mailto:security@monislabs.com)

---

**Monis Labs**（`Monis Labs LLC`）是一家专注于 Apple 生态的独立软件设计与工程工作室——为看得见精准、感知得到手感、懂得欣赏克制的人，用 Swift 与苹果系统原生框架从零构建精品 iPhone、iPad 与 Mac 应用。

### 使命与愿景

| 维度 | 核心主张 |
| :--- | :--- |
| **底层使命（Mission）** | 以纯粹的原生工程深度与克制审美，打造手感细腻、界面清澈、值得常年留在首屏与程序坞里的精品 Apple 原生应用。 |
| **品牌愿景（Vision）** | 让 **`by Monis Labs`** 成为高品质 Apple 原生软件的公认印记——让人一看到这个印记，就知道它的操作手感、画质、原生组件、排版与 UI 一定都是顶级的。 |

### 工作室四律

| 编号 | 准则 | 标准 |
| :--- | :--- | :--- |
| **`01`** | **纯粹原生（Purely Native）** | 基于 iOS、iPadOS 与 macOS 系统原生框架从零构建，尊重每块屏幕的握持直觉与系统交互秩序，绝不用跨平台套壳妥协体验下限。 |
| **`02`** | **可感之工（Craft You Can Feel）** | 好软件在看懂之前，手指和眼睛先有感知——从跟手的动画阻尼、严丝合缝的原生控件，到像素级校准的字距与留白。 |
| **`03`** | **极致清晰（Radical Clarity）** | 每款应用只把一件事彻底做透；砍掉臃肿菜单、打扰弹窗与设置迷宫，直到界面干净到上手即用。 |
| **`04`** | **经久耐用（Built to Keep）** | 把软件当成趁手的精密器物来打磨——迅捷、直连、默认守护用户隐私，做经得起每天打开的作品。 |

### 品牌与仓库层级架构

Monis Labs 严格隔离**母体工作室品牌**、**独立产品线视觉**与**开源基础设施**：

```text
Monis Labs（母体工作室 · Monis Labs LLC · @monislabs）
├── 产品 01 · Monis Remote（iOS · iPadOS · macOS —— 主屏与程序坞显示名 "Monis"）
│   ├── monislabs/monis-remote       产品公开文档、版本发布与问题反馈中心（商业软件）
│   ├── monislabs/coordinator        Monis Server —— 开源自建 P2P 信令与 RFC 5389 STUN 服务（Apache 2.0）
│   └── 私有核心工程仓库              Swift/Metal 原生客户端与官网基础设施源码
└── 后续 Apple 原生产品线             各自拥有独立产品名与专属图标，统一由 "by Monis Labs" 背书
```

### 公开仓库目录

| 层级 | 仓库 | 说明 | 协议 |
| :--- | :--- | :--- | :--- |
| **产品 `01`** | **[monislabs/monis-remote](https://github.com/monislabs/monis-remote/blob/main/README.zh-CN.md)** | **Monis Remote** — 原生远程 Mac 控制应用（`ScreenCaptureKit` 采集、`VideoToolbox` 硬件编解码、`Metal` 渲染、精准触控板、独立原生 PTY 终端与后量子点对点直连）。 | 商业软件 |
| **开源组件** | **[monislabs/coordinator](https://github.com/monislabs/coordinator/blob/main/README.zh-CN.md)** | **Monis Server** — 可选自建点对点信令与 RFC 5389 STUN 寻址服务端（`< 15 MB` 静态 Go 二进制，零媒体中转）。 | Apache 2.0 |

### 联系方式

- **官方网站：** [monislabs.com](https://monislabs.com/zh-hans/)
- **官方 X：** [@monislabs](https://x.com/monislabs)
- **技术支持：** [support@monislabs.com](mailto:support@monislabs.com)
- **安全漏洞上报：** [security@monislabs.com](mailto:security@monislabs.com)

---

<sub>© 2026 Monis Labs LLC · Albuquerque, NM</sub>
