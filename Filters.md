Filter is any algorithm to process images, you can think about photoshop filters (of course they are filters) but filters can be a lot more simple and do just very specific tasks, maybe changing all darker pixels to black or turn all the image blue.

Why we use filters?
Images are normally complex pattern of colors, objects, forms and normally have a semantical meanning to humans. Now think about how hard is to teach a computer see what(and how) we see. In the most part of time we just want to work with a fragment of the image but we have to know where it is or maybe more important where it is not.

Filters are used to change, find and/or removing pieces of the image.

#### Strategy
The Etyllic-Motion filters always use a Search Strategy

#### Seach Strategy
Search Strategy uses a Search Algorithm and has a Color Strategy, a Component Strategy, Component Modifier Strategy.
You may think that's an unnecessary additional complexity but it's not, Strategy pattern let us reuse a huge amount of code in the filters.

#### Search Algorithms

Search Algorithms needs a [ColorStrategy](https://github.com/yuripourre/etyllic-motion/blob/master/Etyllic%20Motion/src/br/com/etyllica/motion/core/strategy/ColorStrategy.java) to validade a pixel.