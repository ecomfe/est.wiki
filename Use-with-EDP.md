## 注意事项

**这里讲的是如何在 EDP 中使用 2.0 以上版本的 est，1.x 版本的直接使用 EDP 的默认配置即可。**

**Less 2.0 改变了通过 API 编译的方式，所以老版本的 EDP 无法支持，需要将 `edp-build` 和 `edp-webserver` 升级到 `v1.1.1` 以上。**

## 以插件方式引入 est

最新版本的 est 依赖了 2.0.0 以上版本的 Less，但是 EDP 自带的 Less 版本为 `1.7.5`，这个版本不支持插件，所以我们需要自己引入。

首先，在项目目录下安装 Less 2.0.0 以上版本及 `less-plugin-est`。

```bash
npm i less
npm i less-plugin-est
```

因为 est 从 `2.0.0` 版本以后建议采用 Autoprefixer 处理浏览器前缀相关的兼容性问题，所以如果要以 Less 插件方式使用 Autoprefixer，还需要运行：

```
npm i less-plugin-autoprefix
```

## edp-webserver

编辑 `edp-webserver-config.js`，增加如下内容：

```js
exports.less = require('less');
var Est = require('less-plugin-est');
var Autoprefixer = require('less-plugin-autoprefix');
var lessOptions = {
    plugins: [
        new Est(),
        new Autoprefixer({
            browsers: 'last 2 versions, ie >= 9'
        })
    ]
};
```

其中 Autoprefixer 是可选的，配置参数为需要兼容的浏览器查询条件，具体写法可参考 [Browserslist](https://github.com/ai/browserslist)。

然后为 `autocss` 和 `less` 这两个 handler 分别增加配置：

```js
autocss({less: lessOptions})

less(lessOptions)
```


## edp-build

编辑 `edp-build-config.js`，增加如下内容：

```js
var Est = require('less-plugin-est');
var Autoprefixer = require('less-plugin-autoprefix');
var lessOptions = {
    plugins: [
        new Est(),
        new Autoprefixer({
            browsers: 'last 2 versions, ie >= 9'
        })
    ]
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