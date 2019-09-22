# MethodCanary.js的说明

`MethodCanary.js`放置在项目的根目录下，文件内容的样例如下:

```
function isExclude(classInfo,methodInfo){
    if(
    classInfo.name.startsWith('cn/hikyson/methodcanary/sample/R$')
    || classInfo.name === 'cn/hikyson/methodcanary/sample/BuildConfig'){
        return true
    }
    return false
}

function isInclude(classInfo,methodInfo){
    return classInfo.name.startsWith('cn/hikyson/methodcanary')
}
```

上述样例的含义是所有类名为`cn/hikyson/methodcanary`开头的方法都需要插桩，但是需要把类名为`cn/hikyson/methodcanary/sample/R$`开头或者`cn/hikyson/methodcanary/sample/BuildConfig`开头的方法排除掉

#### 注意

1. 不能修改文件中这两个方法的名称和参数:`function isExclude(classInfo,methodInfo)` and `function isInclude(classInfo,methodInfo)`
2. 这两个方法的返回值必须是bool类型，`isExclude`方法默认返回false，`isInclude`默认返回true
3. 参数`classInfo`有如下字段可以使用: `int access`,`String name`,`String superName`,`String[] interfaces`
4. 参数`methodInfo`有如下字段可以使用: `int access`,`String name`,`String desc`
5. 使用javascript语言编写`MethodCanary.js`文件