# Basic command line usage

## Contents
- [Key terms](#key-terms)
- [Opening a terminal](#opening-a-terminal)
- [How to use the command boxes](#how-to-use-the-command-boxes)
- [Moving around](#moving-around)
- [Useful tips](#useful-tips)
- [Running long jobs](#running-long-jobs)
- [Running long jobs with tmux](#running-long-jobs-with-tmux)

## Key terms

| Term | Meaning |
|---|---|
| Terminal / command line | The window where you type commands |
| Directory | Folder |
| Home directory (`~`) | Your personal folder, where you start when you open a terminal |
| Path | The location of a file or folder, e.g. `~/Tools/CPGIH_Utility` |

## Opening a terminal

- **Mac:** open **Terminal** (search with Cmd+Space)
- **Windows:** open **Ubuntu** from the Start menu (see [[Installation-and-setup]] if you don't have it)
- **Linux:** open **Terminal**

## How to use the command boxes

```bash
# Lines starting with '#' are notes - they are not run
# Lines without '#' are commands - copy them into the terminal and press Enter

echo copy and paste me to run
```

**Pasting:** Cmd+V on Mac; **Ctrl+Shift+V** (or right-click) in Ubuntu/Linux.

## Moving around

```bash
# show which folder you are in
pwd

# list files in the current folder
ls

# move into a folder
cd ~/Tools

# go up one folder
cd ..

# go back to your home folder
cd
```

## Useful tips

- **Tab** autocompletes file and folder names – use it to avoid typos
- **Up arrow** brings back your previous commands
- **Ctrl+C** stops a command that is running
- **Avoid spaces in file and folder names.** Use `my_sample` not `my sample`

## Running long jobs

Some scripts take hours. If you run them on a remote server and your connection drops, they will stop. (This does not apply if your server uses a job scheduler such as SLURM.) To prevent this, either use `nohup` (below) or [tmux](#running-long-jobs-with-tmux).

```bash
nohup bash script.sh input output > log.txt 2>&1 &
```

- `nohup` keeps the job running if your connection drops
- `> log.txt 2>&1` saves everything the script prints, including errors, to `log.txt`
- `&` runs it in the background so you can keep using the terminal

**Check progress:**
```bash
# show the end of the log file, updating live (Ctrl+C to stop watching - the job keeps running)
tail -f log.txt
```

**Stop a job:**
```bash
# find the job's ID number (PID)
ps -u $USER

# stop it, replacing 12345 with the PID
kill 12345
```

**Running several jobs at once:** make sure each job has unique names for its `names` file and log file (e.g. `log_sample1.txt`, `log_sample2.txt`). Otherwise jobs may use the wrong file or overwrite each other's input or output mid-job.

## Running long jobs with tmux

`tmux` creates a terminal session that keeps running on the server after you disconnect. You can leave, come back later, and see the job exactly as you left it, including anything printed to the screen.

**nohup or tmux?** Use `nohup` to start a job and check it later. Use `tmux` when you want to watch a job live, answer prompts, or run several commands one after another.

**Important:** connect to the server first, *then* start `tmux`. A tmux session started on your own laptop will not protect jobs on the server.

### Start a session

```bash
# start a new session called 'assembly' (use any name)
tmux new -s assembly
```

You are now inside the session. Run your commands as normal:

```bash
bash script.sh input output
```

### Leave the session (the job keeps running)

Press `Ctrl+B`, let go, then press `D`. This "detaches" you and returns you to your normal terminal. You can now close the window or disconnect.

### Return to a session

```bash
# list running sessions
tmux ls

# reconnect to the session called 'assembly'
tmux attach -t assembly
```

### Scroll up to see earlier output

Press `Ctrl+B`, then `[`. Use the arrow keys or Page Up/Down to scroll. Press `q` to stop scrolling.

### Close a session when you're finished

Once your job has finished, type the following inside the session:

```bash
exit
```

To close a session from outside it:

```bash
tmux kill-session -t assembly
```

**Notes**
- Sessions are lost if the server restarts.
- If you get `command not found`, install tmux into your conda environment with `conda install -c conda-forge tmux`.