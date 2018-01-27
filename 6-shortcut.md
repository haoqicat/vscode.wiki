# 文件编辑快捷键

进入文件，看看文本编辑都有哪些高频快捷键。

### 切换到 atom 模式

我从 atom 切换过来的，所以先把 vscode 的快捷键切换到 atom 模式。敲 Cmd-Shift-X 开启装扩展包的界面。搜 `atom keymap` ，然后安装。

详细的快捷键列表，在这个包的介绍文档中可以看到。

装好之后，再敲 Cmd-J 就是 Atom 编辑器的合并下一行操作，而不是原来 vscode 默认打开终端操作了。

### 多点编辑

命令面板，进入 keyboard shortcut file 。

```js
"editor.multiCursorModifier": "ctrlCmd",
```

添加 mutilCursor 设置，设置成 ctrlCmd ，对应在 Mac 上就是 Cmd 键。于是在 Mac 上进入多点编辑模式就是按下 Cmd 键，然后鼠标单击各个编辑点。

### 删除当前行

Shift-Cmd-K

### 行内移动

用左右方向键即可，一次想移动一个单词，就按下 Alt ，一次想移动到头，就按下 Cmd 。

移动时候顺便选中，就多按下 Shift 。

### 多行选中

按下 Cmd 敲 L 可以选中当前行，不断敲 L 可以选中多行。

这个基础上，Cmd-Shift-l ，可以进入多点编辑模式。

### 跳转

如果你不能高效跳转，你就不能高效编辑。

跳转到下一个当前单词出现的位置，Cmd-d 。

跳转到一个行号。Ctrl-g

添加 ctrl-tab 组合键，呼出跳的特定行的操作。

调到函数名。

```json
{
  "key": "ctrl-s",
  "command": "workbench.action.gotoSymbol"
},
```

跳的定义位置，敲 F12 即可。

跳回老编辑点。Ctrl 加上 减号。
