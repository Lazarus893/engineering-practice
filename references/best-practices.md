# 常见代码场景最佳实践

## ⚠️ 核心原则：大批量 Coding 必须用 ACP

**所有大规模代码编写/修改任务，必须通过 ACP 方式调用 Claude Code 或 Codex，禁止直接手写代码！**

### 为什么？
- ACP 模式下模型能力更强，能处理复杂代码逻辑
- 可以利用 Codex/Claude Code 的代码理解和生成能力
- 更符合"AI 协作"而非"AI 执行"的定位

### 怎么用？
```bash
# 正确 - 通过 ACP 调用 coding agent
sessions_spawn runtime:"acp" agentId:"coding" task:"帮我写一个 React 组件..."

# 错误 - 直接自己写代码
# (禁止大量手写代码)
```

### 触发场景
- 写一个新的 React 组件
- 重构现有代码
- 生成一个完整的功能模块
- 大规模代码修改 (>50行)
- 任何需要"写代码"的任务

---

## OpenClaw/Agent 工作流

### Skill 开发
- **触发条件**要明确：描述 + 关键词，让模型知道什么时候调用
- **保持简洁**：SKILL.md 主体 < 500 行，超出则拆分到 references/
- **渐进式披露**：frontmatter (100词) → body (<500行) → references (无限)
- **测试很重要**：有客观输出的 skill 需要测试用例验证
- **描述要"pushy"**：稍微强势一点，确保模型在合适场景触发

### Coding Agent (Codex/Claude Code)
- **必须用 pty:true**：交互式终端应用，没有 PTY 会卡住或输出损坏
- **需要 git 目录**：Codex 只在可信 git 目录运行，临时工作用 `mktemp -d && git init`
- **workdir 很重要**：指定工作目录，避免模型读取无关文件
- **后台模式**：长任务用 background:true，返回 sessionId 跟踪进度
- **进度汇报**：启动时发消息，之后只在里程碑/问题时更新

### GitHub 操作
- **PR Review**：不要在 OpenClaw 项目目录审查，克隆到临时目录
- **批量处理**：用 git worktree 并行处理多个 PR
- **CI 检查**：用 `gh pr checks` 看 CI 状态，`gh run view --log-failed` 看失败日志
- **JSON 输出**：用 `--jq` 过滤需要字段

### 消息平台 (Slack/Discord)
- **channelId + messageId**：操作消息需要这两个 ID
- **React 适度**：只对重要消息回应，避免过度 React
- **安全第一**：不要在公开频道发送敏感信息

## 前端开发

### React 组件设计
- 使用函数组件 + Hooks
- 保持组件单一职责
- 合理拆分大组件
- 使用 memo/useMemo/useCallback 优化性能

### 状态管理
- 组件本地状态用 useState
- 跨组件共享状态用 Context 或状态管理库
- 服务端状态用 React Query/SWR

### 样式
- 使用 CSS Modules 或 Tailwind
- 避免全局样式污染

## 后端开发

### API 设计
- RESTful 风格
- 正确的 HTTP 方法使用
- 统一的错误响应格式
- 版本控制

### 数据库
- 使用 ORM 的同时了解 SQL
- 合理使用索引
- 迁移脚本要幂等
- 敏感数据加密存储

### 错误处理
- 区分可恢复和不可恢复错误
- 记录足够上下文
- 不要暴露内部细节给用户

## 通用工程

### Git 使用
- 小而频繁的提交
- 有意义的提交信息
- 使用分支开发
- Code review 必须

### 测试
- 单元测试覆盖核心逻辑
- 集成测试覆盖关键流程
- E2E 测试覆盖关键路径

### 日志
- 结构化日志
- 适当的日志级别
- 包含上下文信息
- 避免敏感信息日志

### 系统监控
- 定期检查系统资源 (CPU/内存/磁盘)
- 设置阈值告警
- 关注端口绑定和网络连接

---

