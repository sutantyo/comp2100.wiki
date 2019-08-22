### Pointer basics

```
  int i = 50;
  int* p = &i;
  int** q = &p; // pointer to a pointer

  // print the value
  printf("%d\n",i);
  printf("%d\n",*p);
  printf("%d\n",*(*q));  // or **q
  
  // print the address of i
  printf("%p\n", &i);
  printf("%p\n", p);
  printf("%p\n", *q);

  // print the address of p
  printf("%p\n", &p);
  printf("%p\n", q);
```

### Pointer to a struct 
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
### Pointers and arrays

```
int main(int argc, char* argv[]){

  int arr[] = {65,70,75,80};
  int* p = arr;
  char* q = arr;

  printf("%p\n",&arr[0]);
  printf("%p\n",arr);
  printf("%p\n",p);
  printf("%p\n",q);

  printf("%p\n",&arr[1]);
  printf("%p\n",arr+1);
  printf("%p\n",p+1);
  printf("%p\n",q+1);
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

### Declaring an array of string, contiguous block vs declaring an array of char pointers

```
int main(int argc, char* argv[]){

  // array of strings
  char s[][100] = { "hello",
      "world",
      "how",
      "hereisosmereallylongaweltijhawl;ealkawl;kejrha",
      "you" };

  printf("%lu\n",sizeof(s));

  char a[] = "hello";
  char* b = "world";
  char c[] = {'h','o','w'};
  // char* d = {'a','r','e'};  // no can do
  char* d = "hereisosmereallylongaweltijhawl;ealkawl;kejrha";
  char* e = "you";

  char* ss[] = {a,b,c,d,e};

  printf("%lu\n",sizeof(ss));
  printf("%s\n",ss[0]);
  printf("%s\n",ss[1]);
  printf("%s\n",ss[2]);
  printf("%s\n",ss[3]);
  printf("%s\n",ss[4]);
}
```
### Program parameters

```

int main(int argc, char** argv){

   if (argc < 3){
     printf("Please provide mode and filename");
     exit(0);
   }
   
  
}
```

### malloc

```
typedef struct student {
  char name[50];
  char subject[100];
  int id;
} Student;

int main(int argc, char* argv[]){
   
  // make a struct
  struct student a = {"Alvin", "Chipmunks", 50};
  
  // make a pointer to that struct
  struct student* p;
  p = &a;

  // you can either use p or a to access the struct members:
  printf("%s\n",a.name);
  printf("%s\n",(*p).name);
  printf("%s\n",p->name);

  // array of structs 
  Student arr[100];
  // check out the size
  printf("%lu\n",sizeof(arr));

  // arr[0] is empty, but it's allocated to contain struct data, 
  // so we can just move the data over
  strcpy(arr[0].name,"John");
  strcpy(arr[0].subject,"Comp202");
  arr[0].id = 500;

  // array of pointers
  Student* arr2[100];
  // check out the size
  printf("%lu\n",sizeof(arr2));

  // arr2[0] is empty, so you cannot just put struct data there
  // since right now no memory has been allocated to contain the 
  // struct data
  // if you allocate memory for a struct, you can give that address to 
  // arr2[0], but right now, trying to do something like arr[0]->id = 500 
  // like above will result in an error
  // MAKE SURE YOU UNDERSTAND WHY THIS IS!!!

  // allocate memory first
  arr2[0] = (Student*) malloc(1 * sizeof(Student*));
  
  // now it works like above
  strcpy((*arr2[0]).name,"John");
  strcpy(arr2[0]->subject,"Comp202");
  arr2[0]->id = 500;

  printf("%s\n",arr2[0]->subject);
}
```

