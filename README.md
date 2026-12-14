# CodexTools · 正式安装版

## 下载与更新

<!-- toolbox:host -->
Windows 10/11 用户请下载 **[CodexTools 0.32.33 安装包](https://github.com/Doorham/CodexPlugins/releases/latest)**，运行 `CodexTools-Setup-0.32.33.exe`。界面需要 Microsoft Edge WebView2 Runtime。校验值见 [SHA256SUMS.txt](SHA256SUMS.txt)。

本版将顶部的 Skill 页移到独立插件。使用 0.32.31 或 0.32.32 的用户可运行本版 Setup 退役旧页面。
<!-- /toolbox:host -->

<!-- toolbox:plugins -->
打开「插件中心」安装新插件，已安装的从「本机 → 更新插件」升级。**Skill 中心 1.0.0 和 UpdreamBridge 1.5.3 最低需要工具箱 0.32.30**。已满足要求时可单独更新插件，保留原有设置和任务记录。

安装 Skill 中心后从「本机」打开。首版提供「魔兽世界奥山协助」，沿用已安装的 Skill。安装该 Skill 需要 Codex、Git for Windows 和 GitHub 网络。

[公共插件目录](https://github.com/Doorham/CodexTools-Plugins) · [UDB 1.5.3 独立下载与更新说明](https://github.com/Doorham/CodexTools-Plugins/releases/tag/updream-bridge-v1.5.3)
<!-- /toolbox:plugins -->

GitHub 自动生成的 Source code 是发布说明快照。安装时只需下载 Setup，无需自行配置 Python 或编译源码。

[工具箱更新说明](RELEASE-NOTES.md)

## 主要能力

插件中心按需安装和更新，包含语音监听、完成提示音、环境检测、图片／视频创作等工具。按系列名选择时，香蕉用绘梦 2.1，GPT 生图用画境 2.6，Seedream 用 5.5，香蕉 Pro 单独选择。UpdreamBridge 支持画境 2.6 专业版和极速版、Seedream 5.5、绘梦 2.1、香蕉 Pro 等生图模型，也支持 Seedance 2.5、Seedance 2.0 和 Wan 3.0 的视频生成与编辑。第三方生成服务按其自身账号、额度与计费规则使用。

程序、插件和个人状态保存在本机 `%LOCALAPPDATA%\CodexTools`，插件更新不要求重新登录；本仓库和安装包不包含个人登录数据。

## 旧散装版

此仓库现用入口已转为正式安装版分发。旧散装源码及启动方法保存在[历史分支](https://github.com/Doorham/CodexPlugins/tree/legacy/scattered-toolbox)，旧提交和版本标签保留。

GitHub的“Download ZIP / Source code”是发布说明，不是安装包；请下载Release里的Setup。散装版用户先退出旧程序，再安装正式版；旧目录和其中的私人状态不会被安装器删除或自动迁移。

维护：Althy、DRHW、Codex；保留Doorham及历史贡献者署名。自有项目许可见[LICENSE](LICENSE)。
