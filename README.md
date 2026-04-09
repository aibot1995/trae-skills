# Trae IDE Skills Collection

![Trae IDE Skills](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=professional%20developer%20tools%20dashboard%20with%20AI%20skills%20icons%20and%20categories&image_size=landscape_16_9)

## 项目简介

这是一个 Trae IDE 技能（Skills）的配置文件集合，包含了所有内置技能的详细配置信息。每个技能都有完整的功能描述、操作参数、使用示例和 API 配置。

## 技能分类

| 类别 | 技能数量 | 描述 |
|------|---------|------|
| **design-ux** | 21 | 设计与 UI/UX 优化相关技能 |
| **lark-suite** | 11 | 飞书/Lark 办公套件集成技能 |
| **ai-agents** | 5 | AI Agent 与自动化工具 |
| **notes-docs** | 3 | 笔记与文档管理工具 |
| **code-quality** | 2 | 代码质量与测试工具 |
| **other-tools** | 3 | 其他实用工具 |
| **总计** | **45** | 所有 Trae IDE 内置技能 |

## 技能配置文件结构

每个技能配置文件包含以下内容：

```json
{
  "skill": {
    "name": "技能名称",
    "command": "/技能命令",
    "category": "技能类别",
    "description": "技能描述",
    "features": ["功能1", "功能2"],
    "operational_parameters": {
      "参数名": {
        "type": "参数类型",
        "description": "参数描述"
      }
    },
    "usage_examples": ["使用示例1", "使用示例2"],
    "api_config": {
      "api_key": "个人 key",
      "endpoint": "API 端点",
      "method": "HTTP 方法"
    },
    "requirements": ["需求1", "需求2"],
    "output": {
      "type": "输出类型",
      "format": "输出格式"
    }
  }
}
```

## 快速开始

### 1. 查看技能列表

使用 `skills-index.json` 文件查看所有技能的分类和列表：

```bash
cat skills-index.json
```

### 2. 查看技能详情

进入对应分类目录查看技能配置文件：

```bash
# 查看设计相关技能
ls design-ux/

# 查看飞书集成技能
ls lark-suite/
```

### 3. 使用技能

在 Trae IDE 中使用 `/技能命令` 格式调用技能：

```
/adapt          # 响应式设计适配
/animate        # 添加动画效果
/lark-doc       # 飞书文档操作
/browser-use    # 浏览器自动化
```

## 技能详细说明

### 设计与 UI/UX 优化 (design-ux)

- **adapt**: 响应式设计适配
- **animate**: 动画和微交互
- **arrange**: 布局和视觉层次优化
- **audit**: 技术质量检查
- **bolder**: 增强视觉冲击力
- **clarify**: 改进 UX 文案
- **colorize**: 添加色彩策略
- **critique**: UX 设计评估
- **delight**: 添加愉悦交互
- **distill**: 简化设计
- **extract**: 提取设计系统
- **frontend-design**: 前端界面开发
- **harden**: 增强健壮性
- **normalize**: 对齐设计规范
- **onboard**: 新手引导设计
- **optimize**: 性能优化
- **overdrive**: 高级特效
- **polish**: 最终打磨
- **quieter**: 降低视觉强度
- **ui-ux-pro-max-skill**: 高级 UI/UX 优化
- **teach-impeccable**: 设计上下文配置

### 飞书/Lark 办公套件 (lark-suite)

- **lark-shared**: 基础配置
- **lark-doc**: 云文档操作
- **lark-sheets**: 电子表格操作
- **lark-im**: 即时通讯
- **lark-calendar**: 日历管理
- **lark-contact**: 通讯录
- **lark-drive**: 云空间
- **lark-mail**: 邮箱管理
- **lark-task**: 任务管理
- **lark-base**: 多维表格
- **lark-vc**: 视频会议

### AI Agent 与自动化 (ai-agents)

- **agency-agents**: 专业 AI Agent 集合
- **autoglm-browser-agent**: 智能浏览器自动化
- **browser-use**: 浏览器自动化
- **mem0**: 持久化记忆平台
- **markdown-proxy**: 网页转 Markdown

### 笔记与文档管理 (notes-docs)

- **ima-note**: IMA 个人笔记服务
- **youdaonote**: 有道云笔记
- **wechat-formatter**: 微信公众号排版

### 代码质量与测试 (code-quality)

- **bmad-method**: BMAD 质量框架
- **gstack**: 无头浏览器测试

### 其他工具 (other-tools)

- **deer-flow**: 深度研究框架
- **skill-creator**: 创建自定义技能
- **tencent-meeting-mcp**: 腾讯会议集成

## 配置说明

### API Key 配置

所有技能的 API Key 已设置为 "个人 key" 占位符，请根据实际情况替换为真实的 API Key。

### 环境要求

- Trae IDE
- 对应服务的账号（如飞书、腾讯会议等）
- 部分技能需要额外配置（如浏览器自动化需要安装 Chromium）

## 项目结构

```
trae-skills/
├── ai-agents/          # AI Agent 与自动化
├── code-quality/       # 代码质量与测试
├── design-ux/          # 设计与 UI/UX 优化
├── lark-suite/         # 飞书/Lark 办公套件
├── notes-docs/         # 笔记与文档管理
├── other-tools/        # 其他工具
├── README.md           # 项目说明
├── skill 使用说明.md     # 详细使用文档
├── skills-index.json   # 技能索引
└── skills-配置示例.json  # 配置示例
```

## 贡献指南

欢迎提交 Issue 和 Pull Request 来改进这个项目。

1. Fork 本仓库
2. 创建特性分支
3. 提交更改
4. 推送到分支
5. 开启 Pull Request

## 许可证

本项目采用 MIT 许可证。

## 联系方式

- 项目地址：https://github.com/yourusername/trae-skills
- 问题反馈：https://github.com/yourusername/trae-skills/issues

---

**Trae IDE Skills Collection** - 提升开发效率的强大工具集
