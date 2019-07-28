## Workshop activities:

Objectives:
1. Connect to the UNIX server (either `ash` or `iceberg`)
2. Learn basic UNIX commands
3. Write a basic C program

The workshop notes are on iLearn ([link](https://ilearn.mq.edu.au/pluginfile.php/5738057/mod_resource/content/2/Workshop%201%20Getting%20Started.pdf)).

## Connecting to the UNIX server

If you are using a Mac, DO NOT USE PUTTY as instructed in the workshop notes. Instead, there is a document under Section 2: Lab (Practical) Assignment Support Notes. There are two documents, ["Comp202 from Windows"](https://ilearn.mq.edu.au/pluginfile.php/5737967/mod_resource/content/2/COMP202%20from%20Windows.pdf) and ["Comp202 from Mac OSX"](https://ilearn.mq.edu.au/pluginfile.php/5737968/mod_resource/content/2/COMP202%20from%20Mac%20OSX.pdf).

 open up the `terminal` app  call `ssh` from there.. If you're using Windows 10 Anniversary, I would recommend installing Ubuntu ([check out this guide for example](https://www.omgubuntu.co.uk/2016/08/enable-bash-windows-10-anniversary-update)).

## UNIX commands

The workshop notes recommend that you follow the tutorial on [http://www.ee.surrey.ac.uk/Teaching/Unix/](http://www.ee.surrey.ac.uk/Teaching/Unix/) (and you probably should).

Here are the basic commands that I think you should master:
```
cd dirname -- go to directory dirname
cd .       -- go to current directory (i.e. useless)
cd ..      -- go up one directory
cd ~       -- go to home directory
ls         -- list files
pwd        -- print (show) working directory
whoami     -- who you are
man        -- open manual
mv         -- move a file
cp         -- copy a file
mkdir      -- make a directory
rmdir      -- remove a directory
cat        -- output a (hopefully text) file
```  

Here are some harder ones for later:
```
find 
grep
input/output redirection (< , >) and pipe ( | )
```

You can also use http://overthewire.org/wargames/bandit/ for extra UNIX exercise

## Writing your C code

I personally prefer to just write things on the server, since you won't be writing large files (or multiple files). However, you can also use WinSCP (Windows) or Cyberduck (Mac). I use Transmit on Mac ($45 though!). So these are are what you call SFTP clients, i.e. transferring files using SSH. 

If you want to work directly on the server, you can use nano or pico, or if you're actually going to be a programmer, learn vim (see extra notes below).

## Extra notes

### vim

To edit a file, I recommend learning vim, but it does have a steep learning curve. I wrote a set of slides here: https://slides.com/sutantyo/vim#/ with all the commands that I used (it's actually not a lot). 
```
esc and i (to switch modes)
h,j,k,l (movements)
:q (to quit)
:w (to write)
:wq (to write then quit)
% (move cursor to corresponding bracket)
dd (delete line)
yy (copy line)
p (paste whatever is i the buffer)
gg (go to first line, see below)

u undo
ctrl+r redo

o and O (insert line after/before current line)
^ or 0 (go to start of line)
$ (go to end of line)

You can combine numbers with a command to repeat the command multiple times, 
e.g. 5gg would go to line 5, and 3dd would delete 3 lines. 

/ followed by a string will search for that string, 
e.g /sam searches for sam in the document. You can also use regex 
(which makes vim very powerful).
```

### connecting to ash using public key

Here is something a bit more advanced.

You can connect to the UNIX server without entering your password every time if you set up a public/private key pair. It's a simple example of public-key cryptography in action, if you have heard of it: you put your public key on the server, and the server will let you connect if you can show the corresponding private key. 

If you are using PuTTy, I'm sorry, I don't know a fast way to do this, but you can follow the instructions here: [setting up ssh key on windows](https://www.ssh.com/ssh/putty/windows/puttygen)

If you are using a mac or a linux, then type the following: [generating your ssh key](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-mac-os-x)

The steps are as follows:

1. Generate ssh key pair. You can leave the passphrase empty, otherwise you'll get asked for it every time you use  the key (it's up to you, choose between security vs convenience)
    ```
    $ ssh-keygen -t rsa
    Generating public/private rsa key pair.
    Enter file in which to save the key (default filename):
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:
    ```
    Be careful not to overwrite any existing file, in case you need it. The default file name is going to be 
    `id_rsa`, inside your `.ssh` directory.
    If you called the file `filename`, then two files will be generated: `filename` and `filename.pub`. 
    Obviously the second file is the public key.
2. Now we need to set up things server-side. Connect to ash, then create a .ssh directory (if it's not already there):
    ```
    cd ~
    mkdir .ssh
    chmod 700 .ssh
    ```
    (you will learn what chmod does in the coming weeks.)
    ```
    cd ~/.ssh
    touch authorized_keys
    chmod 600 authorized_keys
    ```
    then open the file `authorized_keys`, open your public key file, and copy and paste the contents there.
3. Now back on your computer, add the key to your keychain:
    ```
    ssh-add <your private key file>
    ```
    You should be able to connect to ash using
    ```
    ssh username@ash.science.mq.edu.au
    ```
