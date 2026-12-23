# dsh-wsl-dns

> **DSH 0.4.0-alpha.1：** 已适配 DeepSeek Harness `0.4.0-alpha.1`（`engines.dsh: ^0.4.0-alpha.1`）。

## 兼容性

| 项 | 值 |
|----|----|
| **插件** | `dsh-wsl-dns` **0.2.0** |
| **最低 dsh** | ≥ **0.4.0-alpha.1**（Windows 中继 `:3081` 一次性 `?token=`） |
| **最新验证** | 以 [dsh-wsl-kit 兼容性](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) 为准（当前 **`0.4.0-alpha.1`**）— 套件唯一真源 |
| **套件档位** | `llm` / `full`（也可单独装） |
| **云端 Flash** | settings / `llm-deepseek` 使用 **`deepseek-flash`**（V4.1 Flash）；本插件不配置模型 id |
| **Agent Teams** | dsh rc.2 由核心支持（具名子代理 + 共享任务板）；旧实验 profile 已退役。本插件不依赖 |

套件版本地板：[`check-plugin-versions.sh`](https://github.com/173787247/dsh-wsl-kit/blob/master/scripts/check-plugin-versions.sh)。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。

> **套件：** [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)

**`dns_doctor`**：对比 WSL 与 Windows 对 DeepSeek/GitHub/npm 的 DNS，标记不一致并读 `resolv.conf`。

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-dns
npm test
```

MIT

## 在套件里的位置

对比 WSL 的 resolv.conf 和 Windows DNS。不改代理。

```mermaid
flowchart LR
  agent["dsh agent"] --> tool["dns_doctor"] --> dns["WSL DNS 对比 Windows DNS"]
```

整套关系图和版本快照：[dsh-wsl-kit 中文说明](https://github.com/173787247/dsh-wsl-kit/blob/master/README.zh.md)。本插件是 **0.2.0**（full，也在 llm）。不要把那份总表抄进本 README。
