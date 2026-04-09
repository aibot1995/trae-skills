# Trae IDE Skills 使用说明

## 概述

Skills 是 Trae IDE 中的专业技能模块，涵盖了设计、开发、办公自动化等多个领域。使用技能可以调用相应的专业功能。

## 使用方法

在对话中使用 `/skill-name` 命令即可调用相应技能，例如：
- `/frontend-design` - 创建前端界面
- `/lark-doc` - 操作飞书文档
- `/audit` - 代码质量检查

---

## Skills 分类列表

### 🎨 设计与 UI/UX 优化

| Skill | 用途 | 使用场景 |
|-------|------|----------|
| `/adapt` | 响应式设计适配 | 移动端适配、断点设置、视口适配 |
| `/animate` | 动画和微交互 | 添加过渡动画、悬停效果、微交互 |
| `/arrange` | 布局和视觉层次 | 修复间距问题、改进视觉层次 |
| `/audit` | 技术质量检查 | 无障碍检查、性能审计、技术审查 |
| `/bolder` | 增强视觉冲击力 | 设计太保守、需要更多个性 |
| `/clarify` | 改进 UX 文案 | 错误提示、标签说明、操作指引 |
| `/colorize` | 添加色彩策略 | 设计太单调、需要更丰富色彩 |
| `/critique` | UX 设计评估 | 设计审查、用户体验评估 |
| `/delight` | 添加愉悦交互 | 增加趣味性、个性化细节 |
| `/distill` | 简化设计 | 去除复杂性、精简界面 |
| `/extract` | 提取设计系统 | 创建组件、提取设计 tokens |
| `/frontend-design` | 前端界面开发 | 创建网页组件、页面、应用 |
| `/harden` | 增强健壮性 | 错误处理、国际化、边界情况 |
| `/normalize` | 对齐设计规范 | 修复样式漂移、统一 tokens |
| `/onboard` | 新手引导设计 | 空状态、首次使用体验 |
| `/optimize` | 性能优化 | 加载速度、渲染优化、包体积 |
| `/overdrive` | 高级特效 | 着色器、弹簧物理、60fps 动画 |
| `/polish` | 最终打磨 | 发布前细节优化 |
| `/quieter` | 降低视觉强度 | 设计太夸张、需要更柔和 |
| `/ui-ux-pro-max-skill` | 高级 UI/UX 优化 | 专业设计优化建议 |
| `/teach-impeccable` | 设计上下文配置 | 配置持久化设计指南 |

---

### 📝 笔记与文档管理

| Skill | 用途 | 使用场景 |
|-------|------|----------|
| `/ima-note` | IMA 个人笔记 | 搜索笔记、创建笔记、知识库管理 |
| `/youdaonote` | 有道云笔记 | 网页剪藏、笔记管理、资讯推送 |
| `/wechat-formatter` | 微信公众号排版 | 一键排版、多主题风格、HTML 预览 |

---

### 💼 飞书/Lark 办公套件

#### 基础配置
| Skill | 用途 | 使用场景 |
|-------|------|----------|
| `/lark-shared` | 基础配置 | 初始化配置、登录授权、权限管理 |
| `/lark-openapi-explorer` | OpenAPI 探索 | 查找原生飞书 API 接口 |
| `/lark-skill-maker` | 自定义 Skill | 封装飞书 API 为可复用 Skill |

#### 沟通协作
| Skill | 用途 | 使用场景 |
|-------|------|----------|
| `/lark-im` | 即时通讯 | 发送消息、查看聊天记录、群管理 |
| `/lark-mail` | 邮箱管理 | 起草/发送邮件、回复转发、附件管理 |
| `/lark-contact` | 通讯录 | 查询组织架构、搜索员工信息 |
| `/lark-calendar` | 日历管理 | 创建日程、查询忙闲、会议安排 |
| `/lark-vc` | 视频会议 | 查询会议记录、获取会议纪要 |
| `/lark-approval` | 审批管理 | 审批实例、审批任务管理 |

