# claw_skill

OpenClaw Skills Collection - 个人技能集合

## 📦 已安装技能

| 技能 | 功能 | 状态 |
|------|------|------|
| nano-banana-2 | AI 图片生成 | ✅ 就绪 |
| Summarize | 内容总结 | ✅ 就绪 |
| tavily-search | AI 搜索 | ✅ 就绪 |
| self-improving-agent | 学习记录 | ✅ 就绪 |
| find-skills | 技能发现 | ✅ 就绪 |

## 📁 目录结构

```
claw_skill/
├── README.md           # 项目说明
├── .gitignore          # Git 忽略文件
├── LICENSE             # 开源协议
├── skills/             # 技能文件
│   └── skill-name/
│       ├── SKILL.md    # 技能说明
│       ├── scripts/    # 脚本
│       └── assets/     # 资源
└── docs/               # 文档
    └── installation.md # 安装指南
```

## 🚀 安装技能

```bash
# 克隆仓库
git clone git@github.com:jinyanwjz1997/claw_skill.git

# 进入技能目录
cd claw_skill/skills

# 复制技能到 OpenClaw
cp -r <skill-name> ~/.nvm/versions/node/v24.14.0/lib/node_modules/openclaw/skills/

# 验证
openclaw skills list | grep <skill-name>
```

## 📝 技能开发

创建新技能参考：
- [OpenClaw Skills 文档](https://docs.openclaw.ai/cli/skills)
- [Skill Creator 技能](https://docs.openclaw.ai/skills/skill-creator)

## 📄 License

MIT License

## 👤 Author

jinyan (jinyan9785@gmail.com)
