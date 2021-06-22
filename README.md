# The scripts-pwsh wiki

Hi there!  This is the wiki for the [scripts-pwsh](https://github.com/awsomesawce/scripts-pwsh) repo.
This wiki is mainly for explaining things that I did not include in the README.md
As I learn more about how wikis work on [GitHub.com](https://github.com), there will be more and more information that will be collected here in this wiki.

## Other Links and Learning Resources

Check out Microsoft's [Online Powershell Help](https://docs.microsoft.com/powershell/module/microsoft.powershell.core/get-help?view=powershell-7.1&WT.mc_id=ps-gethelp) or of course you can just type `Get-Help` or `Help` in your **Powershell** repl.

## Tips

If you have your `$env:PAGER` environment variable set to `less`, you will be able to page back and forth when using the base
`help` command!
Just type:

```powershell
$env:PAGER = 'less'
# Can also use New-Item or Set-Item
Set-Item Env:\PAGER -Value "less"
```
