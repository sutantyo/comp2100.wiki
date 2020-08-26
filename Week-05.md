### Deallocating memory

```
void free_array(char** a, int n){
  int i;
  assert(a);
  for(i=0; i <n; i++){
    if(a[i])
      free(a[i]);
  }
  free(a);
}
```
### Array of pointers
```

  int d[100];
  int* a[100];

  for (int i = 0; i < 100; i ++){
    a[i] = &d[i];
  }

  // now you can do this
  *a[10] = 100;
  *a[11] = 100;
  *a[12] = 100;
  *a[13] = 100;

  printf("a[0] is %p\n",a[0]);
  printf("d is %p\n",d);
  printf("a[10] is %p\n",a[10]);
  printf("a[11] is %p\n",a[11]);
  printf("&d[11] is %p\n",&d[11]);
```

### Passing an array into another function
```
struct student{
  char name[50];
};

// function takes in a pointer to pointers (i.e. an array
// of pointers
// can also take a void*, i.e. general address

//void f(struct student** q){
void f(void* q){
  printf("%p\n",q);

  //struct student** p = (struct student**) q;
  struct student* arr2 = * ((struct student**) q + 1);

  strcpy(arr2[1].name,"Homer");
  strcpy((*(arr2+1)).name,"Homer");
}

int main(int argc, char* argv[]){

  // make 3 arrays
  struct student arr1[100]; 
  struct student arr2[100];
  struct student arr3[100];

  // barr is an array of arrays
  struct student* barr[100];
  barr[0] = arr1;
  barr[1] = arr2;
  barr[2] = arr3;

  // set 1st and 2nd element of the 2nd array to John and Jack
  strcpy(arr2[0].name,"John");
  strcpy(arr2[1].name,"Jack");
  
  // pass the array of arrays to function f 
  f(barr);
  // print the 2nd element of the 2nd array (which should change)
  printf("%s\n",arr2[1].name);
}
```

## Sorting Array of String

```
static int cmpStrings(const void *p1, const void *p2){

  char* c = *(char**) p1;
  char* d = *(char**) p2;
  return strcmp(c,d);

}

int main(int argc, char* argv[]){

  int size = 0;
  int max_size = 5;

  /* make array of char */
  char buf[256];
  char **a = (char**) malloc(max_size*sizeof(char *));

  while((scanf("%s",buf)) == 1){
    printf("%p\n",a);
    a[size] = malloc(256);
    strcpy(a[size],buf);
    size++;
    if (size >= max_size){
      max_size = max_size+10;
      printf("%d\n",max_size);
      a = (char**) realloc(a,max_size*sizeof(char*));
      puts("reallocated");
      printf("%p\n",a);
    }
  }
  
   qsort(a,size,sizeof(char*),cmpStrings);
   // now try printing it
 }
```