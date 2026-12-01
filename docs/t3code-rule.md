# T3 Code 远程规则集

用于优化移动端（Egern）与桌面端通过 T3 Connect 访问时的链路延迟，配合桌面端锚定香港 Cloudflare 边缘机房使用。

## 规则文件

- 仓库路径：`rules/t3code.yaml`
- 远程导入 URL：`https://raw.githubusercontent.com/oulkurt/Egern4self/refs/heads/main/rules/t3code.yaml`

## 覆盖域名

- `t3coderelay.com`：T3 Connect 中继主数据通道（`*.t3coderelay.com`）
- `t3.codes`：T3 Code 认证与信令服务（`relay.t3.codes`、`clerk.t3.codes`、`app.t3.codes` 等）
- `argotunnel.com`：Cloudflare Tunnel 边缘隧道域名

## Egern 导入方式

1. 在 Egern 规则列表顶部新增一条 **`rule_set`（规则集）** 规则。
2. 填入上方远程 URL。
3. 策略指向**香港低延迟节点 / 香港自动优选组**（建议测速地址使用 `https://cp.cloudflare.com/generate_204`）。
