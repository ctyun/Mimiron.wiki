0. 目标
=======
从现有gulp打包, 无法压缩, 组件库不独立, 不能分页面加载JS的状态, 迁移到使用新的Mimiron组件库. 从而无需打包, 前端页面jsp根据路由(config.js文件), 动态加载metadata.jsx文件, 从而加载Metadata组件

1. 思路与Mimiron的修改
=======
必须增加一个组件: Metadata, 正常情况下, 应该在bss_portal项目中新建一个metadata.jsx文件, 在其中构建"报表元数据管理"这个业务页面, 但是, 由于原有的metadata.js(bss_portal项目)使用了大量Store, API, Const, Dispatcher等依赖, 以及underscore, react-bootstrap等第三方依赖, 几乎需要重写, 为了简便, 把原有项目涉及的目录整体拷贝到"Mimiron\components\deprecated", 然后在"\Mimiron\components\bss-entry.js"中暴露Metadata组件的接口:
`Metadata : require("./deprecated/components/metadata/metadata")`
然后在bss_portal项目中新建一个metadata.jsx文件, 该文件仅引入Metadata这一个组件.

2. Mimiron测试
=======
去"Mimiron\index.jsx"做如下修改:(因为测试命令npm start会通过根目录的index.html加载这个jsx, 所以修改这个文件, 提供测试)
```

var React = require("react");
var components = require("./bss-entry.js");
var Metadata = components.Metadata;

var ThisPage = React.createClass({
    componentDidMount: function(){
        Tools.loadScript(["/static/theme/theme.js"]);
    },
    render: function(){
         var params = {
              name:"config",
              id:null
         };
        return(<Metadata/>);
    }
});
React.render(<ThisPage />, document.getElementById('content'));
```

然后回到根目录, 执行`npm start`

start好了去浏览器访问*http://127.0.0.1:3000/*
使用浏览器控制台查看错误信息:
```
Module not found: Error: Cannot resolve 'file' or 'directory' ./deprecated/components/metadata/metadata in E:\ctyun\FEF\Mimiron\components
resolve file
```

显然, 是bss-entry.js暴露接口路径错了, 排除这个错误(改为`Metadata : require("./deprecated/component/metadata/metadata")`)之后刷新页面(不需要重新npm start)

看到业务页面一切正常, 控制台不报错, 调试完成
*注意: 测试是必须步骤, 因为旧的bss_portal属于原型机, 经常出现无法预期的依赖和问题, 如果不测试直接打包, 上替换到bss_portal之后压缩文件报错几乎无法调试*

最后使用`npm run release`得到Mimiron压缩文件.

3. bss_portal修改
=======
在"\bss_portal\src\main\webapp\pages\index.jsp"中做如下修改:

1) 你需要引入jquery, JSX语法转义器和Mimiron压缩文件
```
  <script src="<%=basePath%>js/dist/third/jquery.js"></script>
  <script src="<%=basePath%>js/dist/third/JSXTransformer.js"></script>
  <script src="<%=basePath%>js/dist/React-Components-0.1.1.min.js"></script>
```

2) 引入异步加载JS工具
```
 <!--异步加载JS的工具-->
  <script src="<%=basePath%>js/dist/util/tools.js"></script>
```

3) 引入路由配置文件
```
  <!-- 路由配置文件 -->
  <script type="text/javascript" src="<%=basePath%>js/pages/config.js"></script>
```

然后去路由配置文件"<%=basePath%>js/pages/config.js"中做如下修改:
在Route中增加一条路由:
`"../js/pages/metadata.jsx":/report\/metadata/ig`

然后去"../js/pages/metadata.jsx"实现这个metadata.jsx文件, 新建并编辑:
```
var React=components.React;
var TopBar = components.TopBar;
var SideBar = components.SideBar;
var Metadata = components.Metadata;


var ThisPage = React.createClass({
     componentDidMount: function(){
         Tools.loadScript(["../js/dist/frame/theme.js"]);
     },
    render: function(){
         return(<div>
                 <TopBar logout={this._logout} userName={this.props.userName}/>
                 <div id="wrapper">
                     <SideBar list={this.props.menu} />
                     <div id="page-wrapper">
                          <Metadata/>
                     </div>
                 </div>
             </div>);
     },
});


React.render(<ThisPage />, document.body);
```
通常来说, 这个页面应该使用各种Panle, Form, Button之类的基本组件自行拼装业务页面, 这里只使用一个deprecated的Metadata组件, 其原因请参考第一节.

最后按照原有操作bss_portal方法进行测试即可.

4.小结
=======
总的来说, 迁移一个原有的业务页面(本例中就是"/report/metadata"这个页面), 可以采用思路: 在组件库的deprecated目录下, 完整移植旧工程, 然后将这个业务页面作为一个独立组件暴露出来(本例中就是"Metadata"这个组件), 然后在目标工程的jsx文件中, 单独使用这个组件即可. 和在目标工程中新建一个业务页面(一个业务页面是由config.js中的路由配置加上对应的jsx文件组成的)相比, 主要区别是新建的业务页面应该使用基本组件自行组织业务逻辑, 在jsx文件中实现他们, 而迁移旧的页面, 将整个业务页面作为一个组件暴露了接口, 差别仅此而已.

5.FAQ
=======
1) 为什么所有的业务页面jsx文件都放在/js/pages下?
按照目前bss_portal项目设置, /js 目录是仅有的几个作为静态文件处理目录中 最合适的一个目录了, 应该将/pages 提出/js目录, 独立作为一个静态资源目录.
2) 为什么不使用这样的构架: Sidebar和Topbar不接受路由(config.js)文件控制, 路由仅管理右边div[id=content]内容?
那样做会有一些问题, login页面也只能加载在div[id=content]区域, 而且点击Sdiebar之后, 页面不会刷新, 难以动态加载js.
但是, 那样的构架确实是更加合理的! 虽然目前, 我认为组件库(React-Components-0.1.1.min.js)等不变的js文件会被浏览器缓存, 每次Sidebar生成和展开由客户端执行, 这样在效率上说得过去, 但是我承认那样的构架的确更合理.
