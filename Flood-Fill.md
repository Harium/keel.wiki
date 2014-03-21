Flood Fill is the formal name of the "Paint Bucket Algorithm".

##### How it works:
This implementation of [FloodFill](https://github.com/yuripourre/e-motion/blob/master/E-Motion/src/br/com/etyllica/motion/filter/search/FloodFillSearch.java) starts in the first pixel of the target image looking the neighbors for candidate pixels this version only search for up, down, left and right neighboors, it could look each of the eight neighbors.

The natural way of doing this algorithm is using some recursive method to search all neighbors, if you are using a "not so powerful" device you can use all of it's memory (called [Stack Overflow](http://en.wikipedia.org/wiki/Stack_overflow)). I am using a queue to avoid this problem.

##### Usage:

##### Example:

##### Illustration:
![Flood Fill Animation](http://upload.wikimedia.org/wikipedia/commons/7/7e/Recursive_Flood_Fill_4_%28aka%29.gif)

This is a 4-direction Flood Fill animation extracted from [wikipedia](http://upload.wikimedia.org/wikipedia/commons/7/7e/Recursive_Flood_Fill_4_%28aka%29.gif)

##### Application:
Flood Fill is used in [Etyllic-Paint](https://github.com/yuripourre/etyllic-paint) to paint a region with bucket tool.