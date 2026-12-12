# Windows PowerShell 中的 Linux 风格行编辑快捷键

## 背景

从 Linux Shell（Readline/Emacs 键位）切到 Windows PowerShell 后，常见的不适是：

- 想用 `Ctrl+A` 回到行首，却触发了全选；
- 想用 `Ctrl+K` 删除光标到行尾，却没有对应快捷键；
- 使用 Mac 蓝牙键盘时，没有独立的 `Home` 和 `End` 键。

PowerShell 5.1 及 PowerShell 7 的交互式终端由 PSReadLine 提供行编辑能力，因此可以通过 `Set-PSReadLineKeyHandler` 把常用 Readline 快捷键绑定回来。

## 永久配置

编辑当前用户的跨宿主 PowerShell 配置文件：

```powershell
notepad $PROFILE.CurrentUserAllHosts
```

在文件中加入：

```powershell
Import-Module PSReadLine -ErrorAction SilentlyContinue

Set-PSReadLineKeyHandler -Chord 'Ctrl+a' -Function BeginningOfLine
Set-PSReadLineKeyHandler -Chord 'Ctrl+e' -Function EndOfLine
Set-PSReadLineKeyHandler -Chord 'Ctrl+k' -Function KillLine
Set-PSReadLineKeyHandler -Chord 'Ctrl+u' -Function BackwardKillLine
```

保存后重新打开 PowerShell。配置后的效果：

| 快捷键 | 功能 |
| --- | --- |
| `Ctrl+A` | 光标移到行首 |
| `Ctrl+E` | 光标移到行尾 |
| `Ctrl+K` | 删除光标到行尾的内容 |
| `Ctrl+U` | 删除行首到光标的内容 |

`KillLine` 和 `BackwardKillLine` 实际会把内容放进 PSReadLine 的 kill ring，而不是写入系统剪贴板；需要恢复时可用 `Ctrl+Y`（`Yank`）找回。

## 验证绑定

在一个新的 PowerShell 窗口中执行：

```powershell
Get-PSReadLineKeyHandler -Bound |
  Where-Object { $_.Key -in @('Ctrl+a', 'Ctrl+e', 'Ctrl+k', 'Ctrl+u') } |
  Select-Object Key, Function, Description |
  Format-Table -AutoSize
```

预期四项分别对应：

```text
Ctrl+a BeginningOfLine
Ctrl+e EndOfLine
Ctrl+k KillLine
Ctrl+u BackwardKillLine
```

如果当前窗口没有生效，先确认读取的是同一个配置文件：

```powershell
$PROFILE.CurrentUserAllHosts
Test-Path $PROFILE.CurrentUserAllHosts
```

Windows PowerShell 5.1 的默认路径通常是：

```text
C:\Users\<用户名>\Documents\WindowsPowerShell\profile.ps1
```

PowerShell 7 的默认路径通常是：

```text
C:\Users\<用户名>\Documents\PowerShell\profile.ps1
```

两者使用不同的配置文件；如果同时安装了两个版本，需要分别在对应版本的 PowerShell 中配置。

## 没有 Home / End 键时

Mac 蓝牙键盘可以先尝试：

- `Fn + ←`：往往等效于 `Home`，移到行首；
- `Fn + →`：往往等效于 `End`，移到行尾。

也可以用 `Ctrl+Home` 和 `Ctrl+End`。在单行输入中它们与 `Home`/`End` 效果相同；在多行输入中则会跳到整个输入内容的首尾。具体是否生效取决于 Windows 的键盘驱动映射。

## 注意事项

- `Ctrl+A` 绑定为 `BeginningOfLine` 后，会覆盖该按键原本的全选行为。如果需要清空整行，可以使用 `Esc` 后重新输入，或绑定并使用 `RevertLine`/自定义函数。
- 这些设置只影响 PSReadLine 的交互式命令行编辑，不会改变 PowerShell 脚本语法或 Windows 系统级快捷键。
- 若使用 VS Code、Windows Terminal 自带键位或其他终端外壳，需确认按键是否在到达 PowerShell 前被上层应用拦截。
