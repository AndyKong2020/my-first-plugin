---
description: 向用户打招呼并显示当前时间
argument-hint: [name]
model: haiku
---

# Hello 命令

这是一个示例命令，用于演示如何创建自定义斜杠命令。

## 功能

- 向用户打招呼
- 显示当前日期和时间
- 如果提供了名字参数，会使用该名字

## 执行

你好！欢迎使用我的第一个插件。

<function_calls>
<invoke name="Bash">
<parameter name="command">date "+%Y年%m月%d日 %H:%M:%S %A"</parameter>
</invoke>
</function_calls>

## 参数说明

你输入的参数是: $ARGUMENTS

如果提供了名字参数，我会用这个名字来打招呼。否则，我会使用通用问候语。

## 提示

要了解更多关于这个插件的信息，请查看 README.md 文件。
