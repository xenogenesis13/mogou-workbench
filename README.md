# MoGou Workbench · 墨构本地优先全栈工作台（通用纯净版）

在线体验（GitHub Pages）：**https://xenogenesis13.github.io/mogou-workbench/**

一款**零后端依赖、本地优先（Local-First）**的三栏结构化文本与创作工作台。打开网页点击 **「✨ 载入示例项目（1秒体验）」** 即可免配置体验三栏交互、POV 视角物理隔离与离线规则实时体检，也支持自带 API Key（BYOK）接入多种大模型服务。

![MoGou Workbench Preview](preview.jpg)

## 核心工程特性

- **1 秒开箱体验示例工程**：内置完整示例项目（多章节正文、角色档案、公开/绝密 POV 知识边界与典型 AI 味诊断样例），无需配置 API Key 即可体验全部核心交互；
- **Local-First 本地持久化与备份体系**：基于 `localStorage` 实时自动保存，支持完整工程数据 `.json` 一键导出/导入恢复与纯净 `TXT` / `Markdown` 成稿导出；
- **多模型 BYOK API 适配层**：内置 OpenAI 兼容协议适配器，支持 DeepSeek、OpenAI、Gemini、Kimi 及本地 Ollama 端点，密钥仅保存于用户本地浏览器；
- **上下文物理隔离（POV 与情报边界）**：将项目大纲、角色状态与可见情报范围解耦管理，防止长链路创作中的设定串扰与状态漂移；
- **离线实时规则体检**：零网络依赖的文本机器味/套话规则引擎，实时高亮并定位标点与句式缺陷；
- **三套 CSS Variables 护眼主题**：支持宣纸、羊皮、夜墨三套配色与专注模式，零构建直接运行 `index.html`。

## 快速运行

```bash
# 方式一：直接在线体验（推荐）
# https://xenogenesis13.github.io/mogou-workbench/

# 方式二：克隆后直接用浏览器打开 index.html
git clone https://github.com/xenogenesis13/mogou-workbench.git
```

## License

MIT License
