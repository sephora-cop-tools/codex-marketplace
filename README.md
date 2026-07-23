# Codex Marketplace

这是一个用于分发 Codex 插件的共享 Marketplace。插件目录定义在
`.agents/plugins/marketplace.json`。

## 可用插件

### devopscli

面向内网研发和运维排查的 Codex 插件，提供以下能力：

- 查询云效工作项和 Thoughts 文档；
- 查询 ARMS 链路、Kibana 日志、Redis、Archery SQL 和 XXL-JOB 配置；
- 通过 Service Registry 解析服务与环境资源；
- 维护本地 Registry 和 Facts，沉淀可复用的业务事实与证据。

常规远端命令以只读操作为主，本地配置、Registry 和 Facts 会写入本机文件。`raw` 是直接调用
云效 OpenAPI 的高级入口，不承诺远端只读，使用前应确认目标 API 的行为。

插件源码：[dsc6636926/eliops](https://github.com/dsc6636926/eliops/tree/codex/devopscli-portable)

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
