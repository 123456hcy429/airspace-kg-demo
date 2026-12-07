# Anti-UAV Dynamic KG 演示交付包（DEMO_HANDOVER_V1）

构建编号：`20260922_203355`。这是可独立运行的容器化交付包，包含正式前端、FastAPI 后端、Neo4j 5.26.29 数据快照、Redpanda 24.3.18、本地几何与证据数据、Keypoint4 兼容只读审查模块、双架构离线镜像、完整源码和研究归档。

它不包含发送人的 API Key、数据库密码或 `.env`。Keypoint4 只提供规则审查和 GraphPatch 预览，不会提交 Neo4j，更不包含设备控制。真实 ADSB/OpenSky 与云模型默认关闭。

`research/reference/keypoint4_original` 仅用于源码对照，其中原包 `.bat/.ps1` 和云配置工具没有接入正式启动链，也不要直接执行；主平台入口始终是本交付根目录的启动脚本。

## 先准备什么

- Windows x64：安装并启动 Docker Desktop，启用 WSL2 与 Linux containers。
- Apple Silicon Mac：安装并启动 Docker Desktop。
- 不需要安装 Node、Python、pnpm、Conda、Git 或 Codex。
- 本机实测四个稳定容器合计约占 1.53 GiB 内存；Docker Desktop 当时分配 7.75 GiB。建议给 Docker 至少 4 GiB 内存。
- 解压后的交付目录约 3.1 GiB；加载镜像、创建数据库卷还会占用空间，建议至少保留 10 GiB 可用磁盘。

## 一键启动

1. 完整解压 ZIP，不要从压缩包预览窗口直接运行。
2. Windows 双击 `启动演示_Windows.bat`。
3. Apple Silicon Mac 双击 `启动演示_Mac.command`。若系统仅因下载文件权限阻止双击，在终端进入该目录执行 `chmod +x *.command *.sh deployment/scripts/*.sh`，再运行 `./启动演示_Mac.command`；不要关闭 Gatekeeper。
4. Linux x64 可运行 `bash 启动演示_Linux.sh`，但本轮没有在真实 Linux 主机做 GUI 全流程验收。

首次启动会校验包内 SHA-256、自动选择 `amd64` 或 `arm64` 镜像、生成新的本机 Neo4j 密码、加载离线镜像并把 `database/neo4j.dump` 恢复到本项目专属新卷。后续启动保留卷，不会重复导入。

网页地址：<http://127.0.0.1:5173/>。如在 `.runtime.env` 修改 `WEB_PORT`，请使用修改后的端口。

停止：Windows 双击 `停止演示_Windows.bat`；Mac 双击 `停止演示_Mac.command`。停止只删除本交付实例容器和网络，不删除数据库或消息卷。再次运行启动文件即可恢复。

## 不配置模型 Key 的演示步骤

1. 页面顶部应显示静态图规模 43,009 节点 / 66,434 关系；全库包含 Stage 1 后为 43,031 / 66,476。
2. 在任务输入区依次点示例：
   - “低空环境示例” → “开始分析” → “确认理解并生成子图”：131 节点 / 200 关系。
   - “保护性巡查示例”：131 / 200。
   - “证据追溯示例”：8 / 7，且标注未执行空间邻域检索。
3. 地图显示本地 GeoParquet 道路、机场和设施；无在线底图时仍可看到本地矢量，不应白屏。
4. 在任务结果下点“查看输入依据并开始审查”，确认 130 个真实节点、87 条真实关系、69 项证据；人工确认后生成 5 项 GraphPatch 预览。界面应明确显示数据库未修改、无提交能力。
5. 在“模拟数据”区域选择速度并点“启动模拟”，观察模拟目标从范围外进入、再离开；完成后点“重置”。该操作只写本交付副本的 `stage2c_simulation_v1` scope。
6. “生成智能分析结果”在无 Key 时应显示云模型未配置。已有封版分析若出现，必须标明回放/示例，不代表本次云调用。

## 在线能力如何启用

启动后会生成本机私有的 `.runtime.env`。同事可参考 `.env.example`，只在自己的 `.runtime.env` 中填写自己的 Provider、Key、模型与地域 endpoint，然后重启。任务文本与裁剪后的证据上下文会发送给其选择的云供应商；凭据与整库不会作为提示词发送。供应商可用性、额度和计费由同事账号决定，本交付未替同事验收。

真实动态来源默认 `ENABLE_EXTERNAL_DYNAMIC_SOURCES=false`。只有同事确认来源条款、网络和频率限制后才可显式启用；历史截图不是实时画面。离线 Web 构建也默认不加载商业/在线底图，若要在线底图需按开发文档用自己的服务配置重新构建。

## 常见问题

- Docker 没开：启动 Docker Desktop，等状态为 Running 后重试。
- 网页打不开：运行 `诊断_Windows.bat` 或 `诊断_Mac.command`，检查所有服务是否 healthy。
- 5173 被占用：编辑 `.runtime.env` 的 `WEB_PORT`（如 5273），再启动并访问新端口；脚本不会杀掉其他程序。
- 磁盘不足：清理本项目之外的数据须由用户自行判断；本包绝不运行全局 Docker 清理。
- 架构不匹配：确认 Windows 使用 x64 Linux containers，Apple Silicon 使用 arm64；脚本会拒绝未知架构。
- 缺少几何文件：确认 `research/data/processed` 完整存在并重新核对 `SHA256SUMS.txt`。
- 首次模拟提示 Kafka consumer assignment timeout：Redpanda 刚恢复时可能仍在协调消费者，等待约 30 秒后重试；不会绕过 Kafka 直接写 Neo4j。

更完整排障见 `docs/TROUBLESHOOTING.md`，能力边界见 `docs/CAPABILITY_MATRIX.md`。
