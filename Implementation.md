# General
In the end, the ProgressBar contains an ImageView. The layer of the ProgressBar is slightly bigger then the image. The image in the center. So then there is a border around the image. And this border is supposed to be the ProgressBar.

![image in the middle, surrounded by a frame](https://lh4.googleusercontent.com/OVHUBHfRcfYh9mSwAErgBWsALM7-sabxaQ_scnXXRfaTOBZM_9fvUHApue4CLIg2og=w300)

The layer behind the image gets colored with a special algorithm. For easy percentages this will be very easy.

![one half colored of a rectangular square](https://lh4.googleusercontent.com/YVgJ1iwQg7XhLQgcbpi-jVJVuSWCzZEyArBhgBzZhk8GJOjW-96isExFhMXlNQpUpg=w300)

But if the number gets a bit crazier, then the calculation gets a bit special. I need to calculate the scope of the square and do some math stuff. This only works for normal pictures. Look here for more information: https://github.com/mrwonderman/android-square-progressbar/wiki/Calculation
When the layer is painted then the whole thing looks like that:

![image on top of the colored layer](https://lh3.googleusercontent.com/nea8zePwenvGQXs_UFazpL0Ylcl2jXKVsXjLaF3GMmypy2FpBeEI_b4mnQKgF4aKxw=w300)