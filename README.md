# Claude Workshop · JR Academy

为澳洲学员准备的半天课程：**Build Your First Claude Skill · 30 分钟从零到上线**。

## 仓库结构

```
claude-workshop/
├── PRD.md                  # 产品需求文档（v1.0）
├── design.md               # 视觉风格指南（Mars Lab Zine 风）
├── skill-workshop-web/     # 网页版 PPT（Slidev）
│   ├── slides.md           # 35 页主入口
│   ├── style.css           # 自定义主题 + 动画
│   ├── layouts/            # 封面 / 章节卡 / 检查清单
│   ├── setup/main.ts       # 全局 setup
│   └── package.json
└── .github/workflows/
    └── deploy.yml          # 自动构建 + 部署到 GitHub Pages
```

## 在线访问

push 到 `main` 后约 2 分钟自动上线：

**🔗 https://hades217.github.io/claude-workshop/**

## 本地开发

```bash
cd skill-workshop-web
npm install
npm run dev
```

浏览器自动打开 `http://localhost:3030`。

### 操作快捷键

- `←` / `→` 翻页 · `Space` 下一步动画 / 翻页
- `F` 全屏 · `D` 暗色 · `O` 章节总览（已隐藏）
- `/presenter/` 进演讲者模式

## 自动化部署

Workflow：`.github/workflows/deploy.yml`

- 触发：push 到 `main` 分支 / 手动运行
- 步骤：`npm ci` → `slidev build --base /claude-workshop/` → 部署到 Pages

### 一次性配置（首次部署前）

1. GitHub 仓库 → **Settings** → **Pages**
2. **Source** 选 `GitHub Actions`
3. push 一次代码，Actions 自动跑

## 内容来源

- 《The Complete Guide to Building Skills for Claude》(Anthropic 官方手册)
- [Agent Skills 官方文档](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [anthropics/skills](https://github.com/anthropics/skills) GitHub 公共仓库

## License

Internal · JR Academy
