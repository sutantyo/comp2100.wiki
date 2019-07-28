## Workshop activities:

Objectives:
1. Connect to the UNIX server (either `ash` or `iceberg`)
2. Learn basic UNIX commands
3. Write a basic C program

The workshop notes are on iLearn ([link](https://ilearn.mq.edu.au/pluginfile.php/5738057/mod_resource/content/2/Workshop%201%20Getting%20Started.pdf)).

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

I also highly recommend http://overthewire.org/wargames/bandit/ for a fun UNIX exercise

## Writing your C code

I personally prefer to just connect to the server and work directly there. However, you have the option of using what is called an SFTP clients. These clients will connect to the UNIX server and then open it up as a folder (I will demonstrate this in class). You can then access the files from your local OS, e.g. use whatever text editor you are used to, and the client should update the file if you make any changes.

For Windows you can use WinSCP and for Mac you can use Cyberduck. I personally use Transmit, but I think it's a pay-app now (it used to be free for students). Note that you still need to connect to the UNIX server in order to compile and run your program. 

If you want to work directly on the server, you can use `nano` or `pico` as a text editor. I personally use a text editor called `vim`, which is very useful if you want to be a programmer. I have some notes about `vim` below. 

## Extra notes

### vim

To edit a file on the server, I strongly recommend learning vim since I think it is a great text editor. However, it does have a steep learning curve. I wrote a set of slides here: https://slides.com/sutantyo/vim#/ with all the commands that I used (it's actually not a lot), and would be happy to talk about it if you are interested.

Here are the basic commands that you need to master:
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

If you are using PuTTy, I'm sorry, I don't know a fast way to do this, but you can follow the instructions here: [setting up ssh key on windows](https://www.ssh.com/ssh/putty/windows/puttygen)

If you are using a mac or a linux, then we will use the following guide: [generating your ssh key](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-mac-os-x)

The steps are as follows:

1. Generate ssh key pair. You can leave the passphrase empty, otherwise you'll get asked for it every time you use the key (it's up to you, choose between security vs convenience)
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
