# T3 的 OMP Gamma MCP 接入

OMP 的 ACP 模式只接收客户端声明的 MCP，不从 `~/.omp/agent/mcp.json` 自动挂载工具。T3 的 ACP Registry 配置没有自定义 MCP 字段。本机因此让 `userdata/settings.json` 中的 `providerInstances.omp.config.commandPath` 指向 `~/.t3/bin/omp-acp-gamma`，启动参数仍为 `acp`，底层仍是 `/usr/local/bin/omp`。无需重启 T3 服务；变更在重新启动 OMP 会话后生效。

包装器在 ACP 的新建、加载和恢复请求中保留 T3 原有服务，只添加已在用户 OMP 配置里启用的 `gamma_write`。它仅接受 `http://127.0.0.1:9001/mcp-write`，不会复制、传递或记录凭据。OMP 使用当前 Linux 用户独立的 OAuth 凭据，现有审批方式和 Gamma 工作区权限不变。此端点可写可删除，不是只读端点。不支持通过包装器接入其他端点或 OMP profile。

已在实际 T3 OMP 对话验证：OMP 默认将此类 MCP 工具挂为会话内置命令，`mcp__gamma_write_list_workspaces -j '{}'` 返回两个工作区，未写入 Gamma。

## 其他本机账户

已同步给 `yijiang`、`xue`、`jinlong`、`wenjing`、`zhenyu`：安装同一启动器到各自的 `~/.t3/bin/`，在各自的 `~/.omp/agent/mcp.json` 添加不含认证信息的 Gamma 地址，仅更新其 T3 OMP 的 `commandPath`。没有修改 Codex、Antigravity 或 Gamma 服务，也没有复制 OAuth 凭据。

五个账户的 ACP 握手和 Gamma 服务声明均验证通过。部署时均未找到其 OMP 的 Gamma OAuth 授权：每位用户须用自己的账户在终端运行 `omp`，执行 `/mcp reauth gamma_write`，在浏览器审核需要的工作区；之后重新开启 T3 OMP 会话。授权不是系统级设置，不能由 `dell` 的授权代替。

## 回滚

回滚：把同一设置的 `commandPath` 改回 `/usr/local/bin/omp`，再启动新的 OMP 会话；如需立即撤回已有连接，在 OMP 中结束相关会话，必要时在 Gamma 的 Settings → AI → Integrations 撤销该授权。

其他账户原 `settings.json` 的副本在各自 `~/.local/share/Trash/files/omp-gamma-acp.*/`。只需要撤销 T3 接入时，改回启动入口即可，不必覆盖之后的其他设置。若使用者不再需要独立 OMP 的 Gamma，也可在 OMP 终端移除该服务配置；跨账户回滚须管理员权限。
