# Welcome to the scripts-pwsh wiki!

This wiki is a _work-in-progress_.  I will use this space to jot down extra information I might not have covered in the actual README.md.

**Powershell** is a wonderful automation language and shell.  There are so many possibilities with this tool.

Every day I learn something new, and it's easy to learn due to the impressive `Get-Help` system.

## Tips and Tricks

If you set `$env:PAGER` to a unix-like pager (ex. "less"), then **Powershell** will use it for paging the `help` command instead of the standard `more.com` command.
The `MORE` command is only able to page _down_, but `less` can page up or down and has nice keybindings!

```powershell
$env:PAGER = "less"
```

If you don't have `less`, you can either install it from it's [official git repo](https://github.com/gwsw/less) or from cli package managers like `scoop` or `choco` or possibly Microsoft's own Windows Package Manager Cli `winget`.

`less` is a pager like `more`, but it gives more control, and most importantly, allows you to page __UP__ as well as __DOWN__.

## Links and Resources

- [Powershell Online Docs](https://docs.microsoft.com/powershell/module/microsoft.powershell.core/get-help?view=powershell-7.1&WT.mc_id=ps-gethelp)
- The `get-help` command in **Powershell**
- The [Get-ChildItemColor]() **Powershell** module!  Check it out!  It provides a colored `Get-ChildItem` command that is similar to Unix's `ls --color=auto` command.
    **Get-ChildItemColor** also comes with a `Get-ChildItemColorFormatWide` command.  I aliased it to `lsc`.

## Thanks

- Thanks to the **Microsoft** team and everyone who contributes to the **Powershell** repo.
- Thank you _Linus Torvalds_ for `git`!
