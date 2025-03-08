# Getting started with VSCode

## The text editor

See https://code.visualstudio.com/docs/editor/codebasics.

### Multi line editing

Using multi-line editing try converting

```
text1.txt
text2.txt
text3.txt
```

to 

```
/path1/text1.txt
/path2/text2.txt
/path3/text3.txt
```

## The Terminal

See https://code.visualstudio.com/docs/terminal/getting-started

- Try opening multiple terminals
- Familiarise yourself with the shortcuts to
    - open a terminal ``ctrl + shift + ` ``
    - Switch between terminals `cmd + shift + up/down`
    - Split a terminal

## SSH


### Login to bluecyrstal4

#### 1. Install the following extensions in VSCode:

- "Remote - SSH"
- "Remote Explorer"
- "Remote - SSH: Editing configuration files"


#### 2. Create an SSH config file

Open the command palette 

```
Host bc4
  HostName bc4login1.acrc.bris.ac.uk
  ForwardX11 yes
  User <your bc4 username>
```  

Save it as

- `/Users/<your local username>/.ssh/config` for Mac
- `C:\Users\<your local username\.ssh\config`


### SSH keys

We will create an SSH keypair. In VSCode open a Terminal and run

```
ssh-keygen -t ed25519 -C <your email address>
```

This creates two files:

- `${HOME}/.ssh/id_ed25519` - this is your **private** key. It's like a password. Don't share it with anybody!
- `${HOME}/.ssh/id_ed25519.pub` - this is your **public** key. It's like a username. It's safe to put on other servers etc to use to identify yourself.


## Storage

### rsync


## Bash profile


## R extension


## Tmux

## Install Quarto

## Debugging in VSCode

Debuggers are useful tools - they allow you to step through code to examine how code is running

- Attaches to a running app
- Allows developers to inspect code
- Runs programs step by step
- Stops programs at specified points
- Tracks variable values

Let's try debugging an R script. First install an R package to allow VSCode to attach to an R process

```r
install.packages("vscDebugger", repos = "https://manuelhentschel.r-universe.dev")
```

Next, create a file (e.g. `debugging.r`) with this code:

```r
calculate_factorial <- function(n) {
  if (n < 0) {
    stop("Input must be a non-negative integer")
  }
  
  if (n == 0 || n == 1) {
    return(1)
  }
  
  # Intentional off-by-one error for debugging
  result <- 1
  for (i in 1:n-1) {  # This should be 2:n
    result <- result * i
  }
  
  return(result)
}

calculate_factorial(20)
```

This incorrectly calculates factorials. To use the debugger to examine what's going wrong:

1. Place a breakpoint at the line where `for (i in 1:n-1) {` is written. 
2. Click the Debugger icon and click 'Run and Debug'
3. The script starts to run, but it stops at the breakpoint. The "Variables" panel shows the values of all variables at this point in the code. At this point `i = 0`.
4. Click the 'Step over' button on the top right of the editor. It will progress the code to the next step of its execution sequence.
5. Keep clicking it and you will see the variables changing. 

The problem is that `i = 0` at the beginning, so `result * i` will be 0 also. All subsequent values of `result * i` will be 0.

Fix the function by replacing the `for` loop command to be `for (i in 2:n) {`. Try running the debugger again to see how the values change this time.


