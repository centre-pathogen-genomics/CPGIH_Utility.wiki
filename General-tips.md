🚧 add notes for creating and editing text files on the command line  
🚧 add notes on using VSCode terminal, `code` functionality

Basic command line usage:
Some basic terminology that might be different
Directory = Folder
Home Directory = Base folder on the computer 

How to use the script boxes:
```
#This '#' at the start of the line means it's a 'note' - just some information for you on what you're doing
#if there is no '#' at the start of a line, this is a piece of code that you can copy and paste directly into the command line and run by pressing 'Enter'

echo copy and paste me to run
```

Some of the scripts in this repository will take a while to run - if you are running these on a remote server without a job scheduler (eg. SLURM) then they will fail if you lose connection to the server.  
You can avoid that by using something like `tmux` or `screen`, but I always run them like this:   

```bash
nohup sh script.sh input output > nohup_out &
```

* Adding `nohup` before the command will tell it to ignore any hangup signals, like when the connection to the server drops.   
* Using `> nohup_out` will redirect all the stuff that would normally be printed to the screen into a file with that name.  
* The `&` at the end will tell it to run in the background so that you can do other things on the command line.    

If you want to run multiple jobs at the same time, make sure you have unique names for the `names` and `nohup_out` files so that there is no chance of using the wrong file or overwriting the input/output mid-job. 