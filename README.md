# Codex Marketplace

这是一个用于分发 Codex 插件的共享 Marketplace。插件目录定义在
`.agents/plugins/marketplace.json`。

## 可用插件

| 插件 | 简介 |
| --- | --- |
| `devopscli` | 面向内网 DevOps 工作流的 Codex 插件。 |

## 安装

添加 Marketplace：

```bash
codex plugin marketplace add 592146505/codex-marketplace
```

安装插件：

```bash
codex plugin add devopscli@codex-marketplace
```

确认安装状态：

```bash
codex plugin list
```

## 更新

Marketplace 或插件发布新版本后，重新执行安装命令即可下载最新版本：

```bash
codex plugin add devopscli@codex-marketplace
```

新安装或更新的插件建议在新的 Codex 任务中使用，以确保技能和工具定义被重新加载。
