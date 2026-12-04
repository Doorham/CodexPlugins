# CodexTools · 正式安装版

Windows 上的 Codex 工具箱。当前版本 **0.32.30**，UpdreamBridge **1.5.2**。

## 下载与更新

**[下载正式安装包](https://github.com/Doorham/CodexPlugins/releases/latest)**

下载 `CodexTools-Setup-0.32.30.exe`，双击安装或更新。工具箱无需自行克隆源码、配置Python环境或编译；使用Windows 10/11，界面需要Microsoft Edge WebView2 Runtime。

普通用户下载并运行 **Setup.exe** 即可安装工具箱，插件由工具箱内的“插件中心”下载安装、解压和更新。

| Release 文件 | 用途 |
| --- | --- |
| `CodexTools-Setup-0.32.30.exe` | 工具箱正式安装／更新程序。 |
| [UpdreamBridge-1.5.2.zip](https://github.com/Doorham/CodexTools-Plugins/releases/download/updream-bridge-v1.5.2/UpdreamBridge-1.5.2.zip) | UDB 最新独立插件包，位于插件库 Release；正常使用插件中心即可。 |
| `SHA256SUMS.txt` | 可选的下载校验信息。 |

GitHub 自动附带的 `Source code (zip / tar.gz)` 是此发布仓库的说明文件快照，不是工具箱安装包，也不是 Setup 必需的配套解压包。

UDB 1.5.2 新增画境 2.6 专业版与极速版。按系列名生图时，香蕉用 2.1、GPT 生图用画境 2.6、Seedream 用 5.5，香蕉 Pro 继续单独选择。已使用工具箱0.32.30或更新版本时，在“本机 → 更新插件”更新UDB即可；未装的从“插件中心”安装。更旧工具箱需先完成此前的一次架构迁移。UDB模型、图片／视频校验和第三方接口归插件，后续同协议业务变更只更新插件。原有登录、配置与任务记录保留。

[工具箱更新说明](RELEASE-NOTES.md) · [UDB 1.5.2 更新说明](https://github.com/Doorham/CodexTools-Plugins/releases/tag/updream-bridge-v1.5.2) · [插件库](https://github.com/Doorham/CodexTools-Plugins)

## 主要能力

插件中心按需安装和更新，包含语音监听、完成提示音、环境检测、图片／视频创作等工具。UpdreamBridge 支持画境 2.6 专业版和极速版、Seedream 5.5、绘梦 2.1、香蕉 Pro 等生图模型，也支持 Seedance 2.5、Seedance 2.0 和 Wan 3.0 的视频生成与编辑。第三方生成服务按其自身账号、额度与计费规则使用。

程序、插件和个人状态保存在本机 `%LOCALAPPDATA%\CodexTools`，插件更新不要求重新登录；本仓库和安装包不包含个人登录数据。

## 旧散装版

此仓库现用入口已转为正式安装版分发。旧散装源码及启动方法保存在[历史分支](https://github.com/Doorham/CodexPlugins/tree/legacy/scattered-toolbox)，旧提交和版本标签保留。

GitHub的“Download ZIP / Source code”是发布说明，不是安装包；请下载Release里的Setup。散装版用户先退出旧程序，再安装正式版；旧目录和其中的私人状态不会被安装器删除或自动迁移。

维护：Althy、DRHW、Codex；保留Doorham及历史贡献者署名。自有项目许可见[LICENSE](LICENSE)。
