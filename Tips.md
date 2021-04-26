# Pwsh + CMD Tips

This is a list of some random tips I find out as I go.

## TIP #1

To set an env variable in **Powershell**, you cannot use `Set-Variable` to do so.  But you _can_ use `Set-Item`!  

### Example

```pwsh
Set-Item -Path Env:\PAGER -Value "less"
# This does exactly the same as:
$env:PAGER = "less"
```
