##### git hash: a5e27b1174e9196dcc9dbb0becc487275ea2e84c

###### 调用方式：
```js
Seed.create({
    id: '',
    scope: {
        msg: "",
        changeSTH: function(){
            //....
        }
    }
})
```

###### 数据结构： 
```
self = {
    
}
bindings = {
    changeSTH: {
        directives:[ 
            {
                argument: "click",
                attr:{
                    name: "t-on-click",
                    value: "changeSTH | .."
                },
                definition:{
                    customFilter: function(){
                        
                    },
                    update: function(){
                        
                    },
                    unbind: function(){
                        
                    }
                },
                el: div#test,
                filter: ['.button',],
                key: "changeSTH",
                update: function(){
                    //=definition.update
                }
            },
        ],
        value:undefined
    },
    hello: {
        directives: [
            {
                argument:null,
                attr:{
                    
                },
                definition: function(){
                    
                },
                el: p,
                filters: null, //有也是可以的
                key: 'hello',
                update:function(){
                    //=definition
                }
            }
        ],
        value: "WHWHWH"
    }
}
```

> **Seed构造函数**：  
包含几个部分：**自身实例对象**（self）、**挂载DOM**（root）、**DOM下有指令的子DOM**（els）、**内部的数据集合**（binding）、**外部传进来的作用域**（scope）  
过程：对root和每个els进行processNode处理，将外部的scope复制到内部scope上（此时会触发set里面绑定的逻辑），
>>**processNode**：  
参数：传入的DOM  
过程：将DOM上所有的属性取出，对其中属于指令的属性：  
    1.进行解析（parseDirective），返回处理好的directive对象  
          包括  
    2.对于一个有效的指令，对该指令进行绑定（bindDirective）
>>**parseDirective**:  
参数：单个attr对象(t-on-click="change|date" t-text="test")  
过程:  
&emsp;&emsp;0.如果不是有效指令，则直接返回  
&emsp;&emsp;1.剥离指令头('v-')  
&emsp;&emsp;2.对剥离后的指令体进行分类，看是单级指令还是两级指令，取第一级指令名称作为dirname  
&emsp;&emsp;3.获得指令函数Directive[dirname]  
&emsp;&emsp;4.如果是两级指令，则获得其二级指令名  
&emsp;&emsp;5.**获得指令的表达式值**  
&emsp;&emsp;6.查看是否有过滤器'|'  
&emsp;&emsp;6.1.如果有，则将第一个'|'前的字符存为key(variable),并剥离  
&emsp;&emsp;&emsp;&emsp;没有就整个表达式作为key（variable）  
&emsp;&emsp;6.2.如果有，对剩下的字符串进行'|'分割，获得一个过滤器名的数组  
&emsp;&emsp;&emsp;&emsp;没有, filter就为空  
&emsp;&emsp;7.返回参数：原属性列表（attr）、绑定的变量名（key）、过滤器名数组（filter）、指令函数（Direvtive[dirname]）、二级指令（argument）、update操作函数（如果是单级指令，则为指令函数；如果是二级指令，则为指令对象下面定义的update函数）  
**另外
>>**bindDirective**(将):  
参数：实例对象（self）、绑定的元素（el）、内部数据集合（bindings)、解析后的单指令对象  
过程：  
&emsp;&emsp;0.将元素上的属性移除  
&emsp;&emsp;1.获得绑定的变量名key，查看是否在内部数据集合中存在bindings[key]  
&emsp;&emsp;2.如果不存在，则创建一个bindings[key]对象，属性包括一个值（value）和包含该变量的指令集（directives）  
&emsp;&emsp;3.将元素挂到指令directive（directive.el=el）对象中，将directive对象push进binding[key].directives中。  
&emsp;&emsp;4.   
&emsp;&emsp;5.如果该key（variable）在scope中还没有，则对其进行bindAccessors，所需要的参数有：实例对象，key以及binding；
>>**bindAccessors**:  
参数：实例对象（seed），key以及binding  
set过程：  
&emsp;&emsp;0.之前在bindDirective时有生成过bindings[key],里面有个value，将新值放到此处  
&emsp;&emsp;1.对于bindings[key].directives中的每个directive（实际上对应的就是每个写有该指令的dom）：  
&emsp;&emsp;1.1.有值，且该指令中有filter的，则applyFilter这个value  
&emsp;&emsp;1.2.运行directive.update()，应用到DOM中（如果是一级指令，那么value即为一个scope中绑定的普通变量，如果是二级指令，那么value即为一个scope中绑定的处理函数）
>>**applyFilters**:  
参数：set收集到的新值（value）、单条directive  
过程：  
&emsp;&emsp;0.如果directive的definition处理函数（或对象）中有customFilter，则用它进行处理  
&emsp;&emsp;1.否则对directive中的每个filter，如果在Filter中有filter处理函数，则用其对value进行处理，最后返回最终的value；
>>**cloneAttributes**:  
下方给出了代码：

