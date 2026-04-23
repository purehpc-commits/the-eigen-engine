# The Eigen Engine

同构解析引擎。输入任意具体现象，输出跨领域通用抽象模型。

## 这是什么

Eigen 不是代码，是一套由 LLM 直接执行的规则协议。引擎本体位于：

- [`.cursor/rules/eigen.mdc`](.cursor/rules/eigen.mdc)

## 使用方式

在任何加载了 `.cursor/rules/` 的 Cursor 会话中，直接描述一个现象（例如"内存条涨价"），即按四步输出结构化同构分析：

1. 现象解构
2. 底层元变量
3. 同构内核
4. 跨域映射
