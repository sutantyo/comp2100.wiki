## gdb

You are going to learn what gdb is in the coming weeks, but since we are not doing anything much this week, I thought I get you started. I strongly recommend that you use [gdb dashboard](https://github.com/cyrus-and/gdb-dashboard), which can be installed by just changing your gdbinit file:
```
wget -P ~ git.io/.gdbinit
```
You should also arm yourself with a gdb cheat sheet, like this one: https://darkdust.net/files/GDB%20Cheat%20Sheet.pdf

To play around gdb, go make a simple C program, compile it using the -g option, and then run it from gdb:
```
gcc -g file.c filename
gdb filename
```

I'm going to demonstrate a few things you can do during the tutorial.

### Displaying into another terminal window

To export a window to another terminal (putty window): open up another ssh connection to the server, then type `tty` to get the terminal number (you will see something like `/dev/pts/7`), then from gdb, type:
```
dashboard assembly -output /dev/ttys001
```
You can type `dashboard assembly -style context 20` to increase the number of lines you see.

The available modules are assembly, history, memory, registers, source, stack, threads, and expressions. You probably will only care about assembly, registers, and source (for now).

### Tutorial question

This is the code from last year's tutorial question. If you miss some arguments when you run it, it's going to give you a segmentation fault (can you see why). 

```
#include <stdio.h>
#include <stdlib.h>

int q(int z[]){
  int n = z[0];
  int i;
  int s = 0;
  for(i = 1; i <= n; i++)
    s += z[i];
  z[i] = s;
  return s / n;
}

int main(int argc, char *argv[]){

  int a = 456;
  int b[] = {3, 23, 95, 10};
  int c[] = {76, 77, 78, 79};
  int d = atoi(argv[1]); // converts a string to an int
  int e = atoi(argv[2]);
  int f = atoi(argv[3]);

  b[0] = d;
  b[e] = f;

  int h = q(b);
  printf("a = %d\n", a);
  printf("h = %d\n", h);
  printf("c = %d\n", c[0]);
}
```
You can use gdb to run this:
```
gdb ./a.out

# then inside gdb:
breakpoint main
run 2 3 4
```