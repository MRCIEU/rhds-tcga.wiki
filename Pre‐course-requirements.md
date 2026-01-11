Hello, welcome to the course! 

Before it starts we need you to get some things setup on your computer.

1. Install required software
2. Setup a GitHub account
3. Create SSH keys
4. Add your SSH key to your GitHub account
5. Send verification that you've done this

This should be quite a fast process, but we have arranged for some drop in sessions in case you need some help.

## 1. Install required software

### Visual Studio Code

You will need to install Visual Studio Code (https://code.visualstudio.com/). Use the default options during the installation.

### Command line tools

We need command line tools such as `ssh`, `git` and various other linux commands. 

#### Windows

The easiest way to get Windows working as we need it is to install Git Bash (https://git-scm.com/install/windows). It will ask you to make many choices during the installation - just accept the default choice in all cases unless you have a specific reason not to.

#### Mac

Check if you have command line tools already installed.

1. Open the `Terminal` app
2. Type the following command: `xcode-select -p`

If the output is an error, we need to install the command line tools. Run:

```
xcode-select --install
```

After that is complete, `xcode-select -p` should return something that looks like:

```
/Library/Developer/CommandLineTools
```

## 2. Setup a GitHub account

1. Go to https://github.com/ and follow the instructions to create a free account if you don't have one already. 
2. Sign in to your GitHub account


## 3. Create SSH keys

1. Open a new VSCode window and open a Terminal by clicking `Terminal -> New terminal` in the top menu bar.
2. On Windows it may open a Powershell terminal. We need to open a Git Bash terminal instead - click the down arrow next to the `+` and select Git Bash

<img width="1416" height="404" alt="image" src="https://github.com/user-attachments/assets/4d27cdcf-6591-4a9d-bd77-aba5dd619776" />

3. In the terminal, type:

   ```
   ssh-keygen -t ed25519 -C <your email address>
   ```

   - It will ask you for the location to create the key, press `enter`
   - It will ask you for a passphrase, this can be empty so just press `enter` twice

4. You have now created an SSH key pair. This is two files, a 
   - **public** key e.g. `/c/Users/yourname/.ssh/id_ed25519.pub`
   - **private** key e.g. `/c/Users/yourname/.ssh/id_ed25519`

   You should not share the private key with others, it is like a password. You can share the public key, this is used to encode messages being sent to you. When you receive those messages, only your private key can decode them.

5. You now need to add the **private** key to an ssh agent on your computer, which monitors for incoming SSH messages.

   Type:

   ```
   eval $(ssh-agent)
   ssh-add /c/Users/yourname/.ssh/id_ed25519
   ```

   (Though of course replace the path to be correct for your computer). 


## 4. Add your SSH key to your GitHub account

Verify that your key has been added with:

```
ssh-add -L
```

It should display a long string - this is actually your **public key**. We are now going to add this to our Github account.

1. Go to https://github.com and login
2. Click on your user profile in the top right and then `Settings`


