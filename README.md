# Fine-grained Text Realization

研究文生图模型的细粒度文本实现能力，围绕机制分析、方法开发与完整独立模型发布展开。当前处于研究规划阶段。

## 研究文档

- [研究总览与边界](docs/overview.md)
- [方法与研究假设](docs/methodology.md)
- [实验协议](docs/experiments.md)
- [证据与发现](docs/findings.md)
- [决策记录](docs/decisions.md)
- [工作区同步记录](SYNC.md)

## 项目工作规范

- [远程服务器与 Git 工作流程](docs/workflows/server-workflow.md)
- [可复用工作流目录](docs/README.md)

## 目录约定

研究方案、协议、证据记录以及任务沉淀形成的脚本和 Markdown 工作流统一放在 `docs/`，工作流由 `docs/README.md` 统一索引，根目录保留项目入口和同步记录。后续实现代码、运行配置和工具脚本分别放入 `src/`、`configs/`、`scripts/`，在实际需要时创建。数据、模型权重和实验输出不混放在文档目录；引入时单独规划存储与版本管理。
