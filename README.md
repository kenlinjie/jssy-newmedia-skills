# 省域新媒体技能包

本项目包含 **8 个通用技能**，覆盖公众号、文案修改、竞品直播监测、业务台账同步、差旅报销、资料查找和钉钉协作。

## 固定下载入口

[国内镜像下载 · 主分支](https://gitee.com/Ken-Lin-Jie/jssy-newmedia-skills/repository/archive/main.zip)

这个地址始终指向主分支，后续更新沿用同一入口。解压完整项目后按下方说明使用。镜像与 GitHub 仓库保持同步，可用性取决于 Gitee 平台。

备用入口：[GitHub 原始下载](https://github.com/kenlinjie/jssy-newmedia-skills/archive/refs/heads/main.zip)；[项目仓库](https://github.com/kenlinjie/jssy-newmedia-skills)。

## 怎么使用

把项目目录交给已有的 WorkBuddy、Claude Code、Codex 或其他可读技能的 agent：

> 请先读 AGENTS.md，按省域新媒体工作入口帮我完成这项任务：……

已有明确技能时，直接读取 `skills/技能名/SKILL.md`。安装与首次使用步骤见 [同事上手](docs/同事上手.md)。

## 按工作找技能

| 场景 | 技能 |
| --- | --- |
| 省域新媒体综合工作入口 | [province-new-media](skills/province-new-media/SKILL.md) |
| 公众号写稿与排版 | [gzh-design](skills/gzh-design/SKILL.md) |
| 检查同行直播监测 | [douyin-live-competitor-monitor](skills/douyin-live-competitor-monitor/SKILL.md) |
| 业务台账同步 | [ledger-sync-sop](skills/ledger-sync-sop/SKILL.md) |
| ego Lite 差旅报销 | [egolite-travel-reimbursement](skills/egolite-travel-reimbursement/SKILL.md) |
| 文案修改与去AI腔 | [write](skills/write/SKILL.md) |
| 查找与保存资料 | [查找出处](skills/agent-reach/SKILL.md) · [保存网页正文](skills/defuddle/SKILL.md) |
| 钉钉消息、文档、AI 表格、日历等 | [钉钉 CLI 官方站](https://open.dingtalk.com/dingtalk-cli)（外部工具） |

## 安装与打包

需要 Python 3.9+。安装器只复制随附技能，不安装软件、不登录账号，已有同名技能会保留。钉钉相关直接使用[官方 CLI 站点](https://open.dingtalk.com/dingtalk-cli)提供的安装、授权与官方技能；本项目不再随附钉钉产品技能副本。浏览器从 [ego Lite 官网](https://www.egolite.ai/download)按当前说明安装，操作前读取 `ego-browser skill`。

```bash
python3 scripts/skillpack.py list --profile core
python3 scripts/skillpack.py check
python3 scripts/privacy_check.py
python3 scripts/skillpack.py install --target workbuddy --profile core
python3 scripts/skillpack.py install --target workbuddy --profile core --apply
python3 scripts/skillpack.py package
```

`core` 是 3 个常用技能，`team` 是全部 8 个随附技能。`--target` 可选 `agents`、`codex`、`claude`、`workbuddy`；`--skill` 可指定单个技能，所需技能依赖会一并选择。安装后新开或重载 agent 会话。

日常下载直接使用上面的固定入口，无需等待单独的安装包。需要自行分发时可运行打包命令，生成的文件保存在本地 `dist/`，不会自动上传。

## 差旅报销怎么用

老师可以直接说：

> 用 egolite-travel-reimbursement 帮我填这次差旅单，先带我登录，不确定的地方用大白话问我，先存草稿不要提交。

老师准备本次发票和实际行程。agent 先读老师自己审批通过的旧单，连审批记录里的驳回意见和附件清单一起学，再出一张填法卡：每项写旧单怎么填、这次填什么、依据是什么，和发票清单、上传确认合成一次问老师，确认后一口气填完。登录由本人在官方页面扫码，填好后重新打开核对，默认只存草稿，老师明确说提交才提交。学到的填法存成老师自己的「我的报销填法」，放在项目外，下次直接用。报销被驳回时，说“报销被驳回了帮我改”即可。

## 共享内容与个人状态

业务材料、文风语料和个人配置由各使用者保存在本项目外。模板保持空白，业务目标和账号权限以当次任务为准。项目说明、技能正文、样例和分发包都不引用私人库名或个人设备信息。

打包前检查项目，再检查生成的 ZIP。隐私检查只报告规则与文件位置，不输出命中的敏感内容；发现问题即停止，不覆盖此前成功生成的安装包。

文件完整性检查和试装不代表已经连通办公账号或执行真实业务。软件、模型、登录和组织权限在使用相应技能时核验。

## 来源与维护

公开来源、许可文件、依赖和整合适配见 [catalog.json](catalog.json) 与 [许可说明](THIRD_PARTY.md)。保留各技能必要的公开署名和许可。更新技能后复核正文和资源，再更新哈希并运行检查。

来源核对、更新内容和 2026-12-18 的精简见 [来源更新记录](docs/来源更新记录.md)；未确认公开上游的技能单独标明核对范围。

项目同步到 [GitHub 仓库](https://github.com/kenlinjie/jssy-newmedia-skills) 与 [Gitee 镜像](https://gitee.com/Ken-Lin-Jie/jssy-newmedia-skills)，只维护通用技能、公开参考和空白模板。后续更新先执行检查，再提交并推送 `main` 分支；推送到 `main` 后由 GitHub Actions 自动同步到 Gitee。
