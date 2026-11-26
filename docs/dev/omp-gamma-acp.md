# T3 的 OMP Gamma MCP 接入（dell）

OMP 的 ACP 模式只接收客户端声明的 MCP，不从 `~/.omp/agent/mcp.json` 自动挂载工具。T3 的 ACP Registry 配置没有自定义 MCP 字段。本机因此让 `userdata/settings.json` 中的 `providerInstances.omp.config.commandPath` 指向 `~/.t3/bin/omp-acp-gamma`，启动参数仍为 `acp`，底层仍是 `/usr/local/bin/omp`。无需重启 T3 服务；变更在重新启动 OMP 会话后生效。

包装器在 ACP 的新建、加载和恢复请求中保留 T3 原有服务，只添加已在用户 OMP 配置里启用的 `gamma_write`。它仅接受 `http://127.0.0.1:9001/mcp-write`，不会复制、传递或记录凭据。OMP 用 `dell` 自己已授予的 OAuth 权限连接；其他用户、Provider、现有审批方式和 Gamma 的工作区权限不变。此端点具备已授权工作区的写入及删除能力，不是只读端点；验收只调用 `list_workspaces`，不修改 Gamma 内容。不支持通过包装器接入其他端点或 OMP profile。

已在实际 T3 OMP 对话验证：OMP 默认将此类 MCP 工具挂为会话内置命令，`mcp__gamma_write_list_workspaces -j '{}'` 返回两个工作区，未写入 Gamma。

回滚：把同一设置的 `commandPath` 改回 `/usr/local/bin/omp`，再启动新的 OMP 会话；如需立即撤回已有连接，在 OMP 中结束相关会话，必要时在 Gamma 的 Settings → AI → Integrations 撤销该授权。
