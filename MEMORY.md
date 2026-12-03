# PEMFC 沸腾模型与 Fluent UDF 项目记忆

## 项目目标

使用 GitHub 仓库 `Almonddd02/PEMFC-fluent-boiling-Codex` 保存项目上下文、UDF 源码和验证记录。换电脑或开始新的 Codex 会话时，从仓库接续开发，不需要找回原来的聊天。

## 已确定的工作方式

- 在 Codex 云环境中编写、审查和维护 C 源码，使用云端工具运行独立的 C 检查。
- 在装有 **Ansys Fluent 2022 R1（v221）** 且许可证可用的电脑上，用 Fluent 自己的工具编译并加载 UDF，再运行算例。这套工作方式无需另外安装虚拟机。
- 云端已用 GCC 14.2、GNU Make 4.4.1 和 Python 3.12 编译并加载过一个独立的 C11 共享库。当前云实例未发现 Fluent 或 `udf.h`，实际 UDF 编译、加载和求解仍由 Fluent 主机验证。

## 换主机后继续工作

1. 第一次使用时克隆仓库，然后进入项目目录。

   ```bash
   git clone https://github.com/Almonddd02/PEMFC-fluent-boiling-Codex.git
   cd PEMFC-fluent-boiling-Codex
   ```

2. 如果已经有检出，先查看 `git status`。在工作区干净且当前分支跟踪所需远端分支时，用 `git pull --ff-only` 同步。
3. 在 Codex 里打开仓库，说明本轮要继续的事项。例如「读取 `MEMORY.md`，检查当前的 UDF 和验证记录，继续开发 PEMFC 沸腾模型。」
4. 有 UDF 时，将可共享的 `.c`、`.h` 源码放在 `udf/`。记录源码对应的 Fluent 版本、挂接位置、算例和验证结果。把源码与相关说明提交并推送到 GitHub，供其他主机同步。许可证、凭据以及编译生成的 `libudf` 留在运行主机。
5. 每完成一项重要工作就更新本文的当前进度，写明已经验证的结果和下一项待办。

## 当前进度

- 目前已确认云端开发、本机仿真和 GitHub 同步的工作方式。
- 仓库尚无 UDF 源码、网格或算例。下一步是导入已有源码，或在明确沸腾模型和 UDF 挂接需求后开始实现。
- Fluent 2022 R1 中的 UDF 编译、加载和算例运行尚未验证。
