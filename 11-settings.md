根据[官方配置文档](https://code.visualstudio.com/docs/getstarted/settings)

备份一个自己的 github 仓库，把

```
$HOME/Library/Application Support/Code/User/
```

的内容都上传到仓库中。可以把这个文件夹用 git 控制，添加 github 仓库为上游，然后每次有修改就可以直接上传了，当前要 ignore workspace 。

VScode 默认的扩展列表没有保存到一个单纯的文件中，但是可以很简单的用命令列出

```
$ code --list-extensions
arcticicestudio.nord-visual-studio-code
patbenatar.advanced-new-file
```

输出信息保存到 dotVScode 中，换机器的时候自己手动装上即可。

### 一句话介绍

配置文件中每一行内容给一个一句话介绍。
