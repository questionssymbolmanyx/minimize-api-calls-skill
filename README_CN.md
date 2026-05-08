# minimize-api-calls

Hermes Agent 技能：通过智能批量、工具选择和速度优化，大幅减少 AI API 调用次数。

## 做什么

- **5-60%** 减少 API 调用，不牺牲质量
- 决策框架：何时批量 vs 保持顺序
- 速度优化：工具延迟分级、上下文瘦身、流式输出
- 批量操作质量保障模式
- 对话中反模式自检信号
- 真实案例 before/after 对比

## 快速示例

```python
# 优化前（8次调用）：查找并修复所有 TODO
search_files("TODO") -> read_file("a.py") -> patch("a.py")
read_file("b.py") -> patch("b.py")
read_file("c.py") -> patch("c.py") -> terminal("pytest")

# 优化后（3次调用）：同等质量，节省5次
search_files("TODO")                         # 一次找到所有
execute_code:                                 # 批量读取+修复
  for match in matches:
      data = read_file(match.path, offset=match.line-2, limit=10)
      patch(match.path, old, new)
terminal("pytest | grep -E 'FAILED|passed'")  # 只输出摘要
```

## 安装

```bash
# 复制到 Hermes 技能目录
cp -r minimize-api-calls ~/.hermes/skills/

# 或使用 skill manager
hermes skill install ./minimize-api-calls
```

## 核心三定律

1. **独立就批量** — 没有数据依赖 → 批量更好
2. **依赖就顺序** — 每步依赖上一步输出 → 保持顺序
3. **能混合就混合** — 批量收集 → 推理 → 批量执行（最佳质效比）

黄金法则：如果批量会丢失 LLM 做出同等决策所需的信息，就不要批量。如果信息保留了，就始终批量。

速度法则：上下文中每个 token 每轮都被处理。最快的调用 = 最小输入 + 最小输出 + 最少网络往返。

## 结构

| Section | 内容 |
|---|---|
| Core Principles | 三定律 + 成本模型 |
| Decision Framework | 决策流程图 + 三级分类 |
| Batching Patterns | 批量模式（搜索+读取、终端链式、渐进披露等）|
| Speed Optimization | 工具速度分级、上下文瘦身、提前终止、流式输出 |
| Quality Preservation | 输出格式化、决策点保留、降级回退 |
| Advanced Patterns | 自适应批量、混合模式、错误恢复、分块策略 |
| Anti-Patterns | 自检信号 + 17个常见坑点 |
| Case Studies | 5个真实场景 before/after |
| Quick Reference | 速查表 + 目标调用数 + 检查清单 |

## 版本

6.0.0 — 整合打磨，公开发布。

## License

MIT
