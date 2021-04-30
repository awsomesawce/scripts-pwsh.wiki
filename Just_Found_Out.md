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
