# Toasty Releases

Toasty Pro 1.0.1 官方下载与安装说明（Windows 10/11 x64）。

Official downloads and install notes for Toasty Pro 1.0.1 (Windows 10/11 x64).

## 下载 / Download

- 版本 / Version: **v1.0.1**
- 文件 / File: `toasty-pro-1.0.1-win-x64.zip`
- 大小 / Size: 9,681,558 字节 (9.68 MB)
- SHA256: `5ae6f293a3df01f39a00df2b24b2c521f391cdb6dc10df7fc342d495be048e27`
- 下载地址 / URL: https://github.com/kntism/toasty-releases/releases/download/v1.0.1/toasty-pro-1.0.1-win-x64.zip
- 购买页 / Purchase page: https://luling.xyz/toasty/
- 联系邮箱 / Contact: rtyu@duck.com

下载后请校验 SHA256（Windows）：

```powershell
certutil -hashfile toasty-pro-1.0.1-win-x64.zip SHA256
```

与上面的值不一致时请勿安装，并联系 rtyu@duck.com。

## v1.0.1 更新亮点 / What's new

- **English & 简体中文界面**：界面默认跟随 Windows 显示语言自动选择（`zh-*` 显示简体中文，其他语言显示英文），可在「设置…」的 **Language / 语言** 中手动切换 Auto / English / 简体中文。
- **英文默认动作**：英文界面内置 Translate（English / Spanish / French / German / Japanese / Chinese (Simplified)）、Explain、Polish、Summarize；中英文切换后已启用的动作保持有效。
- **VS Code 选区修复**：UIA 返回空选区时继续走剪贴板兜底，修复 VS Code 默认模式下选中文字按热键无反应的问题。
- **底栏更易读**：菜单与结果面板的 footer 支持两行换行，英文的试用剩余天数与请求统计不再被省略号截断。
- 保留 14 天全功能试用、离线 Pro 许可证与免费版三基础动作。

## 安装包内容 / Package contents

- `toasty.exe` — 主程序（Windows x64，24,209,408 字节，SHA256 `ba51d47da142d67ed1e700772a77656a36f06dbf5ccb139c1f508c89cc480dfa`）
- `actions.toml` — 动作与提示词配置，放在 exe 同目录生效
- `LICENSE` — MIT 许可证
- `INSTALL.md` — 安装与使用说明

## 安装步骤摘要 / Install summary

1. 将压缩包解压到任意目录（例如 `%LOCALAPPDATA%\Programs\Toasty`）。
2. 双击 `toasty.exe` 启动。首次启动会打开 5 步引导：查看用法 → 打开 DeepSeek 开放平台创建 API Key → 粘贴 Key（Windows DPAPI 加密保存在本机）→ 测试连接 → 勾选要启用的默认动作。
3. 选中文字后按 `Ctrl+Shift+Space` 弹出 AI 动作菜单；托盘图标右键可打开菜单或「设置…」。
4. 在「设置…」中粘贴许可证保存即可激活 Pro；许可证保存在 `%APPDATA%	oasty\license.key`。

## 产品与购买 / Product & pricing

Toasty Pro 是 Windows 10/11 x64 的划词 AI 动作菜单：在任意应用里选中文字，按 `Ctrl+Shift+Space`，即可翻译、解释、润色、总结，结果流式返回，可复制或替换原文。需自备 DeepSeek API Key（BYOK），API 用量由 DeepSeek 按其定价直接向你收费。

- **14 天全功能免费试用**：首次启动起 14 天全功能试用；到期未激活自动变为免费版，免费版保留 3 个内置基础动作（翻译、解释、总结），无子菜单。
- **Pro 买断**：首发 ¥69（前 50 名）/ 正价 ¥99；海外首发 $14.9 / 正价 $19.9。一次付费，含 1 年更新，不订阅、不自动续费。
- **购买方式**：支付宝收款码或 PayPal（`paypal.me/ll55`），付款后将订单号/付款截图与购买邮箱发至 rtyu@duck.com；24 小时内人工发送授权码与下载链接。
- **退款**：购买后 7 天内无理由退款（见购买页说明）。

## 许可证与授权摘要 / License & terms

- `toasty.exe` 及安装包内软件按 MIT 许可证分发（见包内 `LICENSE`）。
- Toasty Pro 授权码为离线许可证，与购买邮箱绑定、仅限本人使用；换电脑或重装系统请将授权码、购买邮箱和新设备信息发至 rtyu@duck.com 协助解绑并重新激活。
- 当前版本不包含在线激活、设备绑定或自动更新；Pro 授权为一次性买断，含 1 年更新。
- 具体条款以购买页 https://luling.xyz/toasty/ 与邮件确认为准。

## 历史版本 / Previous versions

- v1.0.0 — `toasty-pro-1.0.0-win-x64.zip`（9,654,849 字节，SHA256 `f948d7483d977738d58406c61539846b8e6d4e5b23f3933af9a061f450581014`），原 Release 保留可查：https://github.com/kntism/toasty-releases/releases/tag/v1.0.0

## 已知说明 / Known notes

- 程序**未做代码签名**：首次运行可能出现 SmartScreen「Windows 已保护你的电脑」或「未知发布者」提示，确认来自本页或授权邮件后点「更多信息」→「仍要运行」。我们不会要求你关闭系统防护或杀毒软件。
- 仅支持 Windows 10/11 x64。
- VS Code / 微信等个别应用取词与替换可能需要手动验证；微信场景尚未实测。VS Code 未选中文字时触发热键可能对当前行弹出菜单。
- 管理员权限运行的目标窗口无法取词；免费版「翻译」固定为英语。
- 使用 `/toasty` 页面与官方 Release 的下载地址，并核对 SHA256。
