---
name: smali-print-tokens
description: "Use when the user asks to: (1) debug smali lexer/parser issues, (2) inspect token stream of a smali file, (3) understand how smali source is tokenized, (4) troubleshoot assembly errors at the lexical level. Triggers: print-tokens, 词法分析, tokenize smali, lexer debug, 调试 smali 词法, token stream."
---

# smali-print-tokens — smali 词法分析调试

输出 smali 文件的词法分析 token 流，用于调试汇编器/反汇编器的底层解析问题。

## 前置条件

```bash
curl -fsSL -o smali.jar https://github.com/android-security-engineer/smali-skills/releases/latest/download/smali.jar
```

## 快速参考

```bash
# 打印单个文件的 token 流
java -jar smali.jar print-tokens A.smali

# 通过管道输入
cat A.smali | java -jar smali.jar print-tokens
```

## 输出格式

每行一个 token，格式为：

```
<token类型> <行号>:<列号> "<文本内容>"
```

常见 token 类型：

| 类型 | 示例 |
|------|------|
| `DIRECTIVE` | `.class`, `.method`, `.registers` |
| `KEYWORD` | `public`, `static`, `final` |
| `TYPE` | `I`, `V`, `Ljava/lang/String;` |
| `IDENTIFIER` | 方法名、字段名 |
| `NUMBER` | `0x1`, `42` |
| `STRING` | `"hello"` |
| `BRACE` | `{`, `}` |
| `COLON` | `:` |
| `ARROW` | `->` |

## 真实示例

```bash
cat > /tmp/test.smali << 'EOF'
.class public LTest;
.super Ljava/lang/Object;
.method public foo()V
    .registers 1
    return-void
.end method
EOF

java -jar smali.jar print-tokens /tmp/test.smali
```

输出示例：

```
DIRECTIVE 1:1 ".class"
KEYWORD 1:9 "public"
TYPE 1:16 "LTest;"
DIRECTIVE 2:1 ".super"
TYPE 2:9 "Ljava/lang/Object;"
DIRECTIVE 3:1 ".method"
KEYWORD 3:9 "public"
IDENTIFIER 3:16 "foo"
BRACE 3:19 "("
BRACE 3:20 ")"
TYPE 3:21 "V"
DIRECTIVE 4:1 ".registers"
NUMBER 4:12 "1"
KEYWORD 5:5 "return-void"
DIRECTIVE 6:1 ".end"
IDENTIFIER 6:5 "method"
```

## 适用场景

### 调试语法错误

当 smali 汇编报语法错误，但肉眼看不出来时：

```bash
# 查看 token 流，确认每个 token 是否被正确识别
java -jar smali.jar print-tokens problematic.smali
```

### 理解 smali 语法结构

```bash
# 对比正常文件和异常文件的 token 流
java -jar smali.jar print-tokens normal.smali > normal.tokens
java -jar smali.jar print-tokens broken.smali > broken.tokens
diff normal.tokens broken.tokens
```

### 验证注解/注释解析

```bash
# 注解和注释在词法层面被如何处理
java -jar smali.jar print-tokens annotation_example.smali
```

## 注意事项

- 此命令仅用于调试，不是日常工作流的一部分。
- token 流是 smali 汇编器的内部表示，不同版本可能有细微差别。
- 对于大型文件，token 流可能很长，建议重定向到文件。
