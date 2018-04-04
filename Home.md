Small weekend project (work in progress!) for fun and learning purposes.

Target is simple: take notes image -> find out "basic" colors of image -> replace all colors with "basic" colors.

We take our sample picture:
![https://i.imgur.com/KgokT3I.jpg](https://i.imgur.com/KgokT3I.jpg)

Choose 256x256 random pixels from it, and sort them. We obtain such data:

![http://i.imgur.com/s8Gv00y.png](http://i.imgur.com/s8Gv00y.png)

There are two "basic" colors: green (marker) and white (background). As we can see, background takes ~90% of "space".

How computer can find those colors?

TODO: write about current color guessing (k-means require k known in advance!)

Result (max dist: 1500, initial splits: 8, only variance):

![http://i.imgur.com/HYYPVuK.png](http://i.imgur.com/HYYPVuK.png)

Result (max dist: (1500, 15), initial splits: 4, variance & abs(median - mean))

![http://i.imgur.com/FLO1DeT.png](http://i.imgur.com/FLO1DeT.png)

Quite good, but still it's too many colors! Let's group (reduce) them!

TODO: reduce algorithm
TODO: reduced colors img

TODO: original image color swap