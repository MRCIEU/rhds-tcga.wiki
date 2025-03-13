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

## User settings

VSCode is very customisable. For example, we can tell the editor to soft-wrap long lines: `cmd+shift+p` > `View: Toggle word wrap`. This will change it once for one file. Or we could make this the default: `cmd+shift+p` > `Preferences: Open User Settings`. You can search for "wrap" and change the setting there.

## The Terminal

See https://code.visualstudio.com/docs/terminal/getting-started

- Try opening multiple terminals
- Familiarise yourself with the shortcuts to
    - open a terminal ``ctrl + shift + ` ``
    - Switch between terminals `cmd + shift + up/down`
    - Split a terminal

### Sending text from the editor to the terminal

It's sometimes convenient to be able to interactively send lines from your scripts to the terminal without having to use the mouse to copy and paste. This is possible in VSCode.

1. Create a new file and choose a language (e.g. `shellscript` so that it interprets bash commands)
2. Write a simple command such as `ls`
3. With your cursor on the same line as the command `cmd + shift + p` to open the command palette, then run `Terminal: Run selected text in active Terminal`. This should send `ls` to the Terminal and execute it.

We can make this into a keyboard shortcut by doing it again, but this time clicking the 'cog' symbol on the right of the `Terminal: Run selected text in active Terminal` text. It will prompt you to propose a keyboard shortcut for sending text. Choose something like `alt + shift + enter`

Now when you highlight some text in the Editor, and press `alt + shift + enter`, it will run that text to the Terminal.

This will also work if you select part of a line or multiple lines and press the same keyboard shortcut.

## SSH

We're going to be doing the majority of this course on bluecrystal4, so we need to get comfortable with coding in that environment.

### Login to bluecyrstal4

1. Install the following extensions in VSCode:

    - "Remote - SSH"
    - "Remote Explorer"
    - "Remote - SSH: Editing configuration files"

2. Create an SSH config file

    Open the command palette (`cmd + shift + p`) and select "Remote-SSH: Open SSH Configuration file..."

    - `/Users/<your local username>/.ssh/config` for Mac
    - `C:\Users\<your local username\.ssh\config` for Windows

    Now add this to your file:

    ```
    Host bc4
      HostName bc4login1.acrc.bris.ac.uk
      ForwardX11 yes
      User <your bc4 username>
    ```

    Once you save it you'll see the `bc4` option listed in the Remotes sidebar. 

3. Open a new VSCode window on bc4

    Click on the `bc4` option in the Remotes sidebar. It will prompt you for your bc4 password. We now have what looks like a VSCode window, except it's actually browsing the files on the remote bc4 server.

    Open a Terminal window (``ctrl + shift + ` ``) and try opening a project folder.

    ```
    mkdir example-project
    touch example-project/file1.txt
    touch example-project/file2.txt
    ```

    Now open it as a remote project window in VSCode:

    ```
    code example-project
    ```

    This should open up a new window. You should be able to see the files `file1.txt` and `file2.txt` in the sidebar. You can open them, edit them, add new files etc.

### SSH keys

#### Generating an SSH keypair

Close your existing VSCode windows. We will now create an SSH keypair to automate authentication for SSH access. 

Open a new VSCode window and open a Terminal and run (Mac)

```
ssh-keygen -t ed25519 -C <your email address>
```

(Windows)

```
ssh-keygen.exe -t ed25519 -C <your email address>
```

It will ask you where to save it (allow the default) and ask you for a passphrase. Choose a long and easily memorably passphrase!

This creates two files:

- `~/.ssh/id_ed25519` - this is your **private** key. It's like a password. Don't share it with anybody!
- `~/.ssh/id_ed25519.pub` - this is your **public** key. It's like a username. It's safe to put on other servers etc to use to identify yourself.

You can see what they look like with

```
cat ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

#### Setting up your SSH-agent (Windows)

On Windows you may need to get an ssh-agent to hold your keys, and automatically pass them when an SSH connection comes in. To do this, in the local Terminal windows, run these commands:

```
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
Get-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

It will ask you for the ssh key passphrase that you just created.

**NOTE:** If this is giving you an error, try closing all VSCode windows and then opening VSCode as an Admin.

#### Authenticating login to bc4 with keys

To use these keys to authenticate login to bc4 we need to put the **public** key on bc4 so it knows who we are.

