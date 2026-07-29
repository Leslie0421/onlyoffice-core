# 变更记录

用于记录需要跨对话继续维护的关键改动。后续更新时按日期追加，重点写清文件、原因和跨仓库依赖。

## 2026-07-29：完成四个东亚段落属性的 Editor.bin 双向传输

- `OOXML/Binary/Document/BinWriter/BinReaderWriterDefines.h`
  - 在段落属性协议尾部追加 `Kinsoku = 50`、`OverflowPunct = 51`、`AutoSpaceDE = 52`、`AutoSpaceDN = 53`，不改写既有编号。
- `OOXML/Binary/Document/BinWriter/BinaryWriterD.cpp`、`BinReader/BinaryReaderD.cpp`
  - DOCX 转 Editor.bin 时写入四个属性；Editor.bin 转 DOCX 时恢复到 `CParagraphProperty`。
  - 保留属性缺失、显式 `true` 和显式 `false`，并覆盖普通段落、样式、编号级别和修订属性共用的 `Write_pPr` / `ReadContent` 路径。

### 验证状态

- 与 `../sdkjs` 的协议编号 50–53 对齐。
- `git diff --check` 通过；sdkjs 侧 Editor.bin 定向往返测试和 `compile-word` 通过。
- Microsoft Word/WPS DOCX 实体样本往返仍属于后续兼容验收。

### 跨项目依赖

- 对应 sdkjs S2 属性模型位于 `../sdkjs`；`../web-apps` W2 本阶段未开放。

## 2026-07-29：建立东亚精细排版实施计划

- 新增 `docs/EAST_ASIAN_TYPOGRAPHY_IMPLEMENTATION_PLAN.md`。
- 明确 core 负责 OOXML 与 Editor.bin 的双向转换，功能按段落属性、文档网格和字体槽位兼容性拆分。
- 浏览器属性模型、排版和界面分别由 `../sdkjs`、`../web-apps` 承担。

## 2026-07-29：保留分散对齐二进制映射

- `OOXML/Binary/Document/BinWriter/BinReaderWriterDefines.h`
  - 新增独立的 `align_Distributed` 二进制值。
- `OOXML/Binary/Document/BinWriter/BinaryWriterD.cpp`
  - `jcDistribute` 不再降级成普通两端对齐。
- `OOXML/Binary/Document/BinReader/BinaryReaderD.cpp`
  - 反向读取时恢复为分散对齐。

### 提交

- `31a686e13e fix: 保留分散对齐的二进制映射`
