# dsh-plugin-lark-cli

**中文** | [English](#english)

为 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）接入飞书 / Lark：基于官方 [`lark-cli`](https://github.com/larksuite/cli)，在插件页面一键安装、绑定并保持 `lark-cli` 为最新版本，让助手可以直接使用 `lark-*` 系列技能。

本仓库包含两个 npm 包：

| 目录 | npm 包 | 说明 |
|---|---|---|
| [`dsh-plugin-lark-cli`](dsh-plugin-lark-cli) | `dsh-plugin-lark-cli` | 需要安装到 DSH 的插件包，请先阅读其 README。 |
| [`dsh-plugin-lark-cli-core`](dsh-plugin-lark-cli-core) | `dsh-plugin-lark-cli-core` | 核心代码：宿主 API 与插件页面面板，由插件包自动引入。 |

## 安装

插件已发布到 npm，但**不要**直接用 `npm install`：DeepSeek Harness 的标准方式是 `dsh plugin` 命令，它会把参数原样转给 pnpm，并在指定 profile 的目录里执行。核心包 `dsh-plugin-lark-cli-core` 会作为依赖自动引入。

```sh
dsh plugin --profile <name> add dsh-plugin-lark-cli
```

`<name>` 是要安装到的 profile，例如 `web`、`tui`（`<name>` 对应 `$DSH_HOME/profiles` 下的目录，首次使用会自动初始化）。比如装到 `web`：

```sh
dsh plugin --profile web add dsh-plugin-lark-cli
```

升级与卸载同样走 `dsh plugin`：

```sh
dsh plugin --profile <name> update dsh-plugin-lark-cli
dsh plugin --profile <name> remove dsh-plugin-lark-cli
```

安装后重启应用/服务一次，在 **Plugins → Installed → dsh-plugin-lark-cli** 中即可看到飞书面板。需要 DSH 版本满足 `>=0.2.2-rc.1 <0.4.0`，不满足时安装会被拒绝。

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

## Install

The plugin is published on npm, but do **not** run a plain `npm install`: the standard DeepSeek Harness way is the `dsh plugin` command, which forwards its arguments verbatim to pnpm inside the chosen profile's directory. The core package `dsh-plugin-lark-cli-core` is pulled in as a dependency.

```sh
dsh plugin --profile <name> add dsh-plugin-lark-cli
```

`<name>` is the profile to install into, e.g. `web` or `tui` (a directory under `$DSH_HOME/profiles`, initialized on first use). For example, into `web`:

```sh
dsh plugin --profile web add dsh-plugin-lark-cli
```

Upgrade and uninstall go through `dsh plugin` as well:

```sh
dsh plugin --profile <name> update dsh-plugin-lark-cli
dsh plugin --profile <name> remove dsh-plugin-lark-cli
```

Restart the app/server once, then open **Plugins → Installed → dsh-plugin-lark-cli** for the Feishu panel. Requires DSH `>=0.2.2-rc.1 <0.4.0`; other versions are refused at install time.

## Develop

```sh
npm install
npm test                                   # unit tests (no DSH checkout needed)
DSH_ROOT=/path/to/dsh npm run build        # needs a DSH checkout with dependencies installed
DSH_ROOT=/path/to/dsh npm run typecheck
```

## License

MIT, see each package's `LICENSE`.
