## Big Endian and Little Endian

I always mess this up, so this is mostly a reminder for myself. Suppose we have an integer `0x12345678`
which when split up into single-bytes are `0x12`, `0x34`, `0x56`, and `0x78`.

Big endian system is the more natural one, because we write things left to right. We store the most significant byte first. It means that the end is ... SMALL. Little endian system is the other way around, i.e. we store the least significant byte first, which means that the end is BIG!

![](https://i.imgur.com/k1j3MKe.png)

The above picture was taken from: https://thebittheories.com/little-endian-vs-big-endian-b4046c63e1f2, which contains a nice description of big vs little endian. More importantly, it gave me the idea to do the following two pictures:

### Big Endian
![Big Endian](https://i.imgur.com/l5Q718s.png)

### Little Endian 
![Little Endian](https://i.imgur.com/dMLQeof.png)

So, if Big Endian feels more natural, why would you use Little Endian?