## 🌐 浏览器自动化 (agent-browser)

### 场景：无法爬取的网页

对于需要登录/Javascript 渲染/反爬的网页，使用浏览器自动化：

### OpenClaw 内置浏览器
```typescript
// 启动浏览器
browser(action="start", target="host")

// 导航到 URL
browser(action="navigate", url="https://example.com", target="host")

// 获取页面快照 (可访问性树)
browser(action="snapshot", compact=true, target="host")

// 截图
browser(action="screenshot", target="host")
```

### Vercel agent-browser CLI
```bash
# 启动
agent-browser open "https://example.com"

# 截图
agent-browser screenshot

# 获取可访问性树
agent-browser snapshot -i  # 只交互元素

# 点击元素
agent-browser click @ref

# 填表单
agent-browser fill @selector "text"
```

### 适用场景
- 需要登录后才能访问的页面
- Javascript 动态渲染的内容
- 反爬虫保护的网站
- 截图保存网页状态
- 自动化测试

### 注意事项
- agent-browser CLI 需要项目环境或设置 AGENT_BROWSER_HOME
- OpenClaw 内置浏览器更简单直接
- 复杂交互可以用 --headed 模式查看浏览器窗口

---

## 🏛️ Impeccable 系列技能要点 (pbakaus/impeccable)

### 1. 设计上下文收集 (teach-impeccable)
**新项目开始前必须执行：**

1. **探索代码库**：README、package.json、现有组件、品牌资产、设计 tokens
2. **询问 UX 问题**：
   - 用户是谁？使用场景？
   - 品牌个性：3 个词形容？
   - 视觉偏好：minimal/bold/elegant/playful/technical？
   - 主题：light/dark/both？
3. **写入 CLAUDE.md**：生成 Design Context 部分，指导后续所有设计决策

### 2. 跨平台适配 (adapt)
**关键原则：适配不是缩放，是为新场景重新思考体验**

| 平台 | 关键策略 |
|------|----------|
| Mobile | 单列布局、44x44px 触摸目标、底部导航、拇指区设计 |
| Tablet | 双列布局、横向纵向自适应、主从视图 |
| Desktop | 多列布局、常驻侧边栏、键盘快捷键、hover 状态 |
| Print | 移除交互元素、页码、适当分页 |
| Email | 600px 窄宽、表格布局、内联 CSS、大按钮 |

**重要**：真实设备测试 > 浏览器 DevTools 模拟

### 3. 精细打磨 (polish)
**发布前最后一步，确保细节完美**

#### 视觉对齐与间距
- 像素级对齐，使用设计系统的 spacing scale
- 光学对齐：图标可能需要偏移以实现视觉居中

#### 交互状态
每个交互元素必须有：**default → hover → focus → active → disabled → loading → error → success**

#### 微交互与过渡
- 过渡时间：150-300ms
- 使用 ease-out-quart/quint/expo，不要 bounce/elastic
- 60fps 动画，只 animate transform 和 opacity

#### 排版
- 行宽：45-75 字符
- 无孤行（单字在最后一行）

#### 无障碍
- 所有文本对比度满足 WCAG 标准
- 支持 prefers-reduced-motion

#### 代码质量
- 无 console.log
- 无注释掉的代码
- 无未使用的 import

### 4. 性能优化 (optimize)

#### 加载性能
- 图片：WebP/AVIF 格式、srcset、lazy loading
- JS：code splitting、tree shaking、动态 import
- CSS：关键 CSS 内联、移除未使用 CSS
- 字体：font-display: swap、subset

#### 渲染性能
- 避免 Layout Thrashing（读写分离）
- 减少重排重绘

#### Core Web Vitals
- **LCP** ( Largest Contentful Paint )：< 2.5s
- **INP** ( Interaction to Next Paint )：< 200ms  
- **CLS** ( Cumulative Layout Shift )：< 0.1

---

*基于 OpenClaw 技能库和工程实践整理*
