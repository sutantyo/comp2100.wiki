## Big Endian and Little Endian

I always mess this up, so this is mostly a reminder for myself. Suppose we have an integer `0x01234567`
which when split up into single-bytes are `0x01`, `0x23`, `0x45`, and `0x67`.

Big endian system is the more natural one, because we write things left to right. We store the most significant byte first. It means that the end is ... SMALL. Little endian system is the other way around, i.e. we store the least significant byte first, which means that the end is BIG!

![](https://i.imgur.com/k1j3MKe.png)

The above picture was taken from: https://thebittheories.com/little-endian-vs-big-endian-b4046c63e1f2, which contains a nice description of big vs little endian. More importantly, it gave me the idea to do the following two pictures:

### Big Endian
![Big Endian](https://i.imgur.com/l5Q718s.png)

### Little Endian 
![Little Endian](https://i.imgur.com/dMLQeof.png)

So, if Big Endian feels more natural, why would you use Little Endian?

## Hexdump

You can use `od`, `hexdump`, or some online editor (e.g https://hexed.it/?hl=en). What I normally use is `xxd`, so
here is the command I normally use:

```
xxd -c 1 test.bin
```
### Output:
```
00000000: 7b  {
00000001: 40  @
00000002: 65  e
00000003: 76  v
00000004: 65  e
00000005: 6e  n
00000006: 74  t
00000007: 00  .
```
The option `-c` tells xxd how many columns to use (try `-c 2` etc). 















