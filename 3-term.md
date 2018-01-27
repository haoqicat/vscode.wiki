vscode 自带的[集成终端](https://code.visualstudio.com/docs/editor/integrated-terminal) 非常好用，不过快捷键用不习惯。可以简单配置一下，就跟普通 Mac 下 iTerm 的用法非常类似了。

### 打开和关闭终端窗口

```json
  {
    "key": "cmd+h",
    "command": "workbench.action.terminal.toggleTerminal"
  },
  {
    "key": "cmd+t",
    "command": "workbench.action.terminal.new",
    "when": "terminalFocus"
  },
  {
    "key": "cmd+right",
    "command": "workbench.action.terminal.focusNext",
    "when": "terminalFocus"
  },
  {
    "key": "cmd+left",
    "command": "workbench.action.terminal.focusPrevious",
    "when": "terminalFocus"
  },
  {
    "key": "cmd+w",
    "command": "workbench.action.terminal.kill",
    "when": "terminalFocus"
  }
```

配置粘贴到 keyBindings.json 文件，每一项的作用是：

* Cmd-h 打开和关闭命令行窗口，关闭窗口后里面的命令行会照常运行，再次打开后依然可见
* Cmd-t 新建命令行，下面的几个配置都有 when ，意思是这个配置只有在焦点在命令行上的时候才生效
* Cmd-right/left 可以在多个命令行切换
* Cmd-w 不想要的命令行，用它来关闭
* Ctrl-l 清空
