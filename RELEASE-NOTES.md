# CodexTools 0.32.33 更新说明

2026-12-07 · Doorham

工具箱将 Skill 页面移入独立的 [Skill 中心](https://github.com/Doorham/CodexTools-Plugins)。在「插件中心」安装后，从「本机」打开。原有奥山 Skill 可继续使用。后续可单独更新插件。

[下载 0.32.33 Setup](https://github.com/Doorham/CodexPlugins/releases/tag/toolbox-v0.32.33) · [校验值](SHA256SUMS.txt)

## 2026-12-07 版本沿革

- [0.32.32](https://github.com/Doorham/CodexPlugins/releases/tag/toolbox-v0.32.32) 修复桌面启动时 Codex 和 Git 的定位。
- [0.32.31](https://github.com/Doorham/CodexPlugins/releases/tag/toolbox-v0.32.31) 首次提供内置 Skill 页面。

<!-- toolbox:plugins -->
打开「插件中心」安装新插件，已安装的从「本机 → 更新插件」升级。**Skill 中心 1.0.0 和 UpdreamBridge 1.5.3 最低需要工具箱 0.32.30**。已满足要求时可单独更新插件，保留原有设置和任务记录。

安装 Skill 中心后从「本机」打开。首版提供「魔兽世界奥山协助」，沿用已安装的 Skill。安装该 Skill 需要 Codex、Git for Windows 和 GitHub 网络。

[公共插件目录](https://github.com/Doorham/CodexTools-Plugins) · [UDB 1.5.3 独立下载与更新说明](https://github.com/Doorham/CodexTools-Plugins/releases/tag/updream-bridge-v1.5.3)
<!-- /toolbox:plugins -->

---

## 历史版本归档

## 0.32.30 历史更新说明

### 2026-12-04 当时的更新方式

首次安装或升级旧工具箱，请下载本页的 CodexTools-Setup-0.32.30.exe。已使用 0.32.30 的用户直接打开「本机 → 更新插件」。新装插件从「插件中心」选择。

本期插件更新：[UpdreamBridge 1.5.3](https://github.com/Doorham/CodexTools-Plugins/releases/tag/updream-bridge-v1.5.3) · [国内网站直连 1.2.23](https://github.com/Doorham/CodexTools-Plugins/releases/tag/cn-proxy-bypass-v1.2.23) · [Codex 环境补全与软件安装检查 1.5.14](https://github.com/Doorham/CodexTools-Plugins/releases/tag/plugins-environment-v1.5.14)。

此工具箱 Release 中的 UpdreamBridge-1.4.0.zip 和校验文件对应 11 月 10 日随附的版本。手动安装最新 UDB 请使用上面的独立插件下载入口。

## 2026-11-10 工具箱 0.32.30 与 UDB 1.4.0 发布记录

Althy、DRHW、Codex；保留既有贡献者署名。

- UDB 业务从工具箱迁出，由插件自带工作程序和运行库执行。首次迁移需上述一次本体更新，不要求用户安装 Python 或 Git。
- 新增绘梦 2.1：最多9张参考图，1K／2K／4K，15种画幅，单次1–4张。
- 提供 Seedance 2.5、Seedance 2.0、Wan 3.0 视频能力，包括各模型支持的多素材参考、首尾帧和视频编辑，Seedance 2.5另支持延长。视频编辑时长由源视频及平台处理决定，不作为可任意指定的长度。
- 保留原有图片功能、界面、图标、本机登录和任务恢复，生成失败不自动换模型或重复提交。

## 验证范围

已通过图片／视频／回传检查、独立工作程序检查及本机正常安装。固定同一个工具箱EXE，只换两个不同版本的隔离插件程序，新模型、新校验规则及新动作均生效。正式Agent入口已验证18个图片模型、3个视频模型和绘梦2.1参数预检。本次未提交付费生图，不将预检当作真实绘梦2.1成图验收。

## 下载与历史

[正式软件入口](https://github.com/Doorham/CodexPlugins/releases/latest) · [插件更新库](https://github.com/Doorham/CodexTools-Plugins)

旧散装工具箱源码保存在[历史分支](https://github.com/Doorham/CodexPlugins/tree/legacy/scattered-toolbox)，不再作为当前安装方法。旧用户先退出散装程序，再安装正式版；安装器不会删除旧源码目录或擅自迁移其中的私人状态。
