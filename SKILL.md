# Engineering Practice Skill

记录和管理工程实践经验，包括代码操作、工具选择、失败教训等。

## 触发条件

当用户进行以下操作时自动触发：
- 进行代码编写、修改、调试
- 选择技术栈或工具
- 遇到问题多次尝试失败
- 完成代码任务后的复盘
- 请求记录工程操作经验
- 请求使用代码审查检查清单
- 请求工具/技术选择建议

## 核心能力

### 1. 操作记录
记录详细的工程操作，包含：
- 日期、场景、目标
- 使用的工具/技术
- 具体操作步骤
- 结果（成功/失败）
- 学到的教训

### 2. 失败复盘
当用户多次尝试解决问题失败时，自动建议使用失败复盘模板：
- 问题描述
- 尝试过的方案
- 最终解决方案
- 根本原因分析
- 防止再次发生的措施

### 3. 工具选择决策
帮助选择技术栈/工具时：
- 需求分析
- 候选选项对比（优点/缺点/适用场景）
- 最终选择及理由
- 使用注意事项

### 4. 代码审查检查清单
内置代码审查检查清单：
- 一般检查（可读性、命名、注释、错误处理）
- 安全检查（敏感信息、输入验证、权限）
- 性能检查（资源释放、缓存、异步）

### 5. 配置变更记录
记录配置修改：
- 变更内容及原因
- 变更前后对比
- 回滚方案
- 验证方法

## 模板库

### 内置模板位置
- `references/templates/operation-record.md` - 操作记录模板
- `references/templates/failure-postmortem.md` - 失败复盘模板
- `references/templates/tool-decision.md` - 工具选择模板
- `references/templates/code-review-checklist.md` - 代码审查清单
- `references/templates/config-change.md` - 配置变更模板

### 使用方式
用户可以：
1. 直接说"记录一下这次操作"
2. 说"帮我复盘一下这个问题"
3. 说"用什么工具好"
4. 说"代码审查清单"

## 模板选择逻辑

根据用户场景自动推荐最合适的模板：

| 用户意图 | 推荐模板 | 触发关键词 |
|----------|----------|------------|
| 记录刚才做的操作 | operation-record | "记录操作"、"刚做了什么" |
| 复盘失败的问题 | failure-postmortem | "复盘"、"失败教训"、"踩坑" |
| 选择技术/工具 | tool-decision | "用什么好"、"选择哪个"、"推荐工具" |
| 代码审查 | code-review-checklist | "审查代码"、"code review"、"检查清单" |
| 记录配置变更 | config-change | "配置改了"、"配置变更"、"修改配置" |

### 自动检测逻辑
1. 检测用户消息中的关键词
2. 如果检测到多次失败尝试（同一问题>2次），自动推荐 failure-postmortem
3. 如果用户说"记录一下"，根据上下文判断模板类型

## 模板定制

### 自定义模板变量
每个模板支持以下变量：
- `{{date}}` - 自动填充当前日期
- `{{author}}` - 自动填充用户名

### 自定义模板
用户可以创建自己的模板：
1. 在 `references/templates/` 目录创建 `.md` 文件
2. 使用 `{{变量名}}` 语法定义占位符
3. 说"用我的 xxx 模板"来使用

### 模板修改
用户可以说"修改 operation-record 模板"来调整现有模板

## 知识库

### references/best-practices.md
常见代码场景的最佳实践

### references/tool-selection.md
工具选择指南

### references/common-errors.md
常见错误及解决方案

## 与其他 Skill 的集成

### flomo 集成
可选：自动将记录同步到 flomo
- 需要 flomo skill 已配置
- 使用 `flomo-save` 命令同步

## 输出格式

所有记录默认保存到 `memory/YYYY-MM-DD.md`，
并可选择同步到 flomo。

### 输出示例

#### 操作记录输出
```markdown
## 工程操作记录 - 2026-03-12

### 基本信息
- **场景**: 创建 engineering-practice skill
- **目标**: 记录工程实践经验
- **工具/技术**: OpenClaw, Claude Code

### 操作步骤
1. 创建 skill 目录结构
2. 编写 SKILL.md 主体
3. 添加模板文件

### 结果
- [x] 成功

### 学到的教训
- skill 路径要在 workspace 内
- 模板要支持变量替换
```

#### 失败复盘输出
```markdown
## 失败复盘 - 2026-03-12

### 问题描述
写入 skill 文件失败

### 尝试的方案
1. 写入 ~/.openclaw/skills/ → 失败 (超出 sandbox)
2. 写入 ~/clawd/skills/ → 成功

### 最终解决方案
使用 workspace 路径

### 防止再次发生
- 记住 workspace 边界
- 优先使用 ~/clawd/skills/
```

---

*Created: 2026-03-12*
*Last Updated: 2026-03-12*
