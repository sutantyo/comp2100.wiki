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