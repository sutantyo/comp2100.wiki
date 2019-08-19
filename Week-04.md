### Pointer basics

```
  int i = 50;
  int* p = &i;

  // print the value
  printf("%d\n",i);
  printf("%d\n",*p);

  // print the address of i
  printf("%p\n", &i);
  printf("%p\n", p);

  // print the address of p
  printf("%p\n", &p);
```

```

struct student{
  char name[50];
  char address[100];
};

int main(int argc, char* argv[]){

  struct student a_student = {"John","Comp202"};
  struct student *x = &a_student;

  printf("%lu\n",sizeof(struct student));
  printf("%p\n",x);
  printf("%p\n",x+1); // 150 bytes

}
```
```

int main(int argc, char* argv[]){

  int arr[] = {70,75,80,85,90};
  int* p = arr;

  printf("%d\n",p[0]);
  printf("%d\n",*p);
  printf("%d\n",*p+1); // MISTAKE
  printf("%d\n",*(p+2));


}
```

```
int main(int argc, char* argv[]){

  // you can do this, but don't
  // int i = 5, j = 10, *p = &i, *q = p;

  int i = 5;
  int j = 10;

  int* p = &i;// people say p points to i
              // ok to be people

  int* q = p; // people say q points to p
              // don't be people

  p = &j;     // if you said q points to p
              // then does q point to j now?
              // don't be people

  printf("%d\n",*q);  // you will see 5

}
```

### Declaring an array of string, contiguous block
```
int[][6] = { "hello", "world", "how", "are", "you" };
```


### Declaring an array of char pointers


### Program parameters

```

int main(int argc, char** argv){

   if (argc < 3){
     printf("Please provide mode and filename");
     exit(0);
   }
   
  
}