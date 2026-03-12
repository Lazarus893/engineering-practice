# 常见错误及解决方案

## OpenClaw/Agent

### Skill 写入失败
**错误**: `Path escapes sandbox root`
**原因**: 写入路径超出 workspace 范围
**解决**: 使用 `~/clawd/skills/` 而不是 `~/.openclaw/skills/`

### Coding Agent 卡住
**错误**: 交互式终端无响应
**原因**: 没有使用 pty:true
**解决**: 添加 `pty:true` 参数

### Codex 拒绝运行
**错误**: 不在可信 git 目录
**原因**: Codex 需要 git 目录
**解决**: `git init` 或在已有 git 目录运行

---

## 调试技巧

1. **日志是最好的朋友** - 添加详细日志
2. **最小复现** - 简化问题到最小场景
3. **版本控制** - 用 git 回退测试
4. **二分查找** - 快速定位问题区间
