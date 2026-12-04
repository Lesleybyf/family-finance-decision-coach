# 家庭财务决策教练 V2.0

输入「[引导] 我想判断是否提前还贷。先让我自己想，每次最多问我两个关键问题。」也可以直接描述真实事务，或要求一个虚构练习。启用后可以从空白对话开始。案例、模板和方法随包提供，具体的合同和官方规则在真实决策时核验。

## 30 秒试用

> [引导] 给我一道虚构的家庭财务决策题。每次只问我一个关键问题，等我做出判断再反馈。

也可以从真实问题开始，只提供会影响判断的匿名金额或区间。不要上传家庭账本、账户资料、证件或保单原件。

## 按平台使用

| 平台 | 用法 |
|---|---|
| Codex 桌面、CLI、IDE 扩展 | 解压后，把完整的 `family-finance-decision-coach` 文件夹复制到目标项目的 `.agents/skills/`，或者用户目录下的 `~/.agents/skills/`。从目标项目进入 Codex，在技能列表选中，或在支持技能输入的位置键入 `$family-finance-decision-coach`。若未显示，重开 Codex 检查。若已有同名 Skill，优先保留原件，用隔离项目或界面识别到的具体副本试用。 |
| ChatGPT 或 ChatGPT Work 的工作区 Skills | 若账户和工作区有上传功能，进入侧栏「Plugins → Skills → Add → Upload from your computer」，选择本 ZIP，按界面完成扫描及安装。随后用 `@` 选择已安装的技能。资格、上传权限和扫描结果以当前界面为准，须在目标工作区实测。 |
| 没有 Skills 入口的普通聊天 | 将 [SKILL.md](SKILL.md) 的正文粘贴进去，再附上你的问题即可手动启用。若想使用包内算例或模板，按需粘贴对应文件或上传该文件。新对话需要重新提供指令。这一方式通过聊天上下文加载。 |
| OpenAI Responses API | ZIP 按官方 Skills 指南的单顶层目录布局制作。有现成 API 集成的使用者，可按指南创建 Skill 并在托管 Shell 环境引用版本。API 的上传、版本和测试独立于工作区安装。 |

官方说明（核对于 2026-12-02）。[Codex 与 Work 技能指南](https://learn.chatgpt.com/docs/build-skills)、[ChatGPT 工作区 Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)、[ZIP 分享说明](https://help.openai.com/en/articles/20001518-using-the-data-plugin-in-chatgpt-work-and-codex)、[OpenAI Responses API Skills](https://developers.openai.com/api/docs/guides/tools-skills)、[Agent Skills 文件规范](https://agentskills.io/specification)

## 接入自己的项目

在对话中明确需要参考的项目范围。例如「只查看和这笔支出相关的最新已确认约束，冲突处请列出来」。Skill 按事务和证据检索。项目里的个人记录留在原处，可以由用户另行保存决策和复盘。分享时使用随附 ZIP，或从这套通用文件重新打包。

## 小步维护

[SKILL.md](SKILL.md) 只维护行为和调用规则，方法及依据维护在 `references/`，记录格式维护在 `templates/`。遇到可重复的问题，更新最相关的一处，记录改动缘由和适用条件，再用空白对话与虚构项目各试一次。版本号位于 SKILL.md 页首的 `metadata.version`。复制自己的工作记录到私人位置后再填写。

## 来源与使用边界

包内决策流程、原创虚构案例及模板供学习与讨论。第三方书籍、课程及手册仅列为思想来源，未随仓库分发，其原作不属于本项目的授权范围。示例不构成投资、税务、保险或法律建议。

本仓库原创内容采用 [MIT 许可证](LICENSE)。
