# @ai-workspace-lab/dsh-subagent-antigravity

[English](./README.md) | [简体中文](./README.zh.md)

Runs one-shot Google Antigravity CLI tasks as a DSH subagent with controlled permissions and credential-scrubbed subprocesses.

![XWorkmate v1.2.7](https://img.shields.io/badge/XWorkmate-v1.2.7-1455aa) ![DSH 0.4.0-rc.1](https://img.shields.io/badge/DSH-0.4.0--rc.1-1455aa) ![Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-087554) ![MITNC-1.0](https://img.shields.io/badge/Addendum-MITNC--1.0-875312) ![No-Anthropic](https://img.shields.io/badge/No--Anthropic-087554) ![Desktop / Cloud-Web](https://img.shields.io/badge/Desktop-Cloud--Web-485569)

## Showcase

![Antigravity subagent and invocation tool](./docs/screenshots/overview.png)

XWorkmate.app runtime · Desktop · isolated demo profile

## Features

- Uses the installed Google Antigravity CLI (`agy`) and its host-managed authentication.
- Configurable permission mode, sandboxing, model, and subprocess lifecycle.
- Child environment is scrubbed before configured values are applied; keep credentials in the host credential store or environment.

## Installation

```sh
dsh plugin add @ai-workspace-lab/dsh-subagent-antigravity
```

In DSH Market (`dshmarket`), search for `@ai-workspace-lab/dsh-subagent-antigravity`, review the publisher and compatibility details, then choose **Install** and enable it in the active profile.

Minimal `cordis.patch.yml` example:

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

Keep credentials in the DSH credential service or the host environment. Do not commit secret values.

## Compatibility

| Component | Target |
| --- | --- |
| DSH | 0.4.0-rc.1 |
| XWorkmate | v1.2.7 |
| Node.js | ≥22 |
| Desktop | Local DSH host with `agy` installed and authenticated. |
| Cloud-Web | Requires a DSH host with `agy` installed and authenticated; live Cloud-Web validation pending. |

## License & Compliance

The package's original works are licensed under Apache-2.0 with the supplemental `LicenseRef-MITNC-1.0` terms. The addendum is source-available and restricts use involving Claude; it is not OSI-approved open-source software. Preserve third-party notices and their separate terms. This project has no Anthropic SDK or required Anthropic model dependency.

## About XWorkmate


Powered by [XWork Technologies 官网](https://xworktech.com/)

[XWorkmate](https://xworktech.com/products/xworkmate/) is the DeepSeek Harness distribution. This plugin targets **XWorkmate v1.2.7 · DSH 0.4.0-rc.1 · Apache-2.0 + MITNC-1.0 · No-Anthropic · Desktop / Cloud-Web**.
