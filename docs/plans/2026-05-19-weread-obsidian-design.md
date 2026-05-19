# weread-obsidian Skill 设计文档

> 版本：v1.0 | 日期：2026-05-19 | 状态：已确认

## 1. 整体架构

```
weread-obsidian/
├── SKILL.md                    # 主入口
├── REFERENCES.md               # 能力文档目录
│   ├── search.md              # 搜索书籍
│   ├── book.md                # 书籍信息
│   ├── shelf.md              # 书架管理
│   ├── notes.md              # 笔记划线（含热门划线）
│   ├── readdata.md            # 阅读统计
│   ├── review.md             # 书评
│   ├── discover.md            # 推荐
│   └── profile.md            # 用户概况
└── TEMPLATE.md                # Obsidian Markdown 导出模板

配置文件 (~/.workbuddy/weread-config.json):
{
  "exportPath": "D:/Obsidian/读书笔记",
  "lastExportTime": "2026-05-15T21:51:26",
  "version": "1.0.0"
}

API Key: 环境变量 WEREAD_API_KEY（格式 wrk-xxx）
```

## 2. API 调用规范

### 网关
```
POST https://i.weread.qq.com/api/agent/gateway
```

### 请求头
```
Authorization: Bearer $WEREAD_API_KEY
Content-Type: application/json
```

### 请求体格式（严格按官方规范）
```json
{
  "api_name": "/shelf/sync",
  "skill_version": "1.0.0",
  "vid": 123456789,
  ...业务参数（平铺，不嵌套）
}
```

### 业务参数平铺规则
- ❌ 错误：`{ "params": { "bookId": "xxx" } }`
- ✅ 正确：`{ "api_name": "/book/info", "bookId": "xxx" }`

### 笔记导出涉及的 API 调用链
```
1. /shelf/sync          → 获取书架所有书籍（含 progress、noteCount 等）
2. /book/info           → 获取书籍基本信息（书名、作者、封面、bookId）
3. /book/chapterinfo    → 获取章节目录
4. /review/list/mine    → 获取用户想法/书评（参数：bookid 小写 i）
5. /book/bookmarklist   → 获取划线列表
```

### API Key 验证
```
POST https://i.weread.qq.com/api/agent/gateway
{
  "api_name": "/_list",
  "skill_version": "1.0.0"
}
成功：{ "errcode": 0 }
失败：{ "errcode": -1001, "errmsg": "invalid token" }
```

## 3. Markdown 导出模板处理规则

### 模板文件
- 路径：`weread-obsidian/TEMPLATE.md`
- 参考用户提供的模板：`C:/Users/Yan/Desktop/长安的荔枝.md`

### 作者名处理
| 场景 | 处理方式 |
|------|----------|
| 带国籍标识如【英】 | 去除【英】，只保留作者名 |
| 多作者如"张三 李四" | 拆分为多个标签 `- 张三` `- 李四` |
| 其他括号符号 `[]{}（）()<>` 等 | 去除括号及其内容 |

### frontmatter tags 处理
```yaml
# 单作者
tags:
  - "reading"
  - "book"
  - "马伯庸"

# 多作者（拆分）
tags:
  - "reading"
  - "book"
  - "张三"
  - "李四"
```

### 文件命名
- 格式：`书名.md`（如 `长安的荔枝.md`）

## 4. 同步更新逻辑

### 首次导出
```
检测到本地文件不存在 → 直接创建新文件
```

### 二次同步（增量更新）
```
1. 读取本地文件
2. 提取 USER_EDIT_ZONE 区域内容
3. 用新 API 数据渲染模板（frontmatter、读书笔记、书评）
4. 将受保护内容合并回 USER_EDIT_ZONE
5. 写入文件
```

### 删除同步（镜像删除）
```
用户在微信读书删除笔记/划线/书评 → 二次同步时本地对应内容同步删除
```

### 同步判定条件
| 指令 | 条件 |
|------|------|
| 导出书架笔记 | 不过滤，全部导出 |
| 导出有笔记的书籍 | reviewCount > 0 OR noteCount > 0 OR bookmarkCount > 0 |
| 导出想读 | progress < 1 |
| 导出在读 | progress >= 1 AND progress < 100 |
| 导出已读 | progress = 100 |

### USER_EDIT_ZONE 保护规则
- 保护区域：`<!-- USER_EDIT_ZONE_START -->` 和 `<!-- USER_EDIT_ZONE_END -->` 包裹的区域
- 保护区域内内容：二次同步时永久保留，不受 API 数据更新影响
- 保护区域外所有内容：二次同步时全量替换为 API 返回的最新数据

