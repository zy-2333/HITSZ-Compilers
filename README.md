# 编译原理实验

**哈尔滨工业大学（深圳） · HITSZ**　｜　Java 17 · Python 3 · RISC-V

[Main.java](src/cn/edu/hitsz/compiler/Main.java) 把四次实验接成一个编译器。输入是一段带变量声明、赋值、算术表达式和 `return` 的小程序，输出包括词法单元、规约序列、符号表、中间代码与汇编。

## 四次实验如何衔接

| 阶段 | 实现入口 | 运行后查看 |
| --- | --- | --- |
| 1 · 词法分析 | [LexicalAnalyzer](src/cn/edu/hitsz/compiler/lexer/LexicalAnalyzer.java) | `token.txt`、`old_symbol_table.txt` |
| 2 · LR 语法分析 | [TableGenerator](src/cn/edu/hitsz/compiler/parser/table/TableGenerator.java) · [SyntaxAnalyzer](src/cn/edu/hitsz/compiler/parser/SyntaxAnalyzer.java) | `parser_list.txt` |
| 3 · 语义与中间代码 | [SemanticAnalyzer](src/cn/edu/hitsz/compiler/parser/SemanticAnalyzer.java) · [IRGenerator](src/cn/edu/hitsz/compiler/parser/IRGenerator.java) | `new_symbol_table.txt`、`intermediate_code.txt`、`ir_emulate_result.txt` |
| 4 · 目标代码 | [AssemblyGenerator](src/cn/edu/hitsz/compiler/asm/AssemblyGenerator.java) | `assembly_language.asm` |

## 运行示例

从仓库根目录执行。主程序通过 [FilePathConfig](src/cn/edu/hitsz/compiler/utils/FilePathConfig.java) 解析相对路径。以下命令适用于 Bash 或 Git Bash。

```bash
mkdir -p build/classes data/out data/out_advanced
find src -name '*.java' > build/sources.txt
javac -encoding UTF-8 -d build/classes @build/sources.txt
java -cp build/classes cn.edu.hitsz.compiler.Main
python scripts/check-result.py 3 data/std data/out
```

[默认输入](data/in/input_code.txt) 中 `a = 8`、`b = 5`、`c = 3 - a`。表达式 `a * b - (3 + b) * (c - a)` 的结果是 **144**。运行后先打开 `data/out/ir_emulate_result.txt`，再对照 [参考输出](data/std) 查看是哪一步产生差异。

## 扩展与排查

- 运行 `java -cp build/classes cn.edu.hitsz.compiler.MainLab2Advanced 2` 可同时处理普通输入和 [扩展输入](data/in/input_code_advanced.txt)，扩展结果在 `data/out_advanced/`。
- 默认路径由 [grammar.txt](data/in/grammar.txt) 动态构造分析表。比较规约过程时可同时查看 [编码表](data/in/coding_map.csv) 和 [LR 表](data/in/LR1_table.csv)。
- `python scripts/check-result.py 4 data/std data/out` 会额外调用 RARS。寄存器分配方式可能不同，检查汇编时应同时核对执行结果。
