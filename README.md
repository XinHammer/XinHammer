<div align="center">

# 大锤 · XinHammer

**把时间还给热爱 · Time for Your Passion**

新大锤创新（XinHammer）开源主页 · 专注 AI 工具、极速原生软件、3D 数字校园与桌面/跨端工程实践

[![Website](https://img.shields.io/badge/Website-xinhammer.cn-2563EB?style=for-the-badge)](https://xinhammer.cn)
[![GitHub](https://img.shields.io/badge/GitHub-@XinHammer-111827?style=for-the-badge&logo=github)](https://github.com/XinHammer)

</div>

---

## 关于大锤 / About

你好，我是 **大锤**，来自 **新大锤创新（XinHammer）**。

我们相信好的工具应该安静、克制、拿来就能用，把重复琐碎交给代码和 AI，**把时间还给热爱**。这个 GitHub 账号用来持续开源我们打磨过、真正好用的工具、工程组件与创意代表作。

---

## 精选开源项目 / Featured Open Source

### [大锤看图 · Dachui Photo](https://github.com/XinHammer/dachui-photo)

> 29.1ms 极速冷启动、1.57 MB 便携包、100% 纯原生 Rust + Direct2D Windows 看图、截图标注与离线 OCR 工作流神器

- **极致性能**：安装后冷启动 **29.1 ms**（首版实测 41.2 ms）、50 次方向键连切 **4.48 ms/张**、万张图片目录首图可见 **33.1 ms**，零 Electron、零 WebView、零遥测
- **一站式视觉工作流**：深浅双主题纯净画布、擂台双图对比、`Ctrl+K` 快捷命令、7×7 吸色放大镜、关窗常驻托盘与双层热键冲突智能接管、随处可进设置界面与 12 项快捷键按键直录自定义、`Alt+A` 全局截图 / `Alt+S` 滚动长截图（贴边实时预览窗 + 全屏浏览器滚动条轨屏蔽防黑块与 `position:sticky` 随滚动画零重复拼接）与 6 件套矢量标注、原生离线 Win11 OCR、高颜值汇报套壳、去 EXIF 压缩、并排拼图与单页 PDF 导出
- **技术栈**：`Rust` · `Win32` · `Direct2D` · `DirectWrite` · `WinRT OCR`
- **开源协议**：MIT · [查看源码](https://github.com/XinHammer/dachui-photo) · [下载 v1.0.0](https://github.com/XinHammer/dachui-photo/releases/tag/v1.0.0)

### [华侨大学厦门校区 1:1 3D 校园（V12.6）· HQU Xiamen 3D Campus](https://github.com/XinHammer/hqu-xiamen-3d-campus)

> 基于 Blender 5.2 程序化建模、Colab 云端渲染与 Three.js Web 交互漫游的 1:1 全栈开源数字校园代表作

- **全栈可复现管线**：15 个程序化校园模块 + 13 套构建器 + 离线确定性回归验证，配套零输出 Colab Notebook 与纯校内 Three.js + Vite Web 交互端
- **高清资产与演示包**：提供 1080p 60s 静音演示成片、31 个纯校内精简 GLB 模型包与 43 项洁净 Colab 渲染资产包（附 SHA-256 校验）
- **技术栈**：`Blender Python` · `Three.js` · `TypeScript` · `Vite` · `Google Colab`
- **开源协议**：Code MIT · Assets CC BY-NC 4.0 · OSM Data ODbL 1.0 · [查看源码](https://github.com/XinHammer/hqu-xiamen-3d-campus) · [Release v12.6.0](https://github.com/XinHammer/hqu-xiamen-3d-campus/releases/tag/v12.6.0)

### [Personal Life OS & AI Field Guide](https://github.com/XinHammer/personal-life-os)

> 零运行时依赖（Node.js >=22.13 + 内置 SQLite），整合 `/life` 4 卡个人生活面板、`/guide` 暖米纸 AI 指令规范手册、自动 Markdown 索引器与纯 `GET` 只读 Agent 接口

- **零依赖自托管**：生产环境零外部 npm 包、单文件原生 `node:sqlite`，内置多阶段非 root `Dockerfile` 与 `docker-compose.yml` 一键部署
- **克制高效体验**：桌面端与 390px 移动端零溢出自适应，支持 `/` 快捷检索、Spec Reader 全文阅读、单主人本地登录门禁与 Token 隔离的只读 Agent 摘要接口
- **技术栈**：`TypeScript` · `Node.js >=22.13` · `node:sqlite` · `Docker`
- **开源协议**：MIT · [查看源码](https://github.com/XinHammer/personal-life-os) · [Release v1.0.0](https://github.com/XinHammer/personal-life-os/releases/tag/v1.0.0)

### [Orca Vertical Studio v2.0](https://github.com/XinHammer/orca-vertical-studio)

> 固定在 Windows 10/11 横/竖屏桌面上的多智能体实时工位与硬件中控台（L0 总参谋座舱 · 实时协作流转图 · 2×3 全景工位与待拍板收件箱）

- **v2.0 核心升级**：新增曜石黑金 L0 总参谋座舱、纯只读实时协作流转图（发光贝塞尔连线）、实时进展 6 联卡、严格 2×3 六等分全景网格 + 高优「待拍板 · 今日交差」收件箱、56×56 矢量天气大图标、5 点滑动平滑 CPU 环与可选热刷新随手清单（`--memo`）
- **开箱即用**：Win32 原生桌面硬钉（按 `Win + D` 不消失）、横/竖屏与多屏混 DPI 1:1 渲染、内置本地 Orca 直连（点击直达对话）与中/英文零依赖演示模式，支持 AI 一句话一键安装
- **技术栈**：`Python` · `PySide6` · `Win32 API` · `PowerShell`
- **开源协议**：MIT · [查看源码](https://github.com/XinHammer/orca-vertical-studio) · [Release v2.0.0](https://github.com/XinHammer/orca-vertical-studio/releases/tag/v2.0.0)

---

## 关注方向 / Focus Areas

- **AI Agents & Workspaces** — 多智能体协作界面、自动化工作流与桌面中控
- **Cross-Platform & Native Apps** — 兼顾质感与性能的桌面及跨端软件体验
- **Procedural 3D & Digital Twins** — Blender 程序化建模与 Web 实时 3D 交互漫游

---

## 联系与官网 / Connect

- 工作室官网：**[https://xinhammer.cn](https://xinhammer.cn)**
- GitHub：**[@XinHammer](https://github.com/XinHammer)**
