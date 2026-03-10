# 技能安装指南

## 前置要求

- Node.js 18+
- OpenClaw 2026.3.8+
- Git

## 安装步骤

### 1. 克隆仓库

```bash
git clone git@github.com:jinyanwjz1997/claw_skill.git
cd claw_skill
```

### 2. 选择要安装的技能

查看 `skills/` 目录下的技能列表：

```bash
ls skills/
```

### 3. 复制技能到 OpenClaw

```bash
# 复制单个技能
cp -r skills/<skill-name> \
  ~/.nvm/versions/node/v24.14.0/lib/node_modules/openclaw/skills/

# 或复制到工作区（推荐）
cp -r skills/<skill-name> \
  ~/.openclaw/workspace/skills/
```

### 4. 安装依赖

某些技能需要额外依赖：

```bash
# 查看技能的 SKILL.md 了解依赖
cat skills/<skill-name>/SKILL.md

# 示例：安装 summarize
brew install steipete/tap/summarize

# 示例：安装 inference.sh
curl -fsSL https://cli.inference.sh | sh
infsh login
```

### 5. 验证安装

```bash
# 列出所有技能
openclaw skills list

# 查看特定技能状态
openclaw skills info <skill-name>
```

## 常见问题

### Q: 技能显示 "missing" 状态

A: 缺少依赖工具，查看 SKILL.md 的 `requires` 部分安装对应工具。

### Q: 如何更新技能

A: 
```bash
# 拉取最新代码
git pull origin main

# 重新复制技能
cp -r skills/<skill-name> \
  ~/.nvm/versions/node/v24.14.0/lib/node_modules/openclaw/skills/
```

### Q: 如何卸载技能

A:
```bash
# 删除技能文件夹
rm -rf ~/.nvm/versions/node/v24.14.0/lib/node_modules/openclaw/skills/<skill-name>
rm -rf ~/.openclaw/workspace/skills/<skill-name>
```

## 推荐技能

| 技能 | 用途 | 难度 |
|------|------|------|
| summarize | 总结文章/视频 | ⭐ |
| weather | 查天气 | ⭐ |
| nano-banana-2 | AI 绘图 | ⭐⭐ |
| tavily | AI 搜索 | ⭐⭐ |
| github | GitHub 操作 | ⭐⭐⭐ |

## 获取帮助

- OpenClaw 文档：https://docs.openclaw.ai
- ClawHub：https://clawhub.com
- 项目 Issues：https://github.com/jinyanwjz1997/claw_skill/issues
