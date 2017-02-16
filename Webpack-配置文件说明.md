### Webpack介绍
#### Webpack是什么
Webpack是一个模块打包器。根据模块的依赖关系进行静态分析，然后将这些模块按照指定的规则生成对应的静态资源。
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
### 配置文件
Webpack提供两种方式进行配置，一种是使用命令传入参数进行配置，另一种是使用配置文件。

默认情况下，会搜索当前目录的 webpack.config.js 文件，这个文件是一个node.js模块，返回json格式的配置信息对象。

#### 详细说明
公司中使用的框架为vue，所以下面的配置结合项目具体使用情况来说明。
* 首先需要引入webpack，当然在这之前需要安装所有依赖的包，创建package.json，使用```npm install```安装。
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
* 下面引入loader，来转换所有使用到的非原生JavaScript类型的文件。

按照惯例，loader 一般以 xxx-loader 的方式命名，xxx 代表了这个 loader 要做的转换功能，在引用 loader 的时候可以使用全名 xxx-loader，或者使用短名 xxx。这个命名规则和搜索优先级顺序在webpack的 resolveLoader.moduleTemplates api 中定义。

项目中用到的非原生js类型文件有：css文件、html文件、vue文件、styl文件、图片[png\jpg]文件、js文件[es5]
```
//test: 一个匹配loaders所处理的文件的拓展名的正则表达式(必须)
//loader: loader的名称（必须）
//include/exclude:手动添加必须处理的文件（文件夹）或屏蔽不需要处理的文件（文件夹）（可选）
//query：为loaders提供额外的设置选项（可选）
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
```
* 引入插件，项目采用的是vue框架，可根据vue的官方文档进行配置
```
// DefinePlugin 来指定生产环境［开发：development，产品：production］
// UglifyJsPlugin 用来指定压缩时是否自动删除代码块内的警告语句
plugins: [
    new webpack.optimize.CommonsChunkPlugin('commons', 'common.js'), //提取文件的公共部分放在common.js中
    new webpack.DefinePlugin({
        'process.env': {
            NODE_ENV: '"development"'
        }
    }),
    new webpack.optimize.UglifyJsPlugin({
        compress: {
            warnings: false
        }
    })
],
```
* 如果项目中使用了es6,es7的语法，可使用babel来转换代码
```
babel: {
    presets: ['es2015', 'stage-0'],
},
//stage-0：包含stage-1，stage-2，stage-3的功能同时还支持两个插件transform-do-expressions[方便jsx使用if/else]、transform-function-bind[提供 :: 这个操作符来方便快速切换上下文]
//所以一般使用stage-0
```
* Source Maps，配置后Webpack在打包时可以生成source maps，提供一个对应编译文件和源文件的方法，使编译后的代码可读性更高，方便调试。
```
devtool: "source-map", 
//推荐使用source-map，在一个单独的文件中产生一个完整且功能完全的文件。这个文件具有最好的source map，但是它会减慢打包文件的构建速度； 
```
Webpack会分析入口文件，解析包含依赖关系的各个文件。这些文件（模块）都打包到 build.js 。Webpack 会给每个模块分配一个唯一的id并通过这个id索引和访问模块。在页面启动时，会先执行 main.js 中的代码，其它模块会在运行 require 的时候再执行。

完整的配置文件：
```
var webpack = require('webpack');

module.exports = {
    entry: "./src/main.js",
    output: {
        path: "./build",
        publicPath: "./build/",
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