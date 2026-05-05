# AI Agent Dev Assistant Demo

这是一个用于 Xiaomi MiMo token plan 申请的演示项目，展示一个面向个人开发者和小团队的 AI Agent 自动化研发助手原型。

## 项目目标

该 Agent 将自然语言需求转化为可执行研发流程：

1. 读取需求并拆解任务。
2. 生成执行计划。
3. 产出代码变更建议或示例实现。
4. 运行测试/校验步骤。
5. 输出结构化验收报告。

## Demo 场景

用户输入：

> 请为一个 Todo API 增加任务优先级字段，并补充测试与验收说明。

Agent 自动生成：

- `tasks/demo_task.md`：任务输入和验收标准。
- `results/demo_plan.json`：结构化执行计划。
- `results/demo_report.md`：执行与验收报告。
- `screenshots/`：终端运行、任务队列、结果报告截图。

## 工作流

```text
自然语言需求
  -> Agent 读取任务
  -> 生成计划 demo_plan.json
  -> 执行/校验
  -> 生成 demo_report.md
  -> 输出完成状态 done
```

## 适用价值

这个原型用于验证 AI Agent 在长任务规划、多轮修复、代码理解、测试日志分析和交付报告生成中的实际可行性。后续可扩展为多 Agent 并行执行、自动代码审查、自动回归测试和项目级任务队列。

## 证明材料

可上传以下文件或截图：

- `screenshots/terminal_demo.png`
- `screenshots/task_queue.png`
- `screenshots/result_report.png`
- `results/demo_plan.json`
- `results/demo_report.md`

