# 工具选择指南

## ⚠️ 核心原则：大批量 Coding 必须用 ACP

**所有大规模代码编写/修改任务，必须通过 ACP 方式调用 Claude Code 或 Codex！**

| 场景 | 推荐方式 | 说明 |
|------|----------|------|
| 大规模代码生成 | `sessions_spawn runtime:"acp"` | 通过 ACP 调用 coding agent |
| 代码审查 | Codex review | ACP 模式 |
| 轻量代码片段 | 直接手写 | <50 行简单代码可以用手写 |

**禁止**：直接手写大量代码 (>50行)

---

## Agent/Coding 工具

| 场景 | 推荐工具 | 替代方案 | 备注 |
|------|----------|----------|------|
| 代码生成/修复 | Codex | Claude Code, OpenCode, Pi | 必须用 pty:true |
| 代码审查 | Codex review | Claude Code | 克隆到临时目录 |
| 并行任务处理 | git worktree | 临时目录 | 适合多 PR 处理 |
| 代码片段/解释 | Claude Code | Codex | 轻量快速 |

## GitHub 操作

| 场景 | 推荐工具 | 备注 |
|------|----------|------|
| PR 管理 | gh CLI | pr checks, run view, api |
| Issue 管理 | gh issue | 列表、创建、评论 |
| CI/CD 监控 | gh run | --log-failed 看失败日志 |
| 批量查询 | gh api --jq | JSON 过滤 |

## 消息平台

| 平台 | 推荐工具 | 场景 |
|------|----------|------|
| Slack | slack tool | react, pin, send, edit |
| Discord | discord tool | react, send, thread |
| Telegram | message tool | 直接集成 |

## Google Workspace

| 场景 | 推荐工具 | 备注 |
|------|----------|------|
| Gmail | gog gmail | 搜索、发送、草稿 |
| Calendar | gog calendar | 事件创建、查询 |
| Drive | gog drive | 文件搜索 |
| Sheets | gog sheets | 读写、append |
| Docs | gog docs | 导出、读取 |

## 外部 API

| 场景 | 推荐工具 | 认证方式 |
|------|----------|----------|
| Twitter/X | bird | Cookie 认证 |
| 天气 | curl + wttr.in | 无需 key |
| RSS 订阅 | blogwatcher | URL 配置 |

## 系统监控

| 场景 | 推荐工具 | 备注 |
|------|----------|------|
| 进程监控 | process-watch | CPU/内存/网络/端口 |
| 端口查询 | lsof, netstat | 端口占用检查 |
| 资源告警 | process-watch watch | 阈值监控 |

## 文件处理

| 场景 | 推荐工具 | 备注 |
|------|----------|------|
| PDF 编辑 | nano-pdf | 自然语言编辑 |
| 图片生成 | nano-banana-pro | Gemini 3 Pro |
| 视频处理 | video-frames | ffmpeg 封装 |
| 语音合成 | sag (ElevenLabs) | TTS |

## 开发工具

| 场景 | 推荐工具 | 理由 |
|------|----------|------|
| 前端开发 | VS Code | 插件生态丰富 |
| Python | PyCharm / VS Code | 调试功能强 |
| 全栈 | VS Code | 统一体验 |

## 版本控制

| 场景 | 推荐工具 | 理由 |
|------|----------|------|
| 代码管理 | Git | 分布式分支友好 |
| 代码托管 | GitHub / GitLab | CI/CD 集成 |

## 容器化

| 场景 | 工具 |
|------|------|
| 容器 | Docker |
| 编排 | Docker Compose |

## CI/CD

| 场景 | 工具 |
|------|------|
| GitHub | GitHub Actions |
| GitLab | GitLab CI |

## Impeccable 系列 (代码质量)

| 场景 | 推荐 Skill | 说明 |
|------|------------|------|
| 收集设计上下文 | teach-impeccable | 新项目开始前运行，写入 CLAUDE.md |
| 跨平台适配 | adapt | 移动端/平板/桌面/打印/邮件适配 |
| 发布前打磨 | polish | 最终质量检查，对齐/间距/状态/微交互 |
| 性能优化 | optimize | 加载速度、渲染性能、图片优化 |
| 代码审查 | critique | 代码评审 |
| 澄清需求 | clarify | 需求不清晰时提问 |
| 前端设计 | frontend-design | 设计原则和反模式 |
| 代码规范化 | normalize | 统一代码风格 |

---

## 选择原则

1. **团队熟悉度** - 优先选择团队熟悉的工具
2. **生态系统** - 社区活跃、插件丰富
3. **维护状态** - 选择活跃维护的项目
4. **学习成本** - 权衡投入产出比
5. **集成能力** - 与现有工具链的兼容性

---

*基于 OpenClaw 现有技能库整理*
