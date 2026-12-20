# AgentOS（Windows 版）

## 个人电脑独立版

基于 [历史提交 4fef671](https://github.com/19507429700/agentos-windows/commit/4fef671c5a6fe88f3dda3e09b92cc19e509dd77f)。支持 Claude 订阅、Claude Code 配兼容 API、CodeBuddy CLI。无需团队网站账号，不连接团队资料库。手机飞书机器人由这台电脑运行，电脑关机或休眠期间无法处理请求。飞书、邮件和模型服务需要联网，使用者自行配置账号、权限和密钥。处理内容可能发送给所选服务商。

请先读 [本机安装教程](docs/deploy-windows.md)。仅适合新安装。已有 AgentOS 的电脑请勿覆盖目录或重复绑定同一个机器人。安装脚本会设置本机后台任务。跳过可选的个人 Git 备份配置即可不启用知识库推送。不要把私人数据提交到模板仓库。

下载源码（需有本仓库读取权限，在个人主目录执行）

    git clone -o upstream https://github.com/19507429700/agentos-local-windows.git AgentOS

已按上面下载后，跳过教程中重复的克隆与重命名操作。以后更新请在 AgentOS 文件夹执行 git pull --ff-only upstream main，再按安装教程更新本机运行环境。若已配置个人备份并出现分支分叉，请先保留本机修改，勿强制覆盖。


个人 AI 助理：在手机飞书里一句话派活；它自动读你的飞书聊天、文档、邮件，每晚写复盘推到手机；出合同、出文件、起草邮件，对外发送前要你点头。方案见 [docs/plan.md](docs/plan.md)。

**怎么装：照着 [docs/deploy-windows.md](docs/deploy-windows.md) 一步步做。**

## 它在 Windows 上怎么跑

- 直接跑在 Windows 上，不用装 Linux。手机上装飞书当遥控器。
- 代码、AI 干活的地方、采集的原文，都在项目文件夹 `C:\Users\你的用户名\AgentOS`；原文 `spaces\me\raw\` 不上传 GitHub。
- 钥匙都在 `C:\Users\你的用户名\.agentos`，权限规则禁止 AI 读它（`.claude\settings.json`）。
- 飞书机器人和定时任务在「任务计划程序」里，名字以 `AgentOS-` 开头；日志在 `.agentos\logs\`。

## 底座三选一

在 `.agentos\agent.env` 里选（详见部署文档第四步）：
- **Claude 订阅**（Claude Code + 一年期令牌，国内要代理）
- **Claude Code + 其他公司的接口**（DeepSeek 等，国内直连）
- **WorkBuddy**（腾讯的 CodeBuddy Code + API 密钥，要先实测）

## 和 Mac 版的区别

- 脚本都是 Python 和 PowerShell（Mac 版是 bash）；定时任务用「任务计划程序」（Mac 是 launchd）。
- 没有单独的 agentos 账号，AI 和你用同一个 Windows 账号，靠权限规则护住钥匙。
- 没有「运行副本」：只有一份代码，知识库直接在这里提交、备份。
- 图片识字、读 PDF 用 Windows 自带的识字功能和 pypdf（Mac 用 Vision、PDFKit）。
- **暂时没有微信聊天采集和公众号抓取。**

## 目录

```
CLAUDE.md             AI 的总规则（用 CodeBuddy 时会自动复制一份 CODEBUDDY.md）
.claude\              AI 的权限 settings.json、技能 skills\
spaces\me\kb\         知识库：profile.md、people\、projects\、daily\、decisions.md
spaces\me\raw\        采集原文，不进 Git
ops\                  飞书机器人、采集、复盘、备份、检索、出文件
ops\windows\          安装脚本 install.ps1、识字脚本 ocr.ps1
```

## 日常

- 填或改钥匙：`py ops\set_key.py <bridge|mail|agent|healthchecks> <名字> [值]`
- 检查底座：`py ops\check_agent.py`
- 重启飞书机器人：`py ops\deploy.py`
- 拉更新：`git pull upstream main`，再 `py ops\deploy.py`
- 手动补写某天的复盘：`py ops\daily_review.py 2026-11-09`
- 手动备份知识库：`py ops\push_kb.py`
- 离线测试：`py -m unittest ops\test_windows.py ops\test_extract_text.py ops\test_d2.py`
