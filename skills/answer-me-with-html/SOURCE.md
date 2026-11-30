# 来源与定制说明

本 skill 基于 Answer me with HTML 定制。下面区分上游实现、已移除的历史交互参考和当前本地约定。

## 上游实现：Answer me with HTML

- 仓库：[QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html)
- 作用：提供 skill 的基本工作流、扩展 Markdown 格式、HTML 渲染器、图表组件、主题、写作检查和视频能力。
- 导入基线：本机已安装版本，CLI 标识为 `0.4.12`；不是对上游当前最新提交的声明。
- 许可证：MIT；原许可证保存在本目录的 [LICENSE](LICENSE)。
- 代码关系：`scripts/am.mjs` 是上游打包后的 CLI，包含本地接入修改；`SKILL.md` 在原指令上增加了个人库维护和分级缩进回答约定。

## 历史交互参考：TextFold（已移除）

- 曾参考 [chenxiachan/textfold](https://github.com/chenxiachan/textfold) 的五级阅读、单节展开和文字过渡思路；当时由本地模块独立实现，没有复制该项目的阅读器代码。
- 2026-11-07按用户要求移除五档按钮、滑块和阅读缩放，以及对应运行模块和说明。当前不依赖 TextFold，也不生成这些交互；旧实现仍可在 Git 历史查看。
- 历史参考项目为 Apache-2.0，见其 [LICENSE](https://github.com/chenxiachan/textfold/blob/main/LICENSE)。本 skill 的上游许可证仍为 Answer me with HTML 的 MIT。

## 当前本地定制

- `SKILL.md`：对话回答与回答式 HTML 报告采用分级缩进；外层概括核心结论，内层补充解释和证据。不把此格式强加给其他文档与交付物。
- 数据展示约定：所有量化比较都配图，表格可补充精确值，文字解释结论与限制。图表保留时间、单位与比较口径。
- `scripts/am.mjs`：直接渲染完整内容，保留嵌套列表、主题、图表、视频和写作检查，不加载阅读缩放模块。旧草稿的 `fold` 元数据被忽略，重新生成或patch后不再出现旧控件。
- `scripts/preview.mjs`、`scripts/catalog.html`：本地预览及会话、轮次和页面归档目录。
- `scripts/settings.mjs`：共享配置原子更新与跨进程启动锁；端口冲突自动选择可用端口，不同 `AM_HOME` 保持隔离。
- 默认纸张主题；草稿或命令行指定的主题仍然优先。

## 维护位置

个人版本由 [llsunlie/personal-skills](https://github.com/llsunlie/personal-skills) 维护。更新上游时手动合并，并保留本地模块和接入代码。生成页面、会话数据和个人配置不属于 skill 源码。
