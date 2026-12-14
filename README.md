# Open Research Center · 开放研究中心

A bilingual research notebook for students, writers and independent researchers. Keep your question, source excerpts and counterarguments together, then export a Markdown draft.

**[Open the workspace](https://bobbob-b.github.io/open-research-center/)** · [中文指南](#中文指南) · [v0.2.0 release](https://github.com/BobBob-B/open-research-center/releases/tag/v0.2.0) · [MIT license](LICENSE)

无需注册，打开浏览器即可整理选题、文献与正反观点。支持中英文切换和 Markdown 导出。

![English dashboard with three example projects, two active projects and five sources](workspace.png)

*Example data only. Your first workspace starts empty. / 图中为演示数据，首次打开时项目列表为空。*

## Try a research question

1. Open the app and choose **English** if needed. Select **New project** and enter “Do longer opening hours change library visits?”
2. Choose **Society**, select **Active** and enable the category template.
3. Add a source for visitor counts. Record the dates and how visits were counted. Assign a verification label yourself.
4. Under **Arguments for**, explain how longer hours could increase visits. Under **Arguments against**, consider whether exam week explains the change.
5. Select **Export Markdown** to download the project with its notes and sources.

## 中文指南

1. 点击 **新建项目**，输入“延长开放时间会增加图书馆到访量吗？”
2. 选择 **社会** 类别和 **研究中** 状态，勾选 **使用对应研究模板**。
3. 点击 **添加资料**，记录客流统计的来源、日期和统计口径，手动标注核实状态。
4. 在 **支持观点** 中写下延长开放时间可能带来的变化，在 **反对观点** 中考虑考试周是否也能解释客流增长。
5. 点击 **导出 Markdown**，下载包含笔记、正反观点和资料的文稿。

## Local use and backups · 本地使用与备份

Download the source ZIP from the release, extract it and open `index.html` in a modern browser. No build, account or API key is required.

- Data stays in the current browser. The hosted site and a downloaded copy use separate storage. Use one editing tab at a time.
- Before switching devices or clearing browser data, choose **Data → Back up all**. Restoring a JSON backup replaces every project. Backups from v0.1.0 are supported.
- Verification labels are manual. Duplicate detection compares normalized titles. This version has no AI service or cloud sync.

也可下载并解压源码，双击 `index.html` 使用。网页版和本地文件的数据分开保存，请一次只开一个编辑窗口。换设备、清理浏览器或移动文件前，先在 **数据管理** 中点击 **备份全部项目**。恢复 JSON 会覆盖当前全部项目，支持 v0.1.0 备份。核实状态由用户标记，标题查重忽略空格、标点与大小写。本版未接入 AI 或云同步。

## Feedback · 反馈

[Report a problem or suggest a feature](https://github.com/BobBob-B/open-research-center/issues/new). Include the browser version, steps, expected result and actual result. Use fictional examples. Please keep notes and backups private.

欢迎使用虚构示例反馈问题。请注明浏览器版本、操作步骤、预期和实际结果，勿上传私人笔记或备份。
