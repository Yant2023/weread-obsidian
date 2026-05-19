---
name: weread-obsidian
description: 微信读书笔记导出助手 — 搜索书籍、管理书架、查看笔记划线、浏览书评、阅读统计、发现推荐好书，并将笔记导出为 Obsidian 兼容的 Markdown 格式
version: 1.0.1
---

# weread-obsidian — 微信读书笔记导出助手

通过 Agent API Gateway 调用微信读书接口，提供搜索、书架、笔记、书评等能力，并将笔记导出为 Obsidian 兼容的 Markdown 格式。

## 支持的能力

| 能力 | 说明 | 用户示例 | 详细说明 |
|------|------|----------|----------|
| 搜索书籍 | 在书城搜索 | "帮我搜一下三体" | `REFERENCES/search.md` |
| 书籍信息 | 查看书籍详情、章节目录、阅读进度 | "这本书有多少章" "我读到哪了" | `REFERENCES/book.md` |
| 书架管理 | 查看书架 | "看看我的书架" | `REFERENCES/shelf.md` |
| 阅读统计 | 阅读时长、天数、偏好分析、阅读统计摘要 | "我这个月读了多久" "今年读了几本书" | `REFERENCES/readdata.md` |
| 笔记划线 | 查看个人笔记数量与内容，包括划线、想法/点评、书签数量 | "看看我在三体里的笔记" | `REFERENCES/notes.md` |
| 章节热门划线 | 查看书籍/章节热门划线、划线热度及划线下想法 | "看看这章有什么热门划线" | `REFERENCES/notes.md` |
| 书籍点评 | 查看书籍的公开点评 | "三体这本书有什么点评？" | `REFERENCES/review.md` |
| 推荐好书 | 个性化推荐/相似推荐 | "给我推荐几本书" | `REFERENCES/discover.md` |
| 笔记导出 | 将微信读书笔记导出为 Obsidian Markdown 文件 | "导出《长安的荔枝》的笔记" | 参见下方「笔记导出」章节 |
| 配置管理 | 初始化配置、查看配置、修改导出路径 | "初始化微信读书导出" | 参见下方「配置管理」章节 |

根据用户意图参考对应说明文件了解接口参数、回包结构和工作流。

---

## 接口调用规范

### 统一入口

```
POST https://i.weread.qq.com/api/agent/gateway
```

### 鉴权

- Header：`Authorization: Bearer $WEREAD_API_KEY`
- `WEREAD_API_KEY` 从环境变量获取，格式 `wrk-xxxxxxxx`
- 若未设置，提示用户配置 API Key

### 请求格式

- **Method**：POST
- **Content-Type**：application/json
- **Body**：JSON，`api_name` 指定接口，其余为接口参数，**每次请求必须带 `skill_version`**

```bash
curl -X POST "https://i.weread.qq.com/api/agent/gateway" \
  -H "Authorization: Bearer $WEREAD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"api_name": "/store/search", "keyword": "三体", "count": 10, "skill_version": "1.0.0"}'
```

### 响应格式

- JSON，回包经过字段裁剪，只返回核心字段
- `errcode` 非 0 时表示错误，给出中文提示
- 发送 `{"api_name": "/_list", "skill_version": "1.0.0"}` 可验证 API Key 是否有效

### 通用规则

1. **版本上报**：每次请求 body 必须包含 `"skill_version": "1.0.0"`
2. **参数平铺**：业务参数必须和 `api_name`、`skill_version` 放在同一层；不要包在 `params`、`data`、`body` 等对象里
3. **能力文档预检**：调用任何接口前，必须先阅读对应说明文件，确认接口参数、字段含义、单位、计数口径和工作流
4. **bookId 解析**：用户输入书名时，先调 `/store/search` 获取 bookId，再执行后续操作
5. **书架数量**：使用 `/shelf/sync` 回答书架问题时，必须按 `books.length + albums.length + (mp 非空 ? 1 : 0)` 计算
6. **时间戳转换**：所有 Unix 时间戳字段，展示时须转为 YYYY-MM-DD 格式
7. **阅读时长**：单位为秒，展示时转为"X小时Y分钟"格式
8. **上下文衔接**：对话中记住已查询的 bookId，后续操作无需用户重复提供

---

## 配置管理

### 配置文件

配置文件位于 `~/.workbuddy/weread-config.json`：

