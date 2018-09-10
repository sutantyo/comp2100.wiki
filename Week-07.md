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