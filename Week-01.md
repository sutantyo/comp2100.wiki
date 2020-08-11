## Workshop activities:

Objectives:
1. Connect to the UNIX server (either `ash` or `iceberg`)
2. Learn basic UNIX commands
3. Write a basic C program

*Note that these wiki notes are my personal notes and they do NOT substitute the materials that are 
made available to you on the iLearn page. These are only supplemental notes.*
The workshop notes on iLearn for this week ([can be found here](https://ilearn.mq.edu.au/pluginfile.php/5738057/mod_resource/content/2/Workshop%201%20Getting%20Started.pdf)).

## Connecting to the UNIX server

If you are using a Mac, DO NOT USE PUTTY as instructed in the workshop notes. Instead, there is a document under Section 2: Lab (Practical) Assignment Support Notes. There are two documents, ["Comp202 from Windows"](https://ilearn.mq.edu.au/pluginfile.php/5737967/mod_resource/content/2/COMP202%20from%20Windows.pdf) and ["Comp202 from Mac OSX"](https://ilearn.mq.edu.au/pluginfile.php/5737968/mod_resource/content/2/COMP202%20from%20Mac%20OSX.pdf) which you can follow.

## UNIX commands

The workshop notes recommend that you follow the tutorial on [http://www.ee.surrey.ac.uk/Teaching/Unix/](http://www.ee.surrey.ac.uk/Teaching/Unix/) (and you probably should).

Here are the basic commands that I think you should master:
```
cd dirname -- go to directory dirname
cd .       -- go to current directory (i.e. useless)
cd ..      -- go up one directory
cd ~       -- go to home directory
cd -       -- go to previous directory
mkdir      -- make a directory
rmdir      -- remove a directory
cat        -- output a (hopefully text) file
ls         -- list files in the directory
ctrl+l     -- clear the screen
ctrl+c     -- cancel a running program
ctrl+d     -- (does something, ask me in class)
```
Note also that you can use 'tab' for auto-completion and up and down arrow to look at your command history (I'll explain this in class ... ask me if I forget!)

Here is a few more that you should know well, eventually:
```
mv         -- move a file
cp         -- copy a file
pwd        -- print (show) working directory, i.e. where am i
whoami     -- who you are
man        -- open manual
```  

Here are some harder ones for later:
```
find 
grep
input/output redirection (< , >) and pipe ( | )
```

I also highly recommend http://overthewire.org/wargames/bandit/ for a fun UNIX exercise

## Writing your C code

You need to understand how UNIX works because you will be doing the majority of your work on the UNIX server (ash or iceberg). More will be made clear as we progress in the semester. 
It is thus recommended that you compile your C code on the server to ensure that it can be run properly.
This means you have to actually have the source code on the server.

I personally prefer to just connect to the server and work directly there, because it is much simpler.
However, if you are working for the university labs, where you have access to the H: drive (your personal
drive), then whatever files you put there also exists on the server. In fact
all your files are actually stored on the UNIX server, and the Windows machine in the computer labs 
are configured to load your folder on the UNIX server as a Windows drive. 
If you are working from the university, you can simply create a file anywhere on your H: drive, 
and then edit it (in Windows) with whatever text editor is available (notepad or notepad++).

If you are working from home, obviously you do not have access to the H: drive (unless you do something
fancy), but you have the option of using what is called an SFTP clients. These clients will connect to the UNIX server and then open it up as a folder, where you can then access the files directly (the SFTP clients should
handle the synchronisation). 

For Windows you can use WinSCP and for Mac you can use Cyberduck. I personally use Transmit, but I think it's a pay-app now (it used to be free for students). Note that you still need to connect to the UNIX server in order to compile and run your program. 

If you want to work directly on the server, you can use `nano` or `pico` as a text editor. I personally use a text editor called `vim`, which is a very popular text editor. I have some notes about `vim` below. 

## Extra notes

### vim

To edit a file on the server, I strongly recommend learning vim since I think it is a great text editor. However, it does have a steep learning curve. I wrote a set of slides here: https://slides.com/sutantyo/vim#/ with all the commands that I used (it's actually not a lot), and would be happy to talk about it if you are interested.

Note that vim is not just a text editor that you can only use on a UNIX server. I primarily work with Atom, 
and I use vim eclipse. My copy of Eclipse has vim plugin installed, and IntelliJ comes standard with vim 
(you just tick a box if you want to enable it). vim is not just a text editor, it is a text input system!

Here are the basic commands that will get you started. I will demonstrate these in class, so they
are just here for reference (i.e. I'm not going to explain how vim works on a wiki page ...)
```
esc and i (to switch modes)
h,j,k,l (movements) - imho the HARDEST part of learning vim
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

### Connecting to ash using public key

Here is something a bit more advanced.

You can connect to the UNIX server without entering your password if you set up a public/private key pair. If you have heard of public-key cryptography, then this here is exactly that: you put your public key on the server, and later on the server will let you connect only if you can show the corresponding private key. 



If you are using a mac or a linux, then this is based on the following guide (which you can refer to in case what I write here doesn't work): [generating your ssh key](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-mac-os-x). 

If you are using windows, the steps are similar on the server side, but you have to do something different on the Windows computer.
If you are using PuTTy, I'm sorry, I don't know a fast way to do this, but you can follow the instructions here: [setting up ssh key on windows](https://www.ssh.com/ssh/putty/windows/puttygen).

The steps are as follows:

1. **Windows and Mac**: Generate ssh key pair. You can leave the passphrase empty, otherwise you'll get asked for it every time you use the key (it's up to you, choose between security vs convenience). 
    ```
    $ ssh-keygen -t rsa
    Generating public/private rsa key pair.
    Enter file in which to save the key (default filename):
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:
    ```
    Be careful not to overwrite any existing file, in case you need it. The default file name is going to be 
    `id_rsa`, inside your `~/.ssh` directory on Mac, and in the `.ssh` directory in your user directory in Windows 
    (usually `C:\Users\yourusername\.ssh`).  
    If you called the file `filename`, then two files will be generated: `filename` and `filename.pub`. 
    Obviously the second file is the public key.

2. **Windows and Mac**: Now we need to set up things server-side. Connect to ash, then create a .ssh directory (if it's not already there):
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

3. **Mac**: Now back on your computer, add the key to your keychain:
    ```
    ssh-add <your private key file>
    ```
    You should be able to connect to ash using
    ```
    ssh username@ash.science.mq.edu.au
    ```
    You can also alias this so that you only type one word to connect to the server. 
    If they don't already exist, create either .zshrc (if you're on a new mac using Z-shell) or .bashrc in your home directory (i.e cd ~). 
    Put this line in there:
    ```
    alias ash username@ash.science.mq.edu.au
    ```
    and restart the terminal app. Now, every time you type ash, it will connect you to the server using the key.

3. **Window**: I can't seem to get ssh-add to automatically work on Windows, so you have to do extra work. 
    The command to connect is
    ```
    ssh -i keyname username@ash.science.mq.edu.au
    ```
    where keyname is the name of the file containing your private key (the one you generated earlier). To make a one-word command to connect, 
    you need to create a .bat file in one of the windows executable paths. I chose C:\Windows, but to do this you need to run CMD with 
    admin permission. Simply go to C:\Windows and create a file ash.bat with the above line, and from now on, whenever you type ash 
    on the command prompt, you'll connect to the server. You can create a file using the command:
    ```
    copy con ash.bat
    ```
    type in the ssh line in it, and then press ctrl+z and enter to finish.