```json
{
  "exportPath": "D:/Obsidian/读书笔记",
  "lastExportTime": "2026-05-15T21:51:26",
  "version": "1.0.0"
}
```

### 初始化配置详细流程

当用户说"初始化微信读书导出"或检测到未配置 API Key 时：

**Step 1：打开浏览器**
```
使用 PowerShell 打开浏览器：
Start-Process "https://weread.qq.com/r/weread-skills"
```

**Step 2：文字引导**
向用户展示以下引导文案：
```
请按以下步骤获取 API Key：
1. 在打开的页面中登录微信读书账号
2. 找到 "API Key" 或 "访问密钥"
3. 点击复制，API Key 格式为 wrk-xxxxxxxx
4. 将复制的 API Key 发送给我
```

**Step 3：接收并验证 API Key**
- 用户粘贴 API Key 后，验证其有效性
- 发送请求验证：
```json
{
  "api_name": "/_list",
  "skill_version": "1.0.0"
}
```
- 成功（errcode=0）：API Key 有效，继续下一步
- 失败：提示用户重新获取 API Key

**Step 4：询问导出路径**
```
请选择笔记导出路径（直接发送文件夹路径，例如：D:/Obsidian/读书笔记）
```

**Step 5：保存配置**
- 创建/更新 `~/.workbuddy/weread-config.json`
- 设置环境变量 `WEREAD_API_KEY`

### 查看配置

**触发指令**："查看当前配置"、"查看配置"

**操作流程**：
1. 读取 `~/.workbuddy/weread-config.json`
2. 检查 `WEREAD_API_KEY` 环境变量是否存在
3. 展示配置状态

**展示格式**：
```
当前配置：
├── API Key：✅ 已配置（wrk-xxxxxx） / ❌ 未配置
├── 导出路径：{exportPath}
└── 上次同步：{lastExportTime} / 从未同步
```

### 修改导出路径

**触发指令**："修改导出路径为 X"、"更改导出路径"

**操作流程**：
1. 解析用户指定的新路径
2. 验证路径有效性（使用 PowerShell Test-Path）
3. 更新 `~/.workbuddy/weread-config.json` 中的 `exportPath`
4. 确认修改成功

---

## 笔记导出

### 导出命令总表

| 指令 | 说明 | 判定条件 |
|------|------|----------|
| 导出《书名》的笔记 | 导出单本书的笔记 | bookId 匹配 |
| 导出书架笔记 | 导出书架全部书籍的笔记 | 不过滤 |
| 导出有笔记的书籍 | 只导出有划线/想法/书评的书籍 | reviewCount > 0 OR noteCount > 0 OR bookmarkCount > 0 |
| 导出想读的书 | 导出未开始阅读且未标记读完的书籍 | progress < 1 AND finishReading != 1 |
| 导出在读的书 | 导出阅读中且未标记读完的书籍 | progress >= 1 AND progress < 100 AND finishReading != 1 |
| 导出已读的书 | 导出阅读进度 =100% 的书籍，或用户手动标记为读完的书籍 | progress = 100 OR finishReading = 1 |

### 单本书导出流程

**触发**：用户说"导出《长安的荔枝》的笔记"

**Step 1：获取 bookId**
- 用户提供书名 → 调用 `/store/search` 获取 bookId
- 用户提供 bookId → 直接使用

**Step 2：获取书籍信息**
- 调用 `/book/info` 获取书名、作者、封面、bookId
- 调用 `/book/getprogress` 获取阅读进度、阅读时长

**Step 3：获取笔记内容**
- 调用 `/book/bookmarklist` 获取划线内容
- 调用 `/review/list/mine` 获取想法/书评（参数：bookId 小写 i）

**Step 4：数据处理**
- 作者名处理：去除【英】等国籍标识；多作者拆分为多个标签
- 划线按 chapterUid 映射到章节标题
- 想法/书评关联到对应划线或章节

**Step 5：渲染 Markdown**
- 按 `TEMPLATE.md` 格式渲染
- 填充所有变量

**Step 6：写入文件**
- 文件路径：`{exportPath}/{书名}.md`
- 首次导出：直接创建
- 二次同步：提取 USER_EDIT_ZONE → 合并 → 写入

### 批量导出流程

**触发**：用户说"导出书架笔记"、"导出已读的书"等

