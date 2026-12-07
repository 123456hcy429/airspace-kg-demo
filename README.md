# 低空态势知识图谱演示

本项目使用 React、FastAPI、Neo4j 和 Redpanda 演示低空态势数据的地图与图谱联动、任务子图查询、证据追溯、规则审查和模拟事件回放。

## 下载

[2026-11-25 交付版 · airspace-kg-demo.zip](https://github.com/123456hcy429/airspace-kg-demo/releases/tag/v2026.11.25)（47.1 MiB）

SHA-256 `73dc16fc87742d30df04cf45fc47e99e0caf102149fd341d57bd6b1d46c071e4`

## 压缩包目录

| 目录 | 内容 |
| --- | --- |
| `source/anti_uav_dynamic_kg/` | 基础前后端源码、图谱模式、测试与开发脚本 |
| `codex-integration/` | 交付版前端源码与构建产物、后端覆盖、模型桥接与规则库 |
| `Keypoint4融合更新包/` | 融合覆盖、启动脚本与版本说明 |
| `deployment/` | 容器配置、构建脚本和验收工具 |
| `docs/`、`reports/` | 架构、开发、排障与历史验收记录 |
| `research/`、`licenses/` | 研究参考、数据清单和第三方许可说明 |

## 本地复现

完整启动需要原交付包中的离线镜像、Neo4j 快照和地理数据。Windows 交付版需要 Docker Desktop（WSL 2、Linux 容器）、Docker Compose 2.24.4 或更新版本、Python 3.10+ 和已登录的 Codex。按原交付说明运行 `启动项目.bat`，默认服务地址为 `http://127.0.0.1:5173/`。

- [Windows 交付版启动说明](README_如何打开项目.md)
- [基础离线版启动说明](README_先看这里.md)
