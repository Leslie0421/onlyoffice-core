# 东亚精细排版实施计划（core）

## 目标

为 Word 编辑器补齐东亚精细排版所需的 DOCX/OOXML 与编辑器二进制协议，使下列标准属性能够无损进入 `sdkjs`，并在编辑保存后正确写回 DOCX：

- 分别设置中文、基础西文、扩展西文和复杂文字字体：`w:rFonts`
- 按中西文习惯控制行首行尾字符：`w:kinsoku`
- 允许标点溢出文本边界：`w:overflowPunct`
- 自动调整东亚文字与拉丁文字间距：`w:autoSpaceDE`
- 自动调整东亚文字与数字间距：`w:autoSpaceDN`
- 每节文档网格：`w:docGrid` 的 `w:type`、`w:linePitch`、`w:charSpace`
- 段落和文字是否对齐文档网格：`w:snapToGrid`

本仓库只负责格式转换和二进制协议，不负责浏览器端排版算法和设置界面。

## 当前基线

- `ParagraphProperty` 已能解析和输出四个东亚段落属性，但 `Binary_pPrWriter::Write_pPr` 未把它们传递给编辑器。
- `SectionProperty` 已能解析和输出 `w:docGrid`。
- core 二进制枚举已经定义 `secPr.docGrid = 14`，导入 DOCX 时也能写出文档网格数据；需要与 `sdkjs` 对齐并确认反向保存链路。
- `w:rFonts` 的四字体槽位已经存在，重点是补充兼容性回归测试，不重复定义新格式。
- `snapToGrid` 已有部分二进制定义，需要在完整往返测试中确认段落属性、文字属性和样式属性均不会丢失。

## 功能拆分和交付顺序

### C0：建立兼容样本文档和协议基线

- 使用 Microsoft Word 和 WPS 分别生成最小 DOCX 样本。
- 每个属性同时准备“直接段落格式”和“样式继承”两类样本。
- 文档网格样本覆盖多节、不同页边距、混排文本、固定行距和表格。
- 解包记录 `document.xml`、`styles.xml`、`settings.xml` 中的基准 XML。
- 固定当前二进制枚举值，后续只追加字段，不复用或改写既有编号。

验收：样本能稳定复现 Word/WPS 设置，且测试能够识别属性丢失和数值变化。

### C1：四个段落属性的双向二进制传输

实现状态：代码完成（2026-07-29），待 Microsoft Word/WPS DOCX 样本往返验收。

- 在 `c_oSerProp_pPrType` 尾部追加四个字段，避免破坏旧二进制兼容性。
- `Binary_pPrWriter::Write_pPr` 写入四个布尔值。
- `Binary_pPrReader::ReadContent` 从编辑器二进制恢复到 `CParagraphProperty`。
- 同时验证普通段落、段落样式、编号样式和修订属性中的往返。

验收：DOCX → Editor.bin → DOCX 后四个 XML 属性及显式 `false` 均不丢失。

### C2：文档网格和 snapToGrid 双向传输

实现状态：现有代码静态审查确认完整（2026-07-29），待 Windows/Ubuntu 官方 build-tools 编译和 Microsoft Word/WPS 多节样本往返验收。

- 对齐 core 与 `sdkjs` 的 `secPr.docGrid`、`DocGrid.Type/CharSpace/LinePitch` 协议。
- 检查 Editor.bin → DOCX 的反向读取分支；缺失时补齐。
- 验证节属性复制、连续分节和下一页分节后的数值不串节。
- 验证段落及文字 `snapToGrid` 的直接格式和样式格式。
- 保留并测试 `adjustLineHeightInTable`、`doNotSnapToGridInCell` 等兼容设置。

验收：多节文档往返后，各节 `w:docGrid` 与原始文档一致，表格兼容设置不丢失。

### C3：字体槽位兼容性加固

实现状态：现有代码静态审查确认完整（2026-07-29），待 Windows/Ubuntu 官方 build-tools 编译和 Microsoft Word/WPS 字体槽样本往返验收。

- 验证 `ascii`、`hAnsi`、`eastAsia`、`cs` 及其 theme 变体的往返。
- 验证 `w:hint` 和语言属性不会因单独修改某个字体槽位而被错误清除。
- 增加中文标点、全角字符、扩展拉丁字符和复杂文字的样本。

验收：Word/WPS 设置不同中西文字体后，经 OnlyOffice 往返保存仍保持四槽位语义。

## 测试要求

- 每个功能先做 XML 往返测试，再交给 `sdkjs` 做视觉排版测试。
- 同时覆盖属性缺省、显式 `true`、显式 `false` 和样式继承。
- 验证旧 Editor.bin 不包含新增字段时仍能正常读取。
- 验证包含新增字段的文件由未升级组件读取时会安全忽略未知字段。
- 执行相关 C++ 单元测试、转换测试和 `git diff --check`。

## 提交策略

- C0、C1、C2、C3 分别提交，不把多个排版能力塞入同一个提交。
- 新二进制字段先在 core 和 `sdkjs` 同步定义，再合并依赖它的排版代码。
- 每完成一个阶段，更新 `docs/CHANGELOG.md`，记录属性、协议编号和跨仓库依赖。

## 不在本仓库处理

- 字符换行、悬挂标点、自动间距和文档网格的浏览器排版算法。
- 设置对话框和工具栏。
- 业务系统封装 API；如后续需要，再单独规划 `office-plugin` 和 `custom_office`。