> ⚠️ **重要提示**：批量导出仅使用 `/shelf/sync` 返回的书架列表数据，书名、作者、封面、分类等字段直接渲染，不调用 `/book/info` 和 `/book/getprogress`。笔记内容（划线、想法）也将在单本导出时补充。如需获取完整书籍信息，请逐本导出。

**Step 1：获取书架**
- 调用 `/shelf/sync` 获取书架所有书籍

**Step 2：筛选书籍**
- 按指令条件筛选：
  - 导出已读的书：`progress = 100 OR finishReading = 1`
  - 导出在读的书：`progress >= 1 AND progress < 100 AND finishReading != 1`
  - 导出想读的书：`progress < 1 AND finishReading != 1`
  - 导出有笔记的书籍：`reviewCount > 0 OR noteCount > 0 OR bookmarkCount > 0`
- 静默执行，不逐个确认

**Step 3：生成框架文件**
- 根据 `/shelf/sync` 返回的字段渲染 Markdown（字段来源见下表）
- **不调用** `/book/info`、`/book/getprogress`、`/book/bookmarklist`、`/review/list/mine`
- 笔记内容区域（划线、想法）留空或标注"待单本导出补充"

| 字段来源 | 可用字段 |
|----------|----------|
| `/shelf/sync` → `books[]` | bookId、title、author、cover、category、readUpdateTime、finishReading |
| `/shelf/sync` → `books[]`（无可用字段） | progress、readingTime、startDate、finishDate、lastReadDate、笔记内容 → **留空** |

**Step 4：汇总报告**
```
导出完成（框架）：
├── 成功：X 本
└── 失败：X 本（详见上文）

提示：笔记内容将在单本导出时补充完整。
```

### 同步更新流程（二次同步）

**前提**：本地文件已存在

**Step 1：读取本地文件**
- 读取 `{exportPath}/{书名}.md`
- 提取 `<!-- USER_EDIT_ZONE_START -->` 和 `<!-- USER_EDIT_ZONE_END -->` 之间的内容

**Step 2：获取最新数据**
- 调用 `/book/bookmarklist` 和 `/review/list/mine` 获取最新笔记

**Step 3：渲染新内容**
- 按 `TEMPLATE.md` 渲染最新数据
- 空白部分保留（如书籍无笔记）

**Step 4：合并 USER_EDIT_ZONE**
- 用提取的受保护内容替换新渲染文件中的 `<!-- USER_EDIT_ZONE_START -->...<!-- USER_EDIT_ZONE -->` 区域

**Step 5：写入文件**
- 完整覆盖原文件

### USER_EDIT_ZONE 保护规则

```
原文：
---
## ✍️ 我的批注与总结

<!-- USER_EDIT_ZONE_START -->
这是用户的私人笔记，被保护
<!-- USER_EDIT_ZONE_END -->

---
## ⭐ 书评
...

二次同步后：
---
## ✍️ 我的批注与总结

<!-- USER_EDIT_ZONE_START -->
这是用户的私人笔记，被保护
<!-- USER_EDIT_ZONE_END -->

---
## ⭐ 书评
新的书评内容（可能包含删除）
```

**关键点**：
- 保护区域内内容完全保留，不受 API 数据影响
- 保护区域外内容以 API 数据为准，包括删除操作
- 删除同步：API 中不存在的笔记/划线/书评，本地也删除

### 作者名处理规则

| 场景 | 处理 | 示例 |
|------|------|------|
| 带国籍标识 | 去除【】及其内容 | "【英】乔治·马丁" → "乔治·马丁" |
| 多作者 | 拆分为多个标签 | "乔治·马丁 斯蒂芬·金" → tags: ["乔治·马丁", "斯蒂芬·金"] |
| 其他括号 | 去除所有 `[]{}（）()<>` 及其内容 | "鲁迅（原名周树人）" → "鲁迅" |

---

## 深度链接（URL Schema）

### 打开书籍

```
weread://reading?bId={bookId}
```

### 跳转到指定章节

```
weread://reading?bId={bookId}&chapterUid={chapterUid}
```

### 跳转到划线/想法所在位置

```
weread://bestbookmark?bookId={bookId}&chapterUid={chapterUid}&rangeStart={rangeStart}&rangeEnd={rangeEnd}&userVid={userVid}
```
