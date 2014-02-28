Filter is any algorithm to process images, you can think about photoshop filters (of course they are filters) but filters can be a lot more simple and do just very specific tasks, maybe changing all darker pixels to black or turn all the image blue.

#### Why we use filters?
Images are normally a complex pattern of colors, objects, forms and normally have a semantical meanning to humans. Now think about how hard is to teach a computer to see what(and how) we see. In the most part of time we just want to work with a fragment of the image but we have to know where it is or maybe more important where it is not.

Filters are used to change, find and/or removing pieces of the image.

#### Strategy
The Etyllic-Motion's filters uses a Search Strategy to "walk" in an image.

#### Seach Strategy
Search Strategy is a combination of a Search Algorithm, a Color Strategy, a Component Strategy and a Component Modifier Strategy.
You may think that's all unnecessary additional complexity but it's not, Strategy pattern let us reuse a huge amount of code in the filters and all of these strategies are necessary.

#### Search Algorithms

Search Algorithms needs a [ColorStrategy](https://github.com/yuripourre/etyllic-motion/blob/master/Etyllic%20Motion/src/br/com/etyllica/motion/core/strategy/ColorStrategy.java) to validade a pixel.