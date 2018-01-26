# 定制主题

安装 [Nord](https://marketplace.visualstudio.com/items?itemName=arcticicestudio.nord-visual-studio-code) 。

### 安装

打开 code ，Shift-Cmd-P 打开命令面板，搜索 theme ，回车。这样可以打开颜色主题选择界面，这里敲 install ，回车，可以来安装新 theme 。右侧边栏打开的主题搜索界面中，搜索 nord ，进行安装。

装好之后，来把 nord 写入配置，保证每次重启 code ，都会自动加载这个主题。


依然是 Shift-Cmd-P 打开命令面板，搜 user settings 打开用户配置文件，添加

```json
{
    "workbench.colorTheme": "Nord"
}
```

这样配置就写死了。