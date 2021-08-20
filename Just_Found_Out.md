# Just found out

This file is for niceities I just found out about in Powershell.


When writing scripts, often there is a need to write conditionals based on whether or not the user has a particular executable installed.
In Bash/Zsh, you would usually write an if statement invoking the `which` command or `type` or even `command -v` and supress the output by writing `which vim > /dev/null` for example.

In Powershell, the `> /dev/null` option is not available.
Instead, you can use `-erroraction ignore`.  There are other params available to that option as well, and you can tab-complete to see them all.

So in Powershell, to test if a command is in PATH, you can use `(Get-Command pwsh -ErrorAction ignore)`.  
That will keep Powershell silent so you can handle the conditional in your script.
Without that option, if Get-Command comes up with no matches it will produce an error message.  That error message may be more than you wish to see.

## ErrorAction variable

There is also a way to set the ErrorAction variable so that you can have errors handled the same way throughout the whole script.

## the $null variable

So I was playing around with this concept of negating stdout messages, and I remember that I saw that there is an
_automatic variable_ called `$null` in Powershell that kind of acts like Unix's `/dev/null`.
Sadly, Powershell cmdlets do not work with this concept, but other console commands do (like curl).

You can test this out by typing `curl --version > $null` into the console.
You get no output, period.

I will come back once i write a script that tests if a specific version of `curl` is installed.  But
I just thought that was pretty neat.  Obviously it doesnt necessarily work like the Unix `> /dev/null` does, but
at least they have something.

## System.IO.Path

There are a lot of great path-related functions and methods available to the `[System.IO.Path]` class.

Here is an example for writing a small function that changes the value of `$env:PSModulePath`.

```powershell
function Set-PSModulePath {

<#
.Synopsis
Set-PSModulePath [path]
.Description
Adjust the PSModulePath env variable to your liking
.Notes
Add integration with other modules so they can add their own dir
to the psmodulepath!
#>
param(
    [parameter(Mandatory = $false)]
    [string]
    $Path
)
# Cross-platform path-separator value
# On Windows it is `;`, on Unix-like systems it is `:`
$sep = [System.IO.Path]::PathSeparator
if ($Path) {
    Write-Host -ForegroundColor Yellow "Adjusting PSModulePath
Adding $Path to `$env:PSModulePath"
    Write-Verbose "Setting old path to `$oldPSModulePath"
    $oldPSModulePath = $env:PSModulePath
    $env:PSModulePath = "${Path}${sep}$env:PSModulePath"
    Write-Host -fore Yellow "`$env:PSModulePath is now $env:PSModulePath"
}
else {
    Write-Error "You did not write a Path"
}

}
```

Check out my [other powershell repo](https://github.com/awsomesawce/my-pwsh-deps) for more info.
