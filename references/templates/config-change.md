# 配置变更记录模板

## 变更基本信息
- **日期**: {{date}}
- **变更类型**: {{type}} (新增/修改/删除)
- **配置文件**: {{config_file}}
- **变更人**: {{author}}

## 变更内容
### 变更原因
{{reason}}

### 变更描述
{{description}}

### 变更前
```diff
- {{before}}
```

### 变更后
```diff
+ {{after}}
```

## 回滚方案
### 回滚步骤
1. {{rollback_step1}}
2. {{rollback_step2}}

### 回滚验证
{{rollback_verification}}

## 验证方法
- [ ] 本地测试通过
- [ ] CI/CD 通过
- [ ] 监控指标正常

## 影响范围
- 影响的服务: {{affected_services}}
- 影响的功能: {{affected_features}}
- 用户可见影响: {{user_impact}}

## 相关信息
- 相关 issue/PR: {{related_issue}}
- 讨论链接: {{discussion_link}}

## 后续跟进
- [ ] 监控配置生效情况
- [ ] 确认无回归问题
