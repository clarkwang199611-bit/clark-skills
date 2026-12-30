# Clark Skills · Clark 工作模式

六个中文 Codex 技能，帮助你把一项任务从需求拆解推进到可复查的交付。用 `$clark-mode` 作为入口，也可以单独调用其中一个技能。

[下载 ZIP](https://github.com/clarkwang199611-bit/clark-skills/archive/refs/heads/main.zip) · [浏览技能](./skills) · [Codex 技能文档](https://developers.openai.com/codex/skills/)

## 快速安装

把下面这段话复制给自己的 Codex。

```text
请使用 $skill-installer 从 GitHub 仓库 clarkwang199611-bit/clark-skills 的 main 分支安装以下六个技能。
skills/clark-mode
skills/clark-verify
skills/clark-review
skills/clark-resume
skills/clark-improve
skills/clark-reflect

先检查技能内容。保留已有同名目录，逐项告诉我安装和跳过的结果。
```

也可以手动安装。下载并解压 ZIP，打开其中的 `skills` 文件夹，把六个 `clark-*` 文件夹复制到下列一个位置。

| 使用范围 | 目标目录 |
| --- | --- |
| 仅当前项目 | 项目根目录下的 `.agents/skills/` |
| Windows 当前用户 | `%USERPROFILE%\.agents\skills\` |
| macOS 或 Linux 当前用户 | `~/.agents/skills/` |

以手动安装的入口技能为例，目录结构应为 `.agents/skills/clark-mode/SKILL.md`。如果没有看到新技能，请重启 Codex。

## 第一次试用

在已有项目中发送这条只读请求。

```text
$clark-mode 只读检查当前项目，选出交付前最值得验证的三条用户操作路径。
每条写出起点、操作、预期结果，以及还缺什么证据。不要修改文件。
```

## 选择技能

| 技能 | 适合的任务 | 示例 |
| --- | --- | --- |
| [`$clark-mode`](./skills/clark-mode/SKILL.md) | 多步骤任务 | 规划并完成一次改版，列出交付证据 |
| [`$clark-verify`](./skills/clark-verify/SKILL.md) | 成品验收 | 核对交付包和测试报告是否对应同一版本 |
| [`$clark-review`](./skills/clark-review/SKILL.md) | 影响检查 | 检查全屏切换是否影响返回后的点击位置 |
| [`$clark-resume`](./skills/clark-resume/SKILL.md) | 接续任务 | 核对上次交接和现有文件，从未完成的步骤继续 |
| [`$clark-improve`](./skills/clark-improve/SKILL.md) | 指标优化 | 固定输入，比较三轮优化前后的启动耗时 |
| [`$clark-reflect`](./skills/clark-reflect/SKILL.md) | 纠错复盘 | 找出上次遗漏的失败条件，设计能区分正常和异常的检查 |

## 使用范围

每个技能包含工作指引和界面说明。执行时使用你自己的 Codex 环境、项目资料和权限。具体测试需要项目具备相应的工具与样本。断点恢复依据当前可访问的交接记录和产物，安装技能不会同步他人的会话或账号。

工作流设计参考了 [pstack](https://github.com/cursor/plugins/tree/main/pstack) 的验证与复盘思路。使用这六个技能无需安装 pstack。