>**Directive**：  
>>**一级指令**：  
参数：DOM元素（el）、值（value）  
过程：el[某个属性] = value相关；

>>**二级指令对象**：  
update：  
参数：  
&emsp;&emsp;DOM对象（el）、处理函数（handler）、事件名（二级指令。。好像有点混乱）、指令对象（directive）  
过程：  
&emsp;&emsp;1.先看directive里面是否已经放了处理事件对象, 没有就新建  
&emsp;&emsp;2.如果事件处理对象里面有处理的事件, 则取消该事件的监听  
&emsp;&emsp;3.重新绑定一遍, 这里的handler为scope中定义的函数，如果有传handler处理函数, 则将其绑定到dom中监听,

>**Filter**:
输入一个原始值，返回一个处理后的值


## cloneAttributes
```js
function cloneAttributes (attributes) {
    return [].map.call(attributes, function (attr) {
        return {
            name: attr.name,
            value: attr.value
        }
    })
}
```
> cloneAttributes:  
将DOM标签中的每个属性值都提取出来形成一个对象，最后以一个数组的形式返回
```js
[{
    name:name,
    value: value
},{
    name: name,
    value: value
}]
```


## parseDirective
```js
function parseDirective(attr) {
    if(attr.name.indexof(prefix)) return;

    // parse directive name and argument    分别取名字和参数
    /** tang-on-text="dateString | date"     tang-text="dateString | date"  tang-text="dateString"
     * noprefix: on-text            text
     * dirname: on                  text
     * def: Directive['on']         Directive['text']
     * arg: text                    null
     * exp: dateString | date                                       dateString
     * key: dateString                                              dateString
     * filter: [date,]                                              null
     *
     * return {
     *      attr, key, filter, definition, argument, update
     *      tang-on-text="dataString |date" , dateString , [date]/null ,
     *      Directive['on']/Directive['text'] , text/null, Directive['on'].update/Directive['text']
     * }
     * */
    var noprefix = attr.name.slice(prefix.length + 1),      /** 剥离 prefix */
        argIndex = noprefix.indexof('-'),       /** 看剥离掉之后是否还有二级的 */
        dirname = argIndex === -1
            ? noprefix                          /** 没有二级,即其本身 */
            : noprefix.slice(0, argIndex),       /** 有二级,即从头取一级 */
        def = Directives[dirname],               /** 具体单条Directive处理器 */
        arg = argIndex===-1                     /** 如果没有二级, 则参数为空, 否则从'-'后开始取,作为参数 */
            ? null
            : noprefix.slice(argIndex+1)

    var exp = attr.value,
        pipeIndex = exp.indexOf('|'),           /** 寻找分隔符, 如果没有,那就没有,有的话, */
        key = pipeIndex===-1
            ?exp.trim()
            :exp.slice(0, pipeIndex).trim(),
        filter = pipeIndex===-1                 /** 有的话,就第一个|开始, 每个|隔开的字符串作为一组filter */
            ?null
            :exp.slice(pipeIndex+1).split("|").map(function (filter) {
            return filter.trim()
        });

    return def
        /** 如果存在该过滤器,则返回一些东西
         * */
        ? {
            attr: attr,
            key: key,
            filter: filter,
            definition: def,
            argument: arg,
            update: typeof def==='function'
                ? def
                : def.update
        }
        :null
}
```
> 将传入的一条类似 tang-on-text="dateString | date" 进行处理，分析出里面的Directive结构，如on/text, 返回处理函数  
获取filter

