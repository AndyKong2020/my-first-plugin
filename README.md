# My First Plugin

这是我的第一个 Claude Code 插件，包含了一些实用的命令和技能。

## 安装

```bash
/plugin install my-first-plugin@my-first-marketplace
```

## 功能

### 命令

- `/hello [name]` - 向你打招呼并显示当前时间

### 技能

- `greeting` - 友好的问候技能，根据时间自动选择问候语

## 开发说明

### 目录结构

```
my-first-plugin/
├── .claude-plugin/
│   └── plugin.json      # 插件元数据
├── commands/            # 斜杠命令
│   └── hello.md
├── skills/              # 技能定义
│   └── greeting/
│       └── SKILL.md
└── README.md
```

### plugin.json 字段说明

| 字段 | 说明 | 必需 |
|------|------|------|
| `name` | 插件名称（kebab-case） | 是 |
| `description` | 插件描述 | 是 |
| `version` | 版本号 | 是 |
| `author` | 作者信息 | 是 |
| `homepage` | 主页 URL | 否 |
| `repository` | 源码仓库 URL | 否 |
| `license` | 许可证 | 否 |
| `keywords` | 关键词数组 | 否 |
| `category` | 分类 | 否 |

## 许可证

MIT License

## 作者

AndyKong