## 5. 初始化配置引导流程

### 触发条件
首次使用 Skill，或检测到未配置 API Key / 导出路径时自动触发

### 引导流程
```
1. 打开浏览器 → 访问 https://weread.qq.com/r/weread-skills
2. 引导用户登录微信读书账号
3. 引导用户复制 API Key（格式 wrk-xxx）
4. 用户粘贴 API Key
5. 询问导出路径（用户选择本地文件夹）
6. 验证 API Key 有效性（调用 /_list 接口）
7. 保存配置到 ~/.workbuddy/weread-config.json
```

## 6. 配置管理指令

| 指令 | 说明 | 示例 |
|------|------|------|
| 初始化配置 | 首次使用引导（浏览器打开页面 + 文字指引） | "初始化微信读书导出" |
| 查看当前配置 | 查看 API Key 状态和导出路径 | "查看当前配置" |
| 修改导出路径 | 修改笔记导出路径 | "修改导出路径为 D:/Notes" |

### 查看配置响应示例
```
当前配置：
├── API Key：✅ 已配置（wrk-xxxxxx）
├── 导出路径：D:/Obsidian/读书笔记
└── 上次同步：2026-05-15 21:51:26
```

## 7. 指令总表

### 7.1 原有能力（官方 skill 全部保留）
| 指令 | 说明 | 示例 |
|------|------|------|
| 搜索书籍 | 在书城搜索 | "帮我搜一下三体" |
| 书籍信息 | 查看书籍详情、章节目录、阅读进度 | "这本书有多少章" |
| 书架管理 | 查看书架 | "看看我的书架" |
| 阅读统计 | 阅读时长、天数、偏好分析 | "我这个月读了多久" |
| 笔记划线 | 查看个人笔记数量与内容 | "看看我在三体里的笔记" |
| 章节热门划线 | 热门划线、划线热度及想法 | "看看这章有什么热门划线" |
| 书籍点评 | 查看书籍的公开点评 | "三体这本书有什么点评？" |
| 推荐好书 | 个性化推荐/相似推荐 | "给我推荐几本书" |

### 7.2 配置管理指令
| 指令 | 说明 | 示例 |
|------|------|------|
| 初始化配置 | 首次使用引导 | "初始化微信读书导出" |
| 查看配置 | 查看当前 API Key 和导出路径 | "查看当前配置" |
| 修改配置 | 修改导出路径 | "修改导出路径为 D:/Notes" |

### 7.3 导出/同步指令
| 指令 | 说明 |
|------|------|
| 导出/同步书架笔记 | 导出书架全部书籍笔记 |
| 导出/同步有笔记的书籍 | 只导出有划线/想法/书评的书籍 |
| 导出/同步想读 | 导出阅读进度 <1% 的书籍 |
| 导出/同步在读 | 导出阅读进度 1-99% 的书籍 |
| 导出/同步已读 | 导出阅读进度 =100% 的书籍 |

注："同步" = "导出"，两者等效。

### 7.4 导出范围判定逻辑
| 指令 | 判定条件 |
|------|----------|
| 导出书架笔记 | 不过滤，全部导出 |
| 导出有笔记的书籍 | reviewCount > 0 OR noteCount > 0 OR bookmarkCount > 0 |
| 导出想读 | progress < 1 |
| 导出在读 | progress >= 1 AND progress < 100 |
| 导出已读 | progress = 100 |

## 8. 错误处理

| 错误场景 | 处理方式 |
|----------|----------|
| API Key 无效 | 提示重新获取，引导打开页面 |
| 网络请求失败 | 提示网络异常，重试 1 次 |
| 导出路径无效/不可写 | 提示路径错误，要求重新选择 |
| 书籍无笔记 | 正常导出不跳过，对应内容留空 |
| 文件写入失败 | 提示写入权限问题 |

## 9. 交互设计

### 批量导出（多条书籍）
- 方式：静默执行
- 完成后汇总报告："成功 X 本，失败 X 本"

### 单本书籍导出
- 方式：直接执行，不二次确认
- 找到书就直接导出

## 10. 开发原则

- API 调用流程完全对齐 weread-skills 严格复刻
- 仅新增配置引导与数据导出功能
- 优先深度定制化（批量导出 + 自定义格式模板）而非纯复制
- 配置文件存储在 `~/.workbuddy/weread-config.json`
