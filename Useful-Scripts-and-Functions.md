# Useful Powershell Functions and Scripts

Here will be a curated list of scripts and functions that I've been smart enough to
write.  These are scripts that are nice solutions to common problems.

## Detect whether an app is located in Scoop's subdirectory

Check out `/examples/get-scoop-script-func.ps1`.\
This will allow you to type in an argument and it will detect
whether or not the command is located in the `~/scoop/apps` subdirectory.

This means it will only detect the name of the application directory.

## TODO

I will write another function that detects whether the command is in the `~/scoop/shims/*` directory.

05/03/2021 20:46:55
Added function that lists all my current document directories to keep track of what I am working on.
Check out latest commit.
It demonstrates the use of _hash-tables_ to associate the values with a key.
You can even create your own custom objects that resemble hashtables but are immutable.