1. Open a remote VSCode session on bc4
2. In Terminal open the the `authorized_keys` file (note the spelling)

    ```
    code ~/.ssh/authorized_keys
    ```

3. Copy your **public** key into this file and save it
4. In your **local** config file e.g. `.ssh/config` (as specified in [this](https://github.com/MRCIEU/rhds-tcga/wiki/00-%E2%80%90-Computing-environments#login-to-bluecyrstal4) step) update to look like this:

    ```
    Host bc4
      HostName bc4login.acrc.bris.ac.uk
      ForwardX11 yes
      User <your bc4 username>
      ForwardAgent yes
      IdentityFile ~/.ssh/id_ed25519
    ```

4. Now try opening your remote `example-project` again

    ```
    code example-project
    ```

This time you might be prompted for a password for the ssh key, but you only need to enter this password once when you boot up your local computer.

## Storage

There are three main storage areas on bc4

- `${HOME}` - this is your home directory. It has about 20gb of space. It's not backed up. Use it very sparingly! 
- `${WORK}` - this is your main scratch space. It has a few hundred gb of space. It's not backed up. Do most of your work here
- `/projects/` - this is the mount location for the RDSF storage. It is backed up. It's quite slow, and only accessible through the login nodes. Avoid doing computation here, treat it as an archival location. You may already have project folders on RDSF that will be available in this directory.

### Symbolic links

You could consider having two main directories in your `${WORK}` directory

```
mkdir -p $WORK/data
mkdir -p $WORK/repo
```

- The `data` directory is where you will store data and results from your projects
- The `repo` directory is where you will store your code, e.g. projects organised into git repositories.

Every time you login you will by default enter your `$HOME` directory. Let's put some symbolic links here to get more convenient access to the `$WORK/data` and `$WORK/repo` directories

```
ln -s $WORK/repo repo
ln -s $WORK/data data
```

Now you can navigate to those directories using e.g. `cd repo`.

### Automating backup

`rsync` is a very useful tool for backing up directories that are in scratch space. It will synchronise files across two locations. For illustration let's backup `example-project` to our `repo` directory:

```
rsync -avh example-project repo/
```

- `-a` = recursively copy all contents in the directory
- `-v` = verbose
- `-h` = print human readable file sizes

Now if we add a new file to `example-project` and rsync again, it will only need to copy across the new changes

```
touch example-project/newfile.txt
rsync -avh example-project repo/
```

## Bash profile

The `.bash_profile` and `.bashrc` are files that are executed as soon as you login or start a bash session. So it's useful to put commands in there that you would routinely use. For example we may wish to have R available whenever we login, so to do this we would find the R module. Open the file:

```
code ~/.bashrc
```

Then add this line:

```
module add languages/R/4.4.1
```

Create a new Terminal window and you'll notice that `R` is now available.

## `$PATH`

The `$PATH` variable is where the command line looks for executable files. For example, the reason that the command `R` works now is because the executable is in one of the listed directories in `$PATH`

```
echo $PATH
```

Sometimes we would like to install our own software and have it available on the path without having it installed centrally. A tidy way to do this is to place executable files in a folder called `/.local/bin/` (short for "binaries") in the work directory, and place executables there.

### Installing Quarto

Let's install [Quarto](https://quarto.org), which we'll be using later in the course.

Make a folder for to keep software e.g.

```
mkdir -p $WORK/opt
```

Download the binary

```
wget https://github.com/quarto-dev/quarto-cli/releases/download/v1.6.42/quarto-1.6.42-linux-amd64.tar.gz
tar -C $WORK/opt -xvzf quarto-1.6.42-linux-amd64.tar.gz
```

Check that it works:

```
$WORK/opt/quarto-1.6.42/bin/quarto check
```

This should give a few `OK`'s to show that it's finding all the dependencies it needs! 

However it would be more convenient if we could just type `quarto` instead of the full path to the binary. So now we're going to make a symbolic link to the binary in `~/.local/bin`, and then add that folder to the `$PATH`

```
mkdir -p ~/.local/bin
ln -s $WORK/opt/quarto-1.6.42/bin/quarto ~/.local/bin/quarto
```

Now add this line to your `~/.bashrc` so that the PATH variable is updated every time you login:

```
export PATH="$PATH:~/.local/bin"
```

Now when you type `quarto check` it should give the same output.

## Persistent sessions

Sometimes you just need to keep a terminal session running, and prevent it from being interrupted even if you get disconnected from the SSH session. We're going to use `tmux` as an example of how to do this. To illustrate:

1. Run `tmux` in your remote Terminal window. This will start a new persistent session
2. Start an R session (type `R`) and run an R command (e.g. `a <- 1:10`).
3. Now close your VSCode window - oh no we've disconnected from our R session!
4. Open a new `bc4` session in VSCode
5. Let's re-attach our persistent session: `tmux a`. You should see that we're back where we left off, that session has continued uninterrupted.
6. To detach the session and get back to the normal Terminal press `ctrl+b,d` - like press `ctrl+b`, then let go of the `ctrl` and just press the `d`. You should now be outside of the tmux session. 
7. You can have multiple sessions, and list all of them with `tumx ls`
8. To end a session just type `exit` when you're inside the session (you'll have to exit R first - `q()`).

**IMPORTANT NOTE:** There are four login nodes for bc4. When you login to `bc4login.acrc.bris.ac.uk` you are assigned to a login node at random. Therefore if your tmux session was started on `bc4login1`, and you next login to `bc4login2`, you won't see your tmux session!

Within bc4 you can ssh to different nodes simply, with e.g. `ssh bc4login1`. Or you could modify your local `.ssh/config` file to always login to `bc4login1.acrc.bris.ac.uk` instead of `bc4login.acrc.bris.ac.uk`, by changing the entry in the `HOSTNAME` line.

### Interactive worker nodes on bc4

Persistent sessions are particularly useful if you are trying to run an interactive job on the bc4 worker nodes. Let's give this a go e.g.:

Enter a tmux session

```
tmux
```

Submit an interactive job

```
srun --partition=mrcieu,cpu --account=smed001801 --mem=10GB --time=12:00:00 --cpus-per-task=10 --pty bash -i
```

Now if you disconnect you can always re-attach to the tmux session.

Tip: You may wish to add this command as an alias in your `~/.bashrc` file e.g.

```
alias interactive_node="srun --partition=mrcieu,cpu --account=smed001801 --mem=10GB --time=12:00:00 --cpus-per-task=10 --pty bash -i"
```

Now you'll be able to run the command by just running `interactive_node`.

## R extension

Though VSCode is technically a text editor, it starts to behave more like an IDE once you install language-specific extensions. 

In the `example-project` VSCode remote window, do the following:

1. Install the R extension for VSCode.
2. Install this R package in R: `install.packages("languageserver")`
2. Create a file in our `example-project` - e.g. `code example.R`
3. Create a function in the file, e.g. 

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
```

Now if you try using this function e.g. start typing `calculate_factorial(20)`, you'll notice 'intellisense' kicking in, suggesting how to autocomplete your typing.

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

Our `example.R` file has a `calculate_factorial` function which, *tragically*, has a bug in it. To use the debugger to examine what's going wrong:

1. Place a breakpoint at the line where `for (i in 1:n-1) {` is written. 
2. Click the Debugger icon and click 'Run and Debug'
3. The script starts to run, but it stops at the breakpoint. The "Variables" panel shows the values of all variables at this point in the code. At this point `i = 0`.
4. Click the 'Step over' button on the top right of the editor. It will progress the code to the next step of its execution sequence.
5. Keep clicking it and you will see the variables changing. 

The problem is that `i = 0` at the beginning, so `result * i` will be 0 also. All subsequent values of `result * i` will be 0.

Fix the function by replacing the `for` loop command to be `for (i in 2:n) {`. Try running the debugger again to see how the values change this time.

## A note about AI

One of the primary emerging use cases for large language models is to improve programming. VSCode has features to include LLMs to be able to look at your code directly and try to understand any line of code in the broader context of the repository.

These large language models can be highly effective but they also come with some clear dangers. We are still thinking about how to best incorporate AI into our scientific programming work, but initial thoughts:

1. Use them to help with routine tasks. The safest way to use them is where they are speeding up the output that you would have created anyway.
2. Don't take any of the code that it proposes without checking it!
3. Asking it to solve problems that you are unable to solve might work if it's the type of problem that is already routine. But if it's a novel problem, don't expect too much sense from it.

These guidelines are likely to change, as this is a rapidly evolving area!

