推荐一篇文章：[《我涉及的数据可视化的实现技术和工具
》](http://www.cnblogs.com/zhangdi/p/3690284.html?utm_source=tuicool&utm_medium=referral) 对目前实现数据可视化的技术和工具进行了详细的对比与分析。

最近分别使用了基于canvas的ECharts和以svg为核心的D3进行常见图表的绘制，下面分别对这两个工具的使用，进行整理。

## ECharts
ECharts官网的教程十分的详细，根据需要的图表类型，传入相应的数据即可。
* [ECharts Examples](http://echarts.baidu.com/examples.html)，提供大量实例，基本的图表类型都能找到。
* [ECharts 使用文档 教程](http://echarts.baidu.com/tutorial.html#5%20%E5%88%86%E9%92%9F%E4%B8%8A%E6%89%8B%20ECharts)，包括使用教程，API，配置项等等。
* [ECharts 主题构建工具](http://echarts.baidu.com/theme-builder/)，可构建通用主题，在初始化实例时，注册即可。

## D3 js
* [SVG基础](https://github.com/junruchen/junruchen.github.io/wiki/SVG%E5%9F%BA%E7%A1%80)，包含svg属性介绍以及svg内部元素基础内容。
* [D3 API文档](https://github.com/d3/d3/wiki)，内包含低版本、高版本的多语言文档。
* [D3 图表demo](https://github.com/d3/d3/wiki/Gallery)，基本的图表类型实例都能找到。
### D3介绍
d3js是一个可以基于数据来操作文档的JavaScript库。可以帮助你使用HTML,CSS,SVG以及Canvas来展示数据。D3遵循现有的Web标准，可以不需要其他任何框架独立运行在现代浏览器中，它结合强大的可视化组件来驱动DOM操作。
### D3 Demo

Demo中采用的d3版本为最新版本(4.7.3)，即页面引用：`<script src="https://d3js.org/d3.v4.min.js"></script>`

* [散点图Demo](https://junruchen.github.io/demo/D3/demo/scatter.html)
* [柱状图Demo](https://junruchen.github.io/demo/D3/demo/bar.html)
* [力导向图Demo](https://junruchen.github.io/demo/D3/demo/force.html)
* [折线图Demo](https://junruchen.github.io/demo/D3/demo/line.html)
* [推荐一个其他人实现的树图](https://github.com/justincy/d3-pedigree-examples)

