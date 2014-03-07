Flood Fill is the formal name of the "Paint Bucket Algorithm", I used this algorithm in [Etyllic-Paint](https://github.com/yuripourre/etyllic-paint).

##### How it works:
This implementation of [FloodFill](https://github.com/yuripourre/e-motion/blob/master/E-Motion/src/br/com/etyllica/motion/filter/search/FloodFillSearch.java) starts in the first pixel of the target image looking the neighbors for candidate pixels.

The natural way of doing this algorithm is using some recursive method to search all neighbors, if you are using a "not so powerful" device you can use all of it's memory (called [Stack Overflow](http://en.wikipedia.org/wiki/Stack_overflow)). I am using a queue to avoid this problem.

##### Usage:

##### Example:

##### Illustration:

##### Application:
Flood Fill is used to find colored regions.

