# @ai-workspace-lab/dsh-subagent-antigravity

[English](./README.md) | [简体中文](./README.zh.md)

Runs one-shot Google Antigravity CLI tasks as a DSH subagent with controlled permissions and credential-scrubbed subprocesses.

![XWorkmate v1.2.7](https://img.shields.io/badge/XWorkmate-v1.2.7-1455aa) ![DSH 0.4.0-rc.1](https://img.shields.io/badge/DSH-0.4.0--rc.1-1455aa) ![Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-087554) ![MITNC-1.0](https://img.shields.io/badge/Addendum-MITNC--1.0-875312) ![No-Anthropic](https://img.shields.io/badge/No--Anthropic-087554) ![Desktop / Cloud-Web](https://img.shields.io/badge/Desktop-Cloud--Web-485569)

## 插件展示

![Antigravity 子代理与调用工具](./docs/screenshots/overview.png)

XWorkmate.app 内置运行时 · Desktop · 隔离演示环境

## 插件特性

- Uses the installed Google Antigravity CLI (`agy`) and its host-managed authentication.
- Configurable permission mode, sandboxing, model, and subprocess lifecycle.
- Child environment is scrubbed before configured values are applied; keep credentials in the host credential store or environment.

## 安装与启用

```sh
dsh plugin add @ai-workspace-lab/dsh-subagent-antigravity
```

在 DSH Market（`dshmarket`）搜索 `@ai-workspace-lab/dsh-subagent-antigravity`，核对发布者与兼容性后选择安装，并在当前 profile 中启用。

最小 `cordis.patch.yml` 示例：

```yaml
- insert:
    - id: subagent-antigravity
      name: "@ai-workspace-lab/dsh-subagent-antigravity"
    - id: tool-subagent-antigravity
      name: "@deepseek-ai/dsh-tool-subagent"
      config:
        provider: antigravity
        toolName: subagent_antigravity
        maxDepth: provider-managed
```

凭据请保存在 DSH 凭据服务或主机环境中，不要提交秘密值。

## 兼容性

| 组件 | 支持范围 |
| --- | --- |
| DSH | 0.4.0-rc.1 |
| XWorkmate | v1.2.7 |
| Node.js | ≥22 |
| Desktop | 本地 DSH 主机已安装并完成认证的 `agy`。 |
| Cloud-Web | 需 DSH 主机安装并完成 `agy` 认证；Cloud-Web 实机验证待完成。 |

## 协议与合规

本包原创内容采用 Apache-2.0，并附加 `LicenseRef-MITNC-1.0` 条款。附加条款为 source-available，限制涉及 Claude 的用途，不属于 OSI 认可的开源协议。第三方内容继续适用各自许可并保留原声明。本项目不依赖 Anthropic SDK 或 Anthropic 模型。

## 关于 XWorkmate


Powered by [XWork Technologies 官网](https://xworktech.com/)

[XWorkmate](https://xworktech.com/products/xworkmate/) 是 DeepSeek Harness 发行版。本插件面向 **XWorkmate v1.2.7 · DSH 0.4.0-rc.1 · Apache-2.0 + MITNC-1.0 · No-Anthropic · Desktop / Cloud-Web**。
