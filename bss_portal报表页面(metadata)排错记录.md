###0. 描述
使用移植之后的"/report/metadata"页面, 修改和查询两个按钮均不可用,其中修改按钮报错:
`Uncaught ReferenceError: mb is not defined`
查询按钮报错:
`Uncaught ReferenceError: o is not defined`

###1. 分析
看上去, 这个错误应该和压缩有关, 排错的思路是: 返回Mimiron项目, 不打包状态单独调试Metadata组件, 找到此类错误原因.

###2. Mimiron项目排错
在Mimiron的index.jsx中, 渲染Metadata这个组件进行测试:
编辑index.jsx文件如下:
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
然后在`127.0.0.1:3000`中测试Metadata组件

###3. "修改"按钮的排错
根据报错`Uncaught ReferenceError: mb is not defined`, 定位到文件"message/messageBox",
发现代码段:
```
mb = (<Modal id="MessageBoxModal" title={title} submitAction={Modal.hide.bind(null,"MessageBoxModal")} >
                       <span>{message}</span> <br/>
                         <br/>
                     </Modal>);
               $("body").append("<div id='MessageBox'></div>");
               React.render(mb, document.getElementById("MessageBox")); /*使用$("#"+this.props.uniqueID)会找不到节点, 原因不详*/
               $("#MessageBoxModal").modal();
```
在Mimiron测试页面中, 错误被排除

###4. 修改"查询"按钮的错误
根据报错`Uncaught ReferenceError: i is not defined`.
这个错误可能出现的地方太多了, 只能根据点击回调函数, 逐级增加log语句定位问题点
1) 在metadata.js中, 给QueryPanel的回调方法queryMetadata增加log语句`console.log("1");`, 保存后webpack的测试服务器会自动重启, 在页面中点击修改按钮, 没有看到log表示需要错误发生在更深的组件层次中.
2) 进入query-panel.js文件, 其提交的回调方法如下:
```
    submitAction:function(param){

        if(this.props.submitAction){

            this.props.submitAction(param);
        }

    },
```
并不涉及变量i, 因此跳过
3) 进入html/form.js文件, 
在其_submitAction方法开头插入log语句:
`console.log("2");`
保存, 在页面中观察效果, 可以看到log信息, 说明在套嵌的回调函数中, 问题出现在`console.log("2");`标记之后, `console.log("1");`标记之前.
此时, 浏览器已经正确提示出错误发生位置, 报错如下:
``
Uncaught ReferenceError: i is not defined ...
 for(i in vs)
```
显然, 应该修改为`for(var i in vs)`

4) 
然后发现报错:
Uncaught ReferenceError: o is not defined
那么此错误发生在console.log("1");之后, 应该在metadata.js中查找
定位到_doChange方法.
在react-common-action.js中修改:
```
_doChange:function(obj){ //onChange event
        var p=this.state.paramReactCommonAction;
        for(var o in obj ){
            p[o]=obj[o];
        }
        this.state.paramReactCommonAction=p;
    }
```

至此, Metadata组件在Mimiron项目中运行不再报错.

###5. 重新发布组件库
按照Mimiron的README文件重新发布组件库即可.
