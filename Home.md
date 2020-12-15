Welcome to the Library-Service-System wiki!

### 分支命名规范

分支命名尽量使用`工作内容-你的名字`的形式

### Commit信息规范

```txt
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

分为三个部分：

```txt
【标题行】必填, 描述主要修改类型和内容。

【主题内容】描述为什么修改, 做了什么样的修改, 以及这么做的思路等等。

【页脚注释】放 Breaking Changes 或 Closed Issues
```

其中 type 是 Commit 的类型，可以有以下取值：

```txt
feat：新特性
fix：修改 bug
refactor：代码重构
docs：文档更新
style：代码格式修改
test：测试用例修改
chore：其他修改, 比如构建流程, 依赖管理
```