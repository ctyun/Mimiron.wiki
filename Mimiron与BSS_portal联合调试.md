###0. 现状
Mimiron现在使用webpackDevServer进行单独组件的测试, 组件开发完成之后, 打包压缩成组件库(React-Components-0.xmin.js文件), 开发业务业务在BSS_portal项目下, 使用压缩之后的组件库文件, 虽然目前给出了map文件, 但是由于目前组件库没有完备的单元测试机制, 以及旧代码的历史遗留问题, 导致经常出现组件开发完成之后, 放到BSS_portal项目下, 拼装业务页面时出现难以理解的报错.
同时, 有些组件和后端紧密相关(需要post或者get数据), 这种组件(比如各种Panel)的调试必须和BSS_portal联合进行.
在目前情况下, 只能使用Mimiron先发布一个React-Components-0.xmin.js文件, 再放到BSS_portal项目下, 如果发现组件有错, 需要修改组件代码, 重新打包和拷贝, 这无疑是愚蠢的.

###1. 目标
BSS_portal可以直接使用在内存中打包的组件库文件, 组件库被修改之后可以立即(秒级)反馈到BSS_portal项目页面上.

###2. Mimiron的配置
1) 改webpack.config.js文件
entry替换成:
'./components/bss-entry.js',

2) 在output中声明components为library
```
output: {
        path: path.join(__dirname, 'dist'),
        filename: 'bundle.js',
        publicPath: '/static/',
        library: 'components', //https://webpack.github.io/docs/library-and-externals.html
        libraryTarget: 'umd2'
    },
```

3) 添加externals信息
```
externals: {
        'components':'components',
        'jquery': {
          root: 'jQuery',
          commonjs2: 'jquery',
          commonjs: 'jquery',
          amd: 'jquery'
        }
      },
```

###3. 修改BSS_portal
在jsp页面中, 使用内存文件替代生成的Mimiron组件库文件:
```
  <!--<script src="<%=basePath%>js/dist/React-Components-0.1.1.min.js"></script>-->
  <script src="http://127.0.0.1:3000/static/bundle.js"></script>
```

###4. 小结
总体来说, 通过React的热加载在内存这产生打包结果文件, 然后在BSS_Portal工程中直接调用, webpack的配置是其中的重点.
现在在内存中打包, 是不进行压缩的, 所以需要注意严格模式的问题.
