# Output Streams

## Discord
outputs to discord channel

## Output
output to the console

## Log
output to logfile within the config folder

# Output LEVEL

With the release of 1.9 you now have more control over the level of output

**OFF**
```
This can be used to turn discord or log file logging off

These outputs are disabled by default
```

**PROMPT**
```
prompts and some output is required to run the program in certain cases.
This is only available for output to the console, and sets the amount of output to the lowest possible
```

**LOW**

```
Turns off all progress bars 
Shows barebones information about the status of the program as it is running

Available for all output destinations

```

**NORMAL**

```
This is the default level of output to the console
Progress bars will be shown in console, along with all general status messages

Available for all output destinations
discord and log file will receive all general status messages, but not progress bars

```

**DEBUG**

```
Adds debugger messages and tracebacks to 'Normal'
Available for all output destinations

```


