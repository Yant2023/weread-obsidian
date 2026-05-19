# Obsidian Markdown 导出模板

本文档定义了微信读书笔记导出为 Obsidian Markdown 文件的模板格式。

## 模板变量

| 变量 | 说明 |
|------|------|
| `{{cssclasses}}` | CSS 样式类，固定为 `wereadstyle` |
| `{{title}}` | 书名 |
| `{{author}}` | 作者名（已处理国籍标识和多作者） |
| `{{aliases}}` | 书名别名数组 |
| `{{cover}}` | 封面图 URL |
| `{{bookId}}` | 书籍 ID |
| `{{tags}}` | 标签数组（包含 reading、book 及处理后的作者名） |
| `{{status}}` | 阅读状态（想读/在读/已读） |
| `{{progress}}` | 阅读进度（0-100） |
| `{{readingTime}}` | 阅读时长（如"7小时7分钟"） |
| `{{startDate}}` | 开始阅读日期（YYYY-MM-DD） |
| `{{finishDate}}` | 完成阅读日期（YYYY-MM-DD） |
| `{{lastReadDate}}` | 最后阅读日期（YYYY-MM-DD） |
| `{{exportTime}}` | 导出时间（YYYY/M/D HH:mm:ss） |
| `{{#chapters}}...{{/chapters}}` | 章节循环块 |
| `{{chapterTitle}}` | 章节标题 |
| `{{underlineText}}` | 划线原文 |
| `{{reviewText}}` | 想法/点评内容 |
| `{{createTime}}` | 创建时间 |
| `{{#reviews}}...{{/reviews}}` | 书评循环块 |
| `{{reviewText}}` | 书评内容 |

## 作者名处理规则

1. **国籍标识**：去除【英】【美】【日】【法】等国籍标识，只保留作者名
2. **多作者**：拆分为多个标签，如"张三 李四" → 标签为 `- "张三"` `- "李四"`
3. **括号内容**：去除 `[]{}（）()<>` 等括号及其内容

## 导出格式示例

```markdown
---
cssclasses: wereadstyle
title: "长安的荔枝"
author: "马伯庸"
aliases:
  - "长安的荔枝 - 马伯庸"
cover: "https://res.weread.qq.com/wrepub/CB_1KC5Bg59w1O26uk6sw0Kj4hd_parsecover"
bookId: "CB_2McBYQBWtE076wR6x97MkBeU"
tags:
  - "reading"
  - "book"
  - "马伯庸"
status: "已读"
progress: 100
readingTime: "7小时7分钟"
startDate: "2025-06-04"
finishDate: "2025-06-07"
lastReadDate: "2025-08-12"
---

# 阅读笔记

| 属性 | 值 |
|------|-----|
| 作者 | 马伯庸 |
| 状态 | `已读` |
| 进度 | <progress value="100" max="100"></progress> 100% |
| 阅读时长 | ⏱ 7小时7分钟 |
| 开始阅读 | 2025-06-04 |
| 完成阅读 | 2025-06-07 |
| 最后阅读 | 2025-08-12 |

> **导出时间:** 2026/5/15 21:51:26

---

## 💡 读书笔记


### 第三章

原文
至于那个佛像，李善德开始以为他们崇佛。后来才知道，峒人的天神没有形象，所以就借了庙里的佛像来拜，有时候也借道观里的老君来，只要有模样就成，什么模样都无所谓

想法
专于本心，实质比形式更重要

*2025-6-4 23:20:46*

### 第六章

原文
他对自己比对驿站更加苛刻，连休息的时间都没有留出，永远是在赶路，经常在马背上晃着晃着昏睡过去，一下摔落在地。待得清醒过来，他会继续上马疾行。仿佛只有沉溺于艰苦的工作中，才能让李善德心无旁骛

*2025-7-30 20:50:22*



---

## ✍️ 我的批注与总结

<!-- USER_EDIT_ZONE_START -->
<!-- 此区域为受保护区域，导出时不会被覆盖 -->
<!-- USER_EDIT_ZONE_END -->

---

## ⭐ 书评

> 好的，没问题

2025-7-12 23:21:30

> 推荐吧

2025-7-9 21:36:56


```

## USER_EDIT_ZONE 保护规则

- 保护区域：`<!-- USER_EDIT_ZONE_START -->` 和 `<!-- USER_EDIT_ZONE_END -->`
- 二次同步时，保护区域内的内容会被保留，不受 API 数据更新影响
- 保护区域外的内容会被新数据覆盖
- 删除同步：微信读书上删除的笔记/划线/书评，本地也会同步删除
