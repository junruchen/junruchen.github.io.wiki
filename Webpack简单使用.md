### Webpack介绍
#### Webpack是什么
Webpack是一个模块打包器。将根据模块的依赖关系进行静态分析，然后将这些模块按照指定的规则生成对应的静态资源。
#### Webpack出现的原因
如何在一个大规模的代码库中，维护各个模块资源的分割与存放，维护他们之间的依赖关系，并且无缝的将他们整合到一起生成适合浏览器端请求加载的静态资源。
#### Webpack的特点
* 代码拆分：Webpack有两种组织模块依赖的方式，同步和异步。每一个异步模块都作为一个文件被打包。
* Loader：Webpack本身只能处理原生的JavaScript模块，但是Loader转换器可以将各种类型的资源转成JavaScript模块，这样，任何资源都可以被Webpack处理。
* 插件系统：提供一个丰富的插件系统，大多数内容都是基于插件系统运行，还可以开发和使用开源的Webpack插件。
* 快速运行：使用异步I/O和多级缓存提高运行效率。
### Webpack使用
项目中使用的框架为Vue框架，Webpack的配置基于项目中使用的情况进行整理与说明。

#### 安装
```
$ npm install webpack -g
```
#### 配置
Webpack提供两种方式进行配置，一种是使用命令传入参数进行配置，另一种是使用配置文件。

默认情况下，会搜索当前目录的 webpack.config.js 文件，这个文件是一个node.js模块，返回json格式的配置信息对象。

我的webpack.config.js配置文件
```
var webpack = require('webpack');
var ExtractTextPlugin = require("extract-text-webpack-plugin");

module.exports = {
    entry: "./src/main.js",
    output: {
        path: "./mallBuild",
        publicPath: "./mallBuild/",
        filename: "build.js"
    },
    module: {
        loaders: [
            {test: /\.css$/, loader: "style!css"},
            {test: /\.styl$/, loader: "style!css!stylus"},
            {
                test: /\.js$/,
                loader: 'babel',
                exclude: /(node_modules|bower_components)/,
                query: {
                    presets: ['es2015']
                },
                plugins: ['transform-runtime']
            },
            {test: /\.html$/, loader: "html"},
            {test: /\.vue$/, loader: 'vue'},
            {test: /.(png)|(jpg)$/, loader: 'url?limit=50000'}
        ]
    },
    babel: {
        presets: ['es2015', 'stage-0'],
    },

    resolve: {
        alias: {
            'vue$': 'vue/dist/vue.js'
        },
        extensions: ['', '.js', '.json', '.vue']
    },
    plugins: [
        new webpack.optimize.CommonsChunkPlugin('commons', 'common.js'),
        new webpack.DefinePlugin({
            'process.env': {
                NODE_ENV: '"production"'
            }
        }),
        new webpack.optimize.UglifyJsPlugin({
            compress: {
                warnings: false
            }
        })
    ],
    devtool: "source-map", 
    contentBase: '/'
}

```
#### 详细说明
首先需要引入webpack，当然在这之前需要安装所有依赖的包，创建package.json，使用```npm install```安装。
```
引入webpack
var webpack = require('webpack');

设置入口文件以及导出配置
module.exports = {
    entry: './main.js',
    output: {
        path: "./mallBuild", //定义绝对路径
        publicPath: "./mallBuild/", //指定构建后html页面内的URL，一般也用来指定上线后的CDN域名
        filename: "build.js" //指定输出的文件名
    }
}
```
下面引入loader，来转换所有使用到的非JavaScript类型的文件。

按照惯例，loader 一般以 xxx-loader 的方式命名，xxx 代表了这个 loader 要做的转换功能，在引用 loader 的时候可以使用全名 xxx-loader，或者使用短名 xxx。这个命名规则和搜索优先级顺序在webpack的 resolveLoader.moduleTemplates api 中定义。



Webpack会分析入口文件，解析包含依赖关系的各个文件。这些文件（模块）都打包到 build.js 。Webpack 会给每个模块分配一个唯一的id并通过这个id索引和访问模块。在页面启动时，会先执行 main.js 中的代码，其它模块会在运行 require 的时候再执行。