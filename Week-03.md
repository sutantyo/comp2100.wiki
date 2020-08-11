### Question 1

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
  struct time t2 = {11,31,53,924,1};

  printf("%u:%u:%u.%u ",t.h,t.m,t.s,t.ms);
  if (t.am)
    printf("am\n");
  else
    printf("pm\n");
}
```

#### Alignment
The following struct takes 8 bytes
```
typedef struct time {
  char h;
  char m;
  char s;
  short ms;
  char am;
} Time;
```
The following struct takes 6 bytes
```
typedef struct time {
  char h;
  char m;
  char s;
  char am;
  short ms;
} Time;
```

### Bit field
The following struct takes 4 bytes
```
typedef struct time {
  unsigned int h : 4;
  unsigned int m : 6;
  unsigned int s : 6;
  unsigned int ms: 10;
  unsigned int am: 1;
} Time;
```

The following struct takes 8 bytes
```
typedef struct time {
  unsigned int h : 4;
  unsigned int m : 6;
  unsigned int s : 6;
  unsigned int ms: 10;
  unsigned int am: 7;
} Time;
```

### Question 2

A *wrong* declaration of a struct with inner struct:
```
typedef struct student{
  unsigned int id;
  char name[50];
  int units;
  float gpa;
  struct unit{
      char code[9];
      char name[20];
      int marks;
  };
} Student;
```
Assuming you fix the mistake in the above declaration, you can initalise the struct as follows:
```
Student a = {12345678,"John Citizen", '0', 5.5, {"comp202", "systems programming", 5} };
```

```
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

typedef struct unit{
  char code[8];
  char unitname[50];
} Unit;

typedef struct student{
  unsigned id;
  char name[50];
  char no_units;
  Unit student_unit[2];
} Student;

int main(int argc, char* argv[]){

  Unit a1 = {"comp202","systems programming"};
  Unit a2 = {"comp333","algorithm"};

  Student b = {12345678,"John Citizen", 3, {a1,a2}};

  printf("unit code: %s\n", b.student_unit[0].code);
  printf("unit code: %s\n", b.student_unit[1].code);

}
```

### File I/O
```
#include<stdio.h>

int main(int argc, char* argv[]){

  FILE* in = fopen("in.1","rb");

  char ch = fgetc(in);
  while(ch != EOF){
    printf("%c", ch);
    ch = fgetc(in);
  }
}
```

```

#include<stdio.h>

int main(int argc, char* argv[]){

  printf("%u\n",argc);

  FILE* infile = fopen(argv[1],"rb");
  if (!infile)
    puts("file not found");

  char ch = fgetc(infile);
  while (!feof(infile)){
    printf("%c",ch);
    ch = fgetc(infile);
  }

  /*
  while (!feof(infile)){
    char ch = fgetc(infile);
    if (feof(infile)) break;
    printf("%c",ch);
  }
  */
}
```