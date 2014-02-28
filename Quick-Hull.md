Quick Hull is a well-known algorithm to envelope a set of points.

From [wikipedia](http://en.wikipedia.org/wiki/QuickHull): It uses a [divide and conquer](http://en.wikipedia.org/wiki/Divide_and_conquer_algorithm) approach similar to that of QuickSort, which its name derives from. Its average case complexity is considered to be O(n * log(n)), whereas in the worst case it takes O(n2) (quadratic).

Using QuickHull modifier:

```
    QuickHullModifier quickHullModifier = new QuickHullModifier();
    List<Point2D> convexHull = quickHullModifier.quickHull(listOfPoints);
```

This method return the points that best fit the set of points.


