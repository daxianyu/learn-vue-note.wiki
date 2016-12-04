##### git hash: a5e27b1174e9196dcc9dbb0becc487275ea2e84c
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

