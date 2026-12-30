# ChatGPT Pro 与 Google AI Pro 赠金助手

两款独立的中文 Codex Skill。只安装需要的那款即可。默认只读，安装不会领取赠金或开通付费服务。

| 会员 | 完整周期参考额度 | 到账位置 |
|---|---|---|
| [ChatGPT Pro 100](skills/pro-api-credits/SKILL.md) | US$100，首期按剩余账期折算 | OpenAI API 组织的 Credit grants |
| [Google AI Pro](skills/google-ai-pro-credits/SKILL.md) | 每月 US$10 | Google Cloud 结算账户的 Credits |

## Google AI Pro 使用指南

先用同一 Google 账号登录 [Google One](https://one.google.com/)、[开发者权益页](https://me.developers.google.com/benefits) 和 [Cloud Billing](https://console.cloud.google.com/billing)。在 Codex 粘贴以下安装指令。

~~~text
$skill-installer 请从 https://github.com/CyberAhai/codex-pro-api-credits/tree/main/skills/google-ai-pro-credits 安装 google-ai-pro-credits。只安装，不操作账单。
~~~

重启 Codex 后任选一条运行。

~~~text
$google-ai-pro-credits 只读核对本月 Google AI Pro 赠金，确认到账和 Gemini API 抵扣条件。
~~~

~~~text
$google-ai-pro-credits 帮我领取本期 Google Cloud 开发者赠金。先展示金额和结算账户，等我确认再提交。不要开启自动应用。需要预付或绑卡时停下。
~~~

**怎么看结果？** 权益页有卡片表示可查权益。结算账户中匹配到本期发放明细才能确认到账。若已到账但 Gemini API 无法抵扣，检查项目是否使用同一个结算账户，以及 Prepay 余额是否有效。不要为测试而充值。月度周期按首次激活开发者权益的日期计算。详见 [Google 官方说明](https://developers.google.com/profile/help/benefits)。

## ChatGPT Pro 使用指南

付费订阅需有效且满 7 天。试用和赠送订阅不适用。两端邮箱要一致，领取人须拥有订阅和接收赠金的 API 组织。

用 Codex 查看 ChatGPT Pro 会员的 API 赠金、确认首次关联，并在每次续费后核对本期实际发放记录。中文操作，支持多账号分开核验。社区项目，与 OpenAI 无隶属关系。

**符合条件的 Pro 100 用户每月可获 US$100 API 额度。** 首期可能按剩余天数折算。权益持续有效且订阅符合条件时，OpenAI 在续费后自动发放，未用额度到期失效。其他档位、地区及账号以 [官方说明](https://developers.openai.com/api/docs/guides/chatgpt-api-credits) 和实际页面为准。赠金不能提现，也不会增加 Codex 订阅用量。

## 1　安装

准备支持网页操作的 Codex 和浏览器。在 Codex 新会话里粘贴下面一行。

~~~text
$skill-installer 请从 https://github.com/CyberAhai/codex-pro-api-credits/tree/main/skills/pro-api-credits 安装 pro-api-credits。安装后只检查能否识别技能，不操作账单。
~~~

也可以手动安装。先运行以下命令，再将下载目录内的 [skills/pro-api-credits](skills/pro-api-credits) 整个文件夹复制到用户主目录下的 .agents/skills/ 中。若同名目录已存在，先核对版本，避免覆盖自定义内容。

~~~sh
git clone https://github.com/CyberAhai/codex-pro-api-credits.git
~~~

安装后应能看到 ~/.agents/skills/pro-api-credits/SKILL.md（手动安装路径）。重新打开 Codex，在新会话输入 $pro-api-credits 检查能否选中。无需提供 API Key。

## 2　首次领取

在同一浏览器配置中，用同一账号登录 [ChatGPT](https://chatgpt.com/settings/billing) 和 [API 平台](https://platform.openai.com/settings/organization/billing/overview)。多个账号建议分开使用浏览器配置。复制以下指令。

~~~text
$pro-api-credits 检查当前 Pro 会员的赠金资格。如果没有激活，帮我首次领取。先列出目标组织、预计金额和限制，等我确认再绑定。已激活则直接核验到账。
~~~

核对组织是否属于自己。若现有工作流依赖该组织的 API Key 使用 Codex，请先阅读领取页限制，这项赠金不支持通过 API Key 使用 Codex。通过 ChatGPT 订阅登录 Codex 的用量独立计算。不要为排查问题随意解绑。

确认后查看 [Credit grants](https://platform.openai.com/settings/organization/billing/credit-grants)。例如某笔当期赠金发放 100 美元、剩余 82 美元，代表本期已用 18 美元。只有总余额或“已连接”提示时，仍需核对当期明细。

## 3　每月自动核验

额度由 OpenAI 自动发放。安装 Skill 本身不会创建后台任务。只想领取的用户可跳过这一步。

在支持定时任务且能访问本机登录会话的 Codex 环境中，新建自动化，选择每月续费日的次日上午运行。例如每月 10 日续费就选 11 日 09:00，按自己的时区设置。月底续费可选次月 1 日或 2 日。粘贴以下任务内容，保存后先手动运行一次。

~~~text
$pro-api-credits 执行月度只读核验。比对 ChatGPT 当前账期与已关联组织的 Credit grants，报告本期应发、实发、剩余、到期日及异常。无法确认身份或访问浏览器时提示我手动核验。禁止绑定、重新领取、付款或修改设置。
~~~

若定时任务无法访问本地浏览器，改为每月提醒自己在有登录会话的 Codex 中运行同一条指令。不要把密码、Token 或 Cookie 放进定时任务或 GitHub Actions。

## 4　遇到问题怎么办

| 现象 | 处理 |
|---|---|
| 有 Pro 却没有入口 | 核对登录账号、套餐资格、订阅状态和组织所有者权限，再看 API 平台账单。 |
| 首月不足 100 美元 | 对照确认页的折算金额和本期到期日。 |
| 同名 Personal 有多个 | 从 ChatGPT 已连接的组织链接进入，无法区分时暂停。 |
| 已连接但只看到上月记录 | 检查是否已续费，稍后刷新。仍缺失可联系 [官方支持](https://help.openai.com/)。 |
| 免费额度用完 | 可能继续消耗付费余额，检查已有计费设置。技能不会发起付费测试。 |

[查看完整技能指令](skills/pro-api-credits/SKILL.md) · [核实官方政策](https://developers.openai.com/api/docs/guides/chatgpt-api-credits)
