# MyGoQD

WorkBuddy「Buddy 加油站」每日 100 积分的本地签到小工具：一个单文件绿色 exe，不需要安装，不需要管理员权限，不依赖 WorkBuddy 客户端常驻运行。

> 本仓库只发布可执行文件与本说明，不包含源代码。

## 下载

- 到 [Releases](https://github.com/XXAnShang/wbexe/releases) 页面下载最新版 `MyGoQD.exe`（发布在 Release 附件里，下载次数会显示在每个附件下方）。
- 校验（SHA-256）：`ead4127d7c4d46aec7e0019805f1f21fd857decd4c5a8870ec7ad8d54fb953f6`
- 固定直链（始终指向最新版）：`https://github.com/XXAnShang/wbexe/releases/latest/download/MyGoQD.exe`

[![最新版本](https://img.shields.io/github/v/release/XXAnShang/wbexe?label=release)](https://github.com/XXAnShang/wbexe/releases/latest)

## 功能

- **每日自动签到**：每天 00:00–07:00 随机挑一个时间，所有账号一起签到；失败自动补签（次数可设）；错过（关机/睡眠）开机后补当天；也可以随时手动「立即签到」。
- **登录不过期**：登录 TOKEN 到期前 7 天自动续期，直到成功；卡片直接显示每个账号的「登录 TOKEN 有效期至」，最快到期的账号积分和日期标红。
- **多账号管理**：支持手机号 + 验证码登录多个 WorkBuddy 账号（不装客户端也能登录）；每张卡片显示积分、最近到期时间、连签天数和今日状态。
- **多账号一键切换**：把自己账号的登录态写入 WorkBuddy 客户端并重启客户端，无需扫码；「最近」「分组」跟着切到对应账号。
- **本地安全**：token 与 refresh token 用 Windows DPAPI 加密保存在 `%APPDATA%\MyGoQD\config.json`；除「切换到客户端」外，全程不需要读取或启动 WorkBuddy。

## 使用方法

1. 从 [Releases](https://github.com/XXAnShang/wbexe/releases) 下载 `MyGoQD.exe`，放到任意文件夹双击运行（Windows 10/11）。
2. 点「登录新账号」，填手机号和验证码完成登录，账号会出现在列表里。
3. 点「立即签到」可马上领取当天积分；设置里保持「每天自动签到」和「自动刷新登录 TOKEN」开启即可。
4. 需要把某个账号登进 WorkBuddy 客户端时，点卡片右侧的切换图标，确认后客户端会自动关闭并重新打开。
5. 右上角 × 收起到托盘；退出、立即签到、刷新 TOKEN 等在托盘右键菜单里。全局快捷键 `Alt+Shift+S` 立即签到。

## 演示说明

当前发布的演示版把教程录制用的两个账号昵称固定显示为「账号AAAA」「账号BBBB」，积分、日期、连签等数据正常显示；其他账号按自己的昵称显示，功能不受影响。

## 数据存放

所有数据都在 `%APPDATA%\MyGoQD\` 下，删除该目录即可完全卸载（不会影响 WorkBuddy 客户端里的登录）。

## 免责声明

仅供个人学习与自用，请遵守 WorkBuddy 用户协议；使用产生的一切后果由使用者自行承担。
