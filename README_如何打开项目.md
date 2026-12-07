# 反无人机 Demo 启动说明

交付日期：2026-11-25。本包对应当前运行的 Demo，包含最新前端、后端覆盖代码、离线 Docker 镜像、知识图谱数据库备份、研究数据及已保存的规则库。请使用根目录的“启动项目.bat”。历史启动脚本和历史说明仅供参考。

## 1 准备环境

- Windows 64 位电脑，安装并启动 Docker Desktop，使用 WSL 2 / Linux containers。若安装 WSL 后提示重启，先重启电脑。
- Docker Compose 2.24.4 或更高版本。Docker 至少分配 4 GB 内存，建议整机有 16 GB 内存、预留 20 GB 磁盘空间。
- 安装 Python 3.10 或更高版本，安装时启用 PATH，确保新开的 PowerShell 能执行 `py -3 --version` 或 `python --version`。桥接程序只使用 Python 标准库，无需额外 pip 安装。
- 安装 Codex 桌面应用并登录自己的账号。默认模型为 `gpt-6.1-sol`，账号需要能够调用该模型且额度可用。模型调用需要联网；包内不包含发送方登录信息。
- 程序和基础数据随包提供，但自然语言任务解析、三方案生成、规则生成仍依赖模型，不能视为完全离线功能。

## 2 首次打开

1. 将 ZIP 完整解压到一个可写目录，例如 `D:\AntiUAVDemo`。不要在压缩软件里直接运行脚本，不要只解压启动文件。
2. 启动 Docker Desktop，等待引擎就绪；确认 Codex 已登录。
3. 双击根目录 **启动项目.bat**。首次启动会导入镜像、恢复数据库，并自动生成当前电脑专用配置，可能需要数分钟。
4. 浏览器会自动打开 `http://127.0.0.1:5173/`。窗口显示 Local URL 和 LAN URL 后即可使用。
5. 如 Windows 阻止脚本，右键 ZIP → 属性 → 若有“解除锁定”则勾选后重新解压；也可从 PowerShell 执行 `powershell -NoProfile -ExecutionPolicy Bypass -File .\start-project.ps1`。

脚本不会安装 Docker、Python 或 Codex，也不会代替用户完成账号登录。普通启动不需要管理员权限。

## 3 局域网访问

其他电脑连接同一个局域网后，打开启动窗口显示的 `http://本机IPv4地址:5173/`。原电脑的 `192.168.110.7` 不是固定交付地址；换电脑或网络后要使用新地址。可用 `ipconfig` 查看有默认网关的 WLAN/以太网 IPv4 地址。

默认页面监听 5173 端口，没有网页登录密码，仅供可信局域网演示。不要把此端口直接映射到公网；本包不启用公网隧道。

若本机可打开、其他电脑打不开，可在**管理员 PowerShell**执行以下命令，仅放行局域网来源：

```powershell
New-NetFirewallRule -DisplayName 'AntiUAV Demo LAN TCP 5173' -Direction Inbound -Action Allow -Protocol TCP -LocalPort 5173 -RemoteAddress LocalSubnet -Profile Any
```

同时检查两台电脑是否处于同一网络，以及 Wi-Fi 是否开启客户端隔离。

## 4 使用流程

1. 在状况列表选择或登记一个状况，系统根据任务名称和描述识别任务并抽取子图。
2. “子图可视化”“本次可用知识与规则”“GraphPatch”可点击展开。
3. 点击“生成三套处理方案”，等待后台生成，然后人工选择一套。生成耗时随模型和网络变化。
4. 方案被选中后可生成候选规则；选中需要保留的规则并确认加入规则库。
5. 执行是演示模拟，普通步骤自动推进；出现需要调整方案的状况时由人工选择后继续。GraphPatch 是预览，不代表已写入知识图谱。

## 5 再次启动与停止

再次使用时先启动 Docker Desktop，再双击“启动项目.bat”。双击“停止项目.bat”会停止本包容器和本包启动的模型桥接进程，保留 Docker 数据卷与规则文件。

不要执行 `docker compose down -v`，除非明确需要删除这份部署的数据。不要把正在运行的项目目录移动或改名。

## 6 常见问题

- **找不到 Docker / 引擎未启动**：打开 Docker Desktop，等待就绪；安装后重新打开启动窗口。检查是否为 Linux 容器模式。
- **模型暂时未完成生成**：先在 Codex 中验证账号能正常对话，再检查额度、网络和模型权限。详细状态见 `codex-integration/last-status.txt`，调用日志见 `last-error.log`、`bridge.stderr.log`。日志可能包含任务文本，不要随意公开。
- **Codex 更新后不可用**：桥接程序会尝试定位已安装的新版本。停止本包并重新启动可更新配置；不要把别人的 `bridge-config.json` 或登录文件复制过来。
- **端口已占用**：先停止旧演示。首次启动也可执行 `powershell -NoProfile -ExecutionPolicy Bypass -File .\start-project.ps1 -WebPort 5183 -BridgePort 5188`。已有 `.runtime.env` 后，端口以其中的 `WEB_PORT`、`CODEX_BRIDGE_PORT` 为准；修改前先停止本包，再启动。防火墙端口也要相应调整。
- **方案过期 / 409**：任务快照或服务重启后旧候选不能继续使用，请重新生成。不要通过关闭版本检查来绕过。
- **页面不是最新的**：按 Ctrl+F5 强制刷新。最新版已兼容局域网 HTTP 环境的 UUID 创建。
- **地图底图没有加载**：底图需要联网，并受地图服务的访问限制影响；离线镜像不包含完整地图瓦片。
- **启动配置后更换模型**：停止本包，在 `.runtime.env` 修改 `OPENAI_MODEL`，再启动。模型名称必须是当前账号实际有权使用的模型。

## 7 文件说明

- `start-project.ps1`：本次交付的 Windows 启动入口，自动寻找 Docker、Python 和 Codex，导入离线镜像并启动最新覆盖版本。
- `compose.yaml`：基础容器配置；融合与最新覆盖配置分别位于 `Keypoint4融合更新包`、`codex-integration`。
- `images`：原交付离线镜像。Windows 启动脚本使用 amd64 镜像；保留的 arm64 镜像不表示本次新增脚本已在 Mac/Linux 验证。
- `database/neo4j.dump`：初始知识图谱备份，首次部署恢复到新建的数据卷。
- `research`、`source`、`docs`：原始研究数据、基础源码和历史技术资料。
- `codex-integration/frontend-dist`：当前可运行前端；`frontend-src`：对应最新源码。修改前端后需要重新构建并更新 `frontend-dist`，只改源码不会改变正在运行的页面。
- `codex-integration/data/rule_library.json`：打包时已保存的规则库，启动后继续写入这个本地目录。
- `PACKAGE_SHA256SUMS.txt`：本次压缩包内文件校验清单；旧 SHA256SUMS.txt 已移除，避免误把新版覆盖文件判为损坏。

本包不包含发送方的 `.runtime.env`、桥接令牌、Codex 登录信息、公网访问密码、请求临时文件和运行日志。新电脑会生成自己的配置。浏览器本地保存的状况、计划与进行中的执行会话不随包迁移；本包不是正在运行的系统全部状态的快照。

## 8 验证范围

本机已验证当前 Demo 的启动、局域网 HTTP 子图抽取和模型三方案生成。交付包会检查脚本语法、Compose 合并配置、文件校验和 ZIP 完整性；未在一台全新电脑上安装运行所有依赖。遇到问题时保留报错文本，优先检查 Docker 状态和自己的 Codex 登录状态。
