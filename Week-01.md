## C programming

## 





## Extra notes

### connecting to ash using public key

You can connect to the UNIX server without entering your password every time if you set up a public/private key pair. It's a simple example of public-key cryptography in action, if you have heard of it: you put your public key on the server, and the server will let you connect if you can show the corresponding private key. 

If you are using PuTTy, I'm sorry, I don't know a fast way to do this, but you follow the instructions here: [setting up ssh key on windows](https://www.ssh.com/ssh/putty/windows/puttygen)

If you are using a mac or a linux, then type the following: [generating your ssh key](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-mac-os-x)

The steps are as follows:

1. Generate ssh key pair:
    ```
    ssh-keygen
    ```
2. Test