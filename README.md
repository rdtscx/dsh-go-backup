# DSH Go（镜像备份）

DSH Go 是 DeepSeek Harness 的第三方手机客户端：内置 Linux 环境，免 Root、免 Termux，可在手机本机运行 DSH，也可通过 SSH 或 DSHarness Remote 遥控电脑上的 DSH。聊天、工具、插件、手机操控与对话回放集中在一个 App 内。

本仓库是 [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) 的个人镜像备份：

- **源码**：每天由 [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml) 从上游同步，只增不删，上游删除的文件在本仓库继续保留。
- **安装包**：上游每个 Release 的全部可下载文件（APK、桌面安装包、iOS / HarmonyOS 包、校验清单等）都镜像到本仓库对应 Release，只增不删；页面只展示可安装包，下载直链全部指向本仓库。
- **下载站**：根目录 `index.html` 从本仓库的 `releases.json` 读取版本信息，所有下载直链指向本仓库，**即使上游仓库被删除，这里的下载链接依然有效**。

## 访问

- 下载站：<https://rdtscx.github.io/dsh-go-backup/>
- 镜像仓库：<https://github.com/rdtscx/dsh-go-backup>
- 上游仓库：<https://github.com/ccch1mneyyy/dsh-Go>

## 手动同步

可在 Actions 页面用 `workflow_dispatch` 立即触发一次镜像；定时任务每天 08:00 / 20:00（北京时间）自动执行。

## 许可

跟随上游项目的许可声明：代码采用 AGPL-3.0（SDK 与示例为 MIT），详见上游仓库的 `LICENSE`。

> 本仓库为社区非官方备份，与 DeepSeek 官方无隶属关系。
