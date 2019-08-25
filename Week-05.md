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