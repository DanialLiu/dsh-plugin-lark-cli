# dsh-plugin-lark-cli

**中文** | [English](#english)

为 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）接入飞书 / Lark：基于官方 [`lark-cli`](https://github.com/larksuite/cli)，在插件页面一键安装、绑定并保持 `lark-cli` 为最新版本，让助手可以直接使用 `lark-*` 系列技能。

本仓库包含两个 npm 包：

| 目录 | npm 包 | 说明 |
|---|---|---|
| [`dsh-plugin-lark-cli`](dsh-plugin-lark-cli) | `dsh-plugin-lark-cli` | 需要安装到 DSH 的插件包，请先阅读其 README。 |
| [`dsh-plugin-lark-cli-core`](dsh-plugin-lark-cli-core) | `dsh-plugin-lark-cli-core` | 核心代码：宿主 API 与插件页面面板，由插件包自动引入。 |

## 开发

```sh
npm install
npm test                                   # 单元测试（无需 DSH 源码）
DSH_ROOT=/path/to/dsh npm run build        # 需要已安装依赖的 DSH 源码目录
DSH_ROOT=/path/to/dsh npm run typecheck
```

## 许可证

MIT，详见各包内的 `LICENSE`。

---

<a id="english"></a>

# dsh-plugin-lark-cli (English)

Feishu / Lark for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH) through the official [`lark-cli`](https://github.com/larksuite/cli): install, bind and keep `lark-cli` up to date from the Plugins page, so the assistant can use the `lark-*` skills.

Two npm packages live here:

| Directory | npm package | What it is |
|---|---|---|
| [`dsh-plugin-lark-cli`](dsh-plugin-lark-cli) | `dsh-plugin-lark-cli` | The DSH bundle to install. Start with its README. |
| [`dsh-plugin-lark-cli-core`](dsh-plugin-lark-cli-core) | `dsh-plugin-lark-cli-core` | The code: host API and the Plugins-page panel. Pulled in by the bundle. |

## Develop

```sh
npm install
npm test                                   # unit tests (no DSH checkout needed)
DSH_ROOT=/path/to/dsh npm run build        # needs a DSH checkout with dependencies installed
DSH_ROOT=/path/to/dsh npm run typecheck
```

## License

MIT, see each package's `LICENSE`.
