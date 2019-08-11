```
#include<stdlib.h>
#include<string.h>

typedef struct time {
  char h;
  char m;
  char s;
  short ms;
  char am;
} Time;
//typedef struct time Time;

int main(int argc, char* argv[]){
  Time t = {11,31,53,924,1};

  printf("%u:%u:%u.%u ",t.h,t.m,t.s,t.ms);
  if (t.am)
    printf("am\n");
  else
    printf("pm\n");
}
```