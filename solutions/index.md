# 解决方案

## name 与 parent

`name` 是方案的唯一标识。顶层方案直接用目录名，如 `devops-engineering`；子方案用 `{parent}-{child}`，如 `software-engineering-collect`。

## title 与 description

`title` 是方案标题，也是正文的一级标题，写方案名，不写“XX 方向”这类自造名。`description` 是一句话摘要，列表与首屏引用用，取档案首段，不堆形容词。

## content

`content` 是 Markdown 正文，按 需求 → 意图 → 方案 → 验收 四段展开。

需求写现状与缺口，每条指得到出处。意图把问题切开，每部分给一个可交付物。方案写编号步骤，先立角色，每步写清谁做、在什么场合、谁不动手；方法本体在各域 handbook，正文只留链接。验收写可当场核的条目，落在人身上，写成任务列表 `- [ ] 原文`，工具包按原文提取。

四段缺一不算完整；没定的节留空标题，不拿推测填。
