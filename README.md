# weread-obsidian

> WorkBuddy Skill - 微信读书 × Obsidian 笔记导出

将微信读书的书架、划线笔记、想法/评论批量导出为 **Obsidian 兼容的 Markdown 格式**，支持双向同步。

## 功能特性

- **书架管理** - 查看书架，按阅读状态筛选（想读/在读/已读完）
- **书籍搜索** - 先在书架内搜索，再查书城
- **笔记导出** - 划线、想法、书评一键导出为 Markdown
- **Obsidian 适配** - 自动生成 YAML Frontmatter、双向链接、标签
- **USER_EDIT_ZONE 保护** - 同步时保留用户在 Obsidian 中添加的内容
- **增量更新** - 首次创建，后续只同步变更内容

## 快速开始

### 1. 获取 API Key

访问 [微信读书 Skills](https://weread.qq.com/r/weread-skills) 获取你的 API Key。

### 2. 安装 Skill

将本仓库克隆到 WorkBuddy skills 目录：

```bash
cd ~/.workbuddy/skills
git clone https://github.com/Yant2023/weread-obsidian.git
```

### 3. 初始化配置

首次使用时，运行：

```
@weread-obsidian 初始化
```

按提示输入：
- API Key
- 导出路径（如 `D:\Obsidian\知识库\读书笔记`）

配置保存在 `~/.workbuddy/weread-config.json`。

### 4. 导出笔记

```
@weread-obsidian 导出《长安的荔枝》
```

或导出全部有笔记的书籍：

```
@weread-obsidian 同步全部笔记
```

## 导出格式

每个书籍导出为一个 Markdown 文件，包含：

```markdown
---
title: 书名
author: 作者
category: 分类
cover: 封面链接
bookId: 书籍ID
progress: 85
status: 已读完
weread_url: https://weread.qq.com/web/reader/xxx
---

# 书名

> 作者：xxx | 分类：xxx | 阅读进度：85%

---

## 划线笔记

> 原文内容

## 我的想法

用户的想法/评论内容

## 书评

书评内容

<!-- USER_EDIT_ZONE: 在此区域添加你的笔记，同步时不会被覆盖 -->
```

## 技术说明

- **API 网关**：`https://i.weread.qq.com/api/agent/gateway`
- **认证方式**：`Authorization: Bearer $WEREAD_API_KEY`
- **接口复刻**：完整复刻官方 weread-skills 的 8 个 API 模块

## 项目结构

```
weread-obsidian/
├── SKILL.md              # 技能入口
├── REFERENCES.md         # 接口总览
├── TEMPLATE.md           # 导出模板
└── REFERENCES/           # 各模块详细文档
    ├── shelf.md          # 书架同步
    ├── search.md         # 书籍搜索
    ├── book.md           # 书籍信息
    ├── notes.md          # 笔记列表
    ├── review.md         # 想法/书评
    ├── profile.md        # 用户资料
    ├── readdata.md       # 阅读数据
    └── discover.md       # 推荐发现
```

## 注意事项

- `/store/search`（书城搜索）可能因 API Key 权限限制返回空结果，建议优先在书架内搜索
- 同步时会保护 `<!-- USER_EDIT_ZONE -->` 区域内的内容
- 微信读书中删除的笔记，同步时会在 Markdown 中标记为 `[已删除]`

## License

MIT
