# 智能布光控制台 2 · Android

[下载独立安装版 v2.4.0](./releases/LightingConsole-2.4.0.apk?raw=true)，适用于 Android 8.0 起。与根目录的旧版可以共存。旧版若有自定义预设，先导出 JSON，再导入新版。

新版自带离线界面、作者页与灯具参数。应用内进入 **关于 → 更新设置**，只在手机输入一个限定本仓库、**Contents: Read-only** 的 [GitHub fine-grained token](https://github.com/settings/personal-access-tokens/new)。凭据存于 Android Keystore 加密的本地设置，不在源码或 APK 中。以后联网时从本目录获取更新；用户确认下载及安卓系统安装。版本与 SHA-256 见 [更新清单](./release.json)。

此目录不改变仓库权限或旧 APK。未来更新需沿用此独立包名与此新版的签名。
