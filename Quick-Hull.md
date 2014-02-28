Quick Hull is a well-known algorithm to envelope a set of points.

From [wikipedia](http://en.wikipedia.org/wiki/QuickHull): It uses a [divide and conquer](http://en.wikipedia.org/wiki/Divide_and_conquer_algorithm) approach similar to that of QuickSort, which its name derives from. Its average case complexity is considered to be O(n * log(n)), whereas in the worst case it takes O(n2) (quadratic).

##### Usage:

```
    QuickHullModifier quickHullModifier = new QuickHullModifier();
    List<Point2D> convexHull = quickHullModifier.quickHull(listOfPoints);
```

##### Example:
For an interactive example you can run the [Quick Hull Example](https://github.com/yuripourre/etyllic-motion/blob/master/Etyllic%20Motion/src/examples/basic/QuickHull.java) in the package [examples.basic](https://github.com/yuripourre/etyllic-motion/tree/master/Etyllic%20Motion/src/examples/basic).

You can find more details in [QuickHullApplication](https://github.com/yuripourre/etyllic-motion/blob/master/Etyllic%20Motion/src/examples/basic/application/QuickHullExampleApplication.java)

##### Illustration:

###### Before/After Quick Hull Modifier

![Before](https://raw.github.com/yuripourre/etyllic-motion/master/screenshots/wiki/quickhull/before.png)
![After](https://raw.github.com/yuripourre/etyllic-motion/master/screenshots/wiki/quickhull/after.png)

##### Application:
The Quick Hull method can be used in hand tracking algorithms. It could be the first step to find the hand gesture:

![Hand Tracking Example](https://raw.github.com/yuripourre/etyllic-motion/master/screenshots/wiki/quickhull/handtracking.png)

###### Image from: http://anikettatipamula.blogspot.ro/2012/02/hand-gesture-using-opencv.html


