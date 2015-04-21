在 EDP 中以 Less 插件方式使用 est
===

EDP 自带的 Less 版本为 `1.7.5`，我们需要自己引入。

首先，在项目目录下安装 Less 2.0.0 以上版本及 `less-plugin-est`。假设要引入最新版，可以使用：

```bash
npm i less@latest
npm i less-plugin-est@latest
```

## edp-webserver

编辑 `edp-webserver-config.js`，增加如下内容：

```js
exports.less = require('less');
var Est = require('less-plugin-est');
var lessOptions = {
    plugins: [new Est()]
};
```

为 `autocss` 和 `less` 这两个 handler 分别增加配置：

```js
autocss({less: lessOptions})

less(lessOptions)
```


## edp-build

编辑 `edp-build-config.js`，增加如下内容：

```js
var Est = require('less-plugin-est');
var lessOptions = {
    plugins: [new Est()]
};
```

新建 `LessCompiler` 时增加配置：

```js
var lessProcessor = new LessCompiler({
    // 其他配置

    // 新增配置
    less: require('less'),
    compileOptions: lessOptions
});
```
