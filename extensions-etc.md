# Extensions
The paper deliberately does not list all the steps for an activity or go into many other directions bouncing balls can go. It's trying to get us to the infinite sum thing. But there are interesting things a teacher can do to enhance this, including:

## Linearizing data by taking the log
When you have data that are truly exponential, you can take the log of the "y" variable. If you plot that against x, you will get a straight line. 

Here is what that graph looks like for our data (natural log here):

![linearized graph](https://www.eeps.com/assets/linearized-ping-pong-ln.png)

We've put a line on this very straight graph. The slope, -0.056, has to do with the "base" _b_ of the function. It's its natural log, implying that the base is about 0.9455, which is just what we got doing the fit "by hand" with sliders. The intercept, 5.22, is the natural log of the coefficient _A_, which implies that _A_ is about 185, which also matches.  

## Ratios of intervals should be roughly constant
If the function is really exponential, the value for one bounce will be a constant fraction of the previous bounce. We can test that as well by computing the next-bounce-ratio and graphing it:

![bounce ratio graph](https://www.eeps.com/assets/bounce-ratios.png)

## Physics connection
The original activity was about bounce heights, not the times between bounces. If a bouncing ball loses a constant fraction of its energy on a bounce (i.e., its coefficient of restitution is _constant_, a property only of the ball and the surface), does that mean that the pattern of heights is exponential? Is that also true of the pattern of times? 

Yes and yes — but the base of the exponent for time (ours is about b = 0.945) is the square root of the one for height. So we would expect the height's exponent-base to be about 0.893.
## More extensions!
* Try different balls; how do their _b_ values compare?
* Try different surfaces

## Esoteric math discussion
Which is the right model --- a discrete one like a sequence or series, or a continuous one like a function? Does it matter? How do the two look different? Can you write an algorithm to convert one to the other?
