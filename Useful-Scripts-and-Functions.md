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
