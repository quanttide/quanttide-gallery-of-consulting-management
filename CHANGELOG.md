# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

版本遵循语义化版本规范：0.0.x（探索期）→ 0.x.y（验证期）→ x.y.z（正式期）

---

## [0.1.0-rc.2] - 2026-12-15

### Added
- 迁入五个解决方案案例文档，并接入站点目录导航
- 新增 README 与 index 入口页面

### Changed
- 依据读者评审意见修订案例文档：清理对话残留，统一四段式标题、指标与指代表述

### Removed
- 将解决方案写法说明与生命周期相关章节移至手册仓库维护

## [Unreleased]

### Added

- 由 `data/profile` 固化迁入五个案例：`learning-management`（学习管理）、`software-engineering`（软件工程）、`consulting-management`（咨询管理）、`vibe-coding`（AI 编程）、`vibe-working`（AI 办公）。
- 软件工程与咨询管理两案例把 clarify / summarize / verify 三个子方案并入四段正文：阶段作处方段内小节，只写操作与验收，不重复「原因」。

### Removed

- 解决方案最佳实践（写法说明）移至手册仓库。

## [0.1.0-rc.1] - 2026-12-13

### Changed

- 解决方案正文四段结构第三段由「方案」更名为「处方」，与整体「解决方案」区分。

## [0.1.0-beta.1] - 2026-12-13

### Changed
- 子方案命名约定补默认三阶段：`{parent}-clarify`、`{parent}-summarize`、`{parent}-verify`；原 `software-engineering-collect` 示例换为 `software-engineering-clarify`。

## [0.1.0-alpha.1] - 2026-12-13

### Added
- 初始化咨询管理仓库骨架
- 新增解决方案最佳实践文档

### Changed
- 解决方案文档内容调整为“困境-原因-方案-反馈”四段式结构
