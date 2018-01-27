https://code.visualstudio.com/docs/nodejs/reactjs-tutorial

一个 react Class 内，有了 state 值，或者是成员函数或者变量，敲 this. 或者 this.state. 都可以有补齐项目。

JSX 中的 emmet 补齐

```json
    "emmet.includeLanguages": {
        "vue-html": "html",
        "javascript": "javascriptreact"
    },
```

### 自动添加导入语句

例如我在项目的任意位置添加一个新的 js 文件，里面导出一个 myFun 。这样，到其他 js 文件中，我就可以直接使用 myFun 了，import 语句会自动帮我加上的。

### styled-component

* https://github.com/styled-components/vscode-styled-components/pull/41

styled-component 里面支持 emmet 自动补齐，需要下一个版本的 vsCode 才能支持。
