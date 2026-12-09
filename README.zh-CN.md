# 多渠道媒体协同分发

<!-- product-guide:20261209:start -->

## 如何选择此工作流

### `multi-channel-media-distribution`

面向活动编辑：比各平台复制同文多按已确认简报形成分渠道候选、审核队列及真实发布状态。

**案例结果及限制.** 脱敏户外配件历史案例：约 18 秒候选素材与分渠道改编；仅三渠道有历史账号核验，不证明七渠道全部发布。账号动作仍受平台授权约束。

[正式 Skill 入口](https://github.com/PDBen-Auto/multi-channel-media-distribution-skill/blob/main/SKILL.md) · [英文案例](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/en.html) · [中文案例](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/zh-CN.html)

<!-- product-guide:20261209:end -->


[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

按用户明确指定的语言输出，否则跟随请求语言。保留命令、技能 ID、JSON 键、枚举值、单位和来源原文；翻译与原文分开，不通过语言推定国家、币种或司法辖区。先读取完整规范中与任务相关的详细引用，执行原有校验和授权要求。

## 安装与使用

下载或克隆仓库，将下列技能目录连同其 references、scripts、assets 等现有依赖一起放入宿主的技能目录。保留目录名和 SKILL.md；仅更换说明语言无需重复安装。安装命令供用户自行选择，不表示已安装或启用。

```sh
git clone https://github.com/PDBen-Auto/multi-channel-media-distribution-skill.git
```

## 多渠道媒体协同分发

`multi-channel-media-distribution`

从一个已核验简报生成 Facebook、Reddit、TikTok、YouTube、X、Instagram、LinkedIn 内容，遵从用户选择的子集。

技能目录: `.`

**实现依据与依赖**

Agent、证据、获准素材和输出权限；本地工具需Python3.10+，新媒体/技术检查按需使用生成工具与FFmpeg；在线阶段须核实账号、浏览器/API、当前规则和明确权限。

**输入**

含人群、目标、语言、CTA、渠道顺序的简报；有权使用的素材；逐渠道编辑/提交授权；目的地、可见性、规则与旧台账。默认无外部写入。

**输出**

input/work/output 下共享证据与创意、渠道文案与真实素材、评审交接、执行台账及可迁移Markdown/自包含HTML报告。

[执行流程 · 边界与停止条件 · 示例请求](references/i18n/zh-CN.md)

> 请使用 `$multi-channel-media-distribution` — 用核验产品事实制作七平台英文包，顺序准备编辑器，最终提交留给用户；用简体中文输出，保留证据、未知项与操作边界。

## 语言覆盖与验证

这是本技能的本地化操作指南，覆盖用途、依赖、输入输出、步骤、示例及边界，不是全部引用文档的逐句翻译。详细技术引用、历史案例、脚本错误、示例网页及图片保留原文；助手可按请求解释它们。本次文档经过结构、链接和关键约束核对，尚无逐语种母语人工审校。

交付前逐项核对输入、证据、缺失值、输出文件和原有完成标准；未执行的步骤标为未验证，不把脚本退出成功当业务成功。
