Coplanar Posit is a variation of the Posit Algorithm, both was created by [Daniel DeMenthon](http://www.cfar.umd.edu/~daniel/Site_2/Welcome.html).

The difference between them is that Coplanar Posit works with coplanar points only while Posit works better with non-coplanar points.

##### How it works:
The main idea is compare some coplanar points coordinates to known object(model) points and statistically find the best rotation/translation to fit the object(model) projection in these points.

The first thing to do is define a set of points you want to find. [E-Motion](https://github.com/yuripourre/e-motion/wiki/) is set to search a square with 1 unit size, but you can define your model.
After that, you have to provide, the image points corresponding exactly to the model points (In the same order!).

The result is an object containing the rotation and the translation. To make it easier, [E-Motion](https://github.com/yuripourre/e-motion/wiki/) already converts the rotation matrix to a normalized vector (useful to draw in OpenGL).

##### Usage:
```
PositCoplanarModifier positModifier = new PositCoplanarModifier(width, height);

RotationAxis rotationAxis = positModifier.coplanarPosit(listOfImagePoints);
rotationAxis.getAngle();
rotationAxis.getAxisX();
rotationAxis.getAxisY();
rotationAxis.getAxisZ();
rotationAxis.getTranslation();
...
```

By default, this modifier compare the list of image points to a square of 1 unit size. More details in [CoplanarPosit](https://github.com/yuripourre/etyllic-motion/blob/master/Etyllic%20Motion/src/br/com/etyllica/motion/posit/CoplanarPosit.java) class.

##### Example:

##### Illustration:
![30 degrees rotation in X](https://raw.github.com/yuripourre/etyllic-motion/master/screenshots/ss1.png)

![A more complex rotation](https://raw.github.com/yuripourre/etyllic-motion/master/screenshots/ss2.png)

##### Application:

The Coplanar Posit method can be used in any case you want to discover the rotation given 4 points but it is mainly used in Augmented Reality applications.

The image below is a screenshot from [LuvMotion](https://github.com/yuripourre/luvmotion/).

![Screen Shot 3](https://raw.github.com/yuripourre/etyllic-motion/master/screenshots/ss3.png)

Ok, I can see the Augmented but where's the Reallity?

[LuvMotion](https://github.com/yuripourre/luvmotion/) uses [Luvia](https://github.com/yuripourre/luvia/) over [JoGL](http://jogamp.org/jogl/www/) to create a fake scene, it is useful to test new algorithms in a controlled environment free of noises or so.

In the upper-left corner of the image we can see what the fake camera is "seeing".