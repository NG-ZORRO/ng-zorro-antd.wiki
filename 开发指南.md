## 欢迎

欢迎参与 ng-zorro-antd 的开发，如果你是第一次向 ng-zorro-antd 贡献代码，我们强烈推荐你先阅读我们官网的[贡献指南](https://ng.ant.design/docs/contributing/zh)部分。

## FAQ

#### TypeScript symlink bug

这个 bug 看起来像是这样：

```
error TS2742: The inferred type of 'variableName' cannot be named without a reference to '..module/path'. This is likely not portable. A type annotation is necessary.
```

如果你使用 Windows 操作系统，你可能会遇到这个 bug，请阅读[这里](https://github.com/NG-ZORRO/ng-zorro-antd/pull/2798#issuecomment-455094564)寻找解决方案。如果你对底层原因感到好奇，你可以查看 [TypeScript 的这个 issue](https://github.com/microsoft/TypeScript/issues/29221)。