#### 文档与知识
| Skill | 用途 | 使用场景 |
|-------|------|----------|
| `/lark-doc` | 云文档 | 创建/编辑文档、插入图片、搜索文档 |
| `/lark-drive` | 云空间 | 文件上传下载、权限管理、评论管理 |
| `/lark-wiki` | 知识库 | 知识空间管理、文档节点组织 |
| `/lark-minutes` | 妙记 | 获取会议纪要、AI 总结、音视频下载 |
| `/lark-whiteboard` | 画板 | 绘制架构图、流程图、思维导图 |

#### 数据与任务
| Skill | 用途 | 使用场景 |
|-------|------|----------|
| `/lark-base` | 多维表格 | 创建表格、字段管理、数据分析 |
| `/lark-sheets` | 电子表格 | 创建表格、批量读写、导出数据 |
| `/lark-task` | 任务管理 | 创建待办、任务跟踪、任务分配 |

#### 自动化工作流
| Skill | 用途 | 使用场景 |
|-------|------|----------|
| `/lark-workflow-meeting-summary` | 会议纪要 | 整理会议纪要、生成会议周报 |
| `/lark-workflow-standup-report` | 日程摘要 | 生成日程与待办摘要 |
| `/lark-event` | 事件订阅 | 实时监听飞书事件 |

---

### 🤖 AI Agent 与自动化

| Skill | 用途 | 使用场景 |
|-------|------|----------|
| `/agency-agents` | 专业 AI Agent | 61 个专业 agent（工程/设计/营销等） |
| `/autoglm-browser-agent` | 浏览器自动化 | 网页操作、数据采集、社交媒体互动 |
| `/browser-use` | 浏览器自动化 | 导航网页、填写表单、数据提取 |
| `/markdown-proxy` | 网页转 Markdown | 抓取网页内容、登录墙页面访问 |
| `/mem0` | 持久化记忆 | 对话记忆、用户偏好、个性化 |
| `/mem0-codex` | 记忆集成 | Codex 持久化记忆集成 |
| `/self-improvement` | 持续改进 | 记录学习、错误纠正、知识更新 |

---

### 🔍 代码质量与测试

| Skill | 用途 | 使用场景 |
|-------|------|----------|
| `/bmad-method` | BMAD 质量框架 | 全面代码审查、Bug 检查、UI/UX 优化 |
| `/gstack` | 无头浏览器测试 | QA 测试、站点测试、响应式检查 |

---

### 📊 其他工具

| Skill | 用途 | 使用场景 |
|-------|------|----------|
| `/deer-flow` | 深度研究 | 研究报告、报告生成 |
| `/skill-creator` | 创建自定义 Skill | 封装原子 API、编排多步流程 |
| `/tencent-meeting-mcp` | 腾讯会议 | 视频会议管理、会议记录 |

---

## 常用快捷命令

### 飞书相关
- `+agenda` - 快速查看今日/近期日程
- `+create` - 快速创建日程
- `+freebusy` - 查询忙闲状态
- `+rsvp` - 回复日程邀请
- `+suggestion` - 获取时间推荐方案

### 表格操作
- `+table` - 表格操作
- `+field` - 字段管理
- `+record` - 记录操作

---

## 注意事项

1. **权限配置**: 首次使用飞书相关技能需要运行 `lark-cli config init` 和 `lark-cli auth login`
2. **身份切换**: 使用 `--as user/bot` 参数切换身份
3. **浏览器自动化**: 首次使用 `browser-use` 需运行 `uvx browser-use install`
4. **技能建议**: gstack 包含开发工作流建议功能，可根据场景自动提示

---

## 配置示例

### 飞书 CLI 初始化
```bash
lark-cli config init
lark-cli auth login
```

### 浏览器自动化安装
```bash
uvx browser-use install
```

---

## 更新日志

本文档基于 Trae IDE 当前可用 skills 生成，skills 列表可能随系统更新而变化。
