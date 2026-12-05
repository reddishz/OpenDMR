# 固件（src/）工程约定

本文件只保留工程侧约定。影响产品实现的编码规则（文件与头文件组织、包含方向、命名、类型、常量、调试变量、实时路径放置、任务事件、无堆、寄存器访问、第三方与启动代码、注释、许可）见 [L5-017 编码规范](../ued/L5-detailed-design/L5-017-coding-standards.md)。已迁规则不在本文件复述，以 L5-017 为唯一权威。

## 1. 格式与工具

- 格式由 `clang-format -i <文件>` 保证，配置在 `src/.clang-format`（clang-format 19）。
- 缩进、括号、行宽、指针位置与 `case` 缩进均由该配置定义；本文件与 L5-017 都不逐条重复。
- FreeRTOS 内核（`src/freertos/*.c`、`src/freertos/include/`）与移植层保持第三方格式；`src/freertos/.clang-format` 禁止格式化。

## 2. 构建与包含

- `src/Makefile` 的 `INCDIRS` 提供头文件搜索路径；新增目录时同步加入。
- 构建、烧录与工具链安装步骤见 [安装手册](installation.md)。

## 3. 评审入口

- 代码评审先看 L5-017 的 `RUL` 与 `CON`；本文件只回答“用什么工具、包含路径在哪里、哪些目录不格式化”。
