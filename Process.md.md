# Process.md
Command (without the interface to `less`): `ps aemuwwxZ` (in BSD/Berkeley Software Distribution syntax)
## Parameter Definitions
+ `a`: Remove the standard BSD restriction of only including current-user processes.
+ `e`: Display the environment following the command.
+ `m`: Include threads following processes.
+ Format modes (the `u` parameter is being utilized in the above command)
+ + `s`: Signal format
+ + `u`: User-oriented format
+ + `v`: Virtual memory format
+ + `X`: Register format
+ `w`: Wide format (when used twice as `ww`: Unlimited width)
+ `Z`: Include a column of security information