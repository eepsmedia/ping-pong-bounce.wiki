# Lesson options and ideas

There are many lesson plans available online for the activity where you analyze _heights_ of bouncing balls as a function of bounce number. They mostly work for our idea of using sound, though we will have additional material.

Here is one outline for the exponential-decay part:
1. Bring a ping-pong ball and bounce it in class. Ask students what they hear; ask what math might be in the sound. Accept all brainstorming. 
1. Explain that we will focus on the times of the bounces, in particular, we'll focus on how the bounces get closer together. 
1. Have students predict how the time between bounces will vary with bounce number. The explicit task is: _draw the graph you think you will get when you plot the data_. (Students will be terrible at this if you don't do this often. That's OK.)
1. Somehow, get data. Other pages in this wiki elaborate on the many ways this could happen. Basically, you can get your own or use ours. We collected one set of sound data for the class and shared it; then groups collaborated to identify bounce times in the sound data to the nearest millisecond.
   * Before finding the bounce times, have students describe what features they see in the graph. They will notice, for example, that as time passes, the "spikes" get closer together, and they also get shorter. Be sure students can explain what each of those features mean for the sound. 
   * Because the sound of a bounce extends over a few milliseconds, students will need to develop a consistent way to determine the time of the bounce, e.g., they might decide to use the point with the largest magnitude. 
1. Have students enter bounce data in Desmos or CODAP and reflect on how their predictions do or do not resemble the actual data.
   * Be sure students label the first bounce as bounce zero, and the first interval (bounce 0 to bounce 1) as interval zero. That is, the first row in the table has zero as its "bounce _number_." 
That row has the first bounce _time_ and the first bounce _interval_. 
1. Discuss or explain how the bounce times relate to one another
   * Be sure students notice that the intervals are getting smaller
   * Ask them what they think will happen as bounces increase (the interval gets smaller, closer and closer to zero)
   * Possibly demonstrate how the ratio of successive intervals is about the same (you can distribute calculation among the students)
   * Observe how, if the ratio is constant, the value for each interval is a power of that ratio times the first interval.
1. Ask students to plot a function on that graph that matches the data as well as possible. 
   * In either CODAP or Desmos, encourage them to use a slider for the value of the base of the exponent (the ratio)
   * Note: Mathematical purists may complain that the domain of this relationship is the whole numbers: you can't have a value for bounce number two and a half. True. So you could make your model discrete, plotting a second set of points rather than a curve. This works well in Desmos. But for our precalc class, heading towards exponential functions, the curve worked well. 
1. Debrief the function choices
   * Discuss the meaning of the "A" coefficient (it's the zeroth interval)
   * Discuss the meaning of the "b" base (it's the ratio)
   * Discuss how the function changes as they change the parameters.
   * Discuss how they think the functions would be different with a different starting height, a different ball, a different surface.

# Where does this fit?
The infinite-sum part, in contrast, really does not stand on its own as a lesson; 
most students will not understand what's going on until they think about the bounce times and understand 
that the intervals between them really decrease exponentially.

Therefore it helps to think about where these lessons might fit in the curriculum. For example:
* The exponential decay part might fit in Algebra II or wherever exponential functions are introduced, giving special emphasis to the repeated-multiplication aspect. Then, in Precalculus, or wherever infinite series appear, you can remind students of their earlier experience, possibly even having saved the data. 
* Students might have done bouncing balls with height in Algebra II. Then you could do the exponential activity with time intervals in Precalculus, focusing more on the function and the data wrangling; then following it with infinite series, assuming that topic comes later.
* Either or both parts described in the paper could be projects or "portfolio" tasks, perhaps one of a menu of choices students could choose. 

# How much munging?
You have choices about how much of the "[data wrangling](https://github.com/eepsmedia/ping-pong-bounce/wiki/data-wrangling)" students will do.
* You could give them the data about the bounce times directly, that is, 30 rows, one per bounce. 
   * If you compute the intervals for them, they still have to fit the exponential.
   * If you do not, they get to compute and enter the intervals.
* You could give students sound data already processed to have 1000 data points per second (1000 Hz). In that case, students have to find the time for each bounce and somehow make a new dataset with one row per bounce. This is what we did; it would be great to have students do more, but there is only so much time.
* You could let students take data using a sound sensor at 1000 Hz, so that they get to bounce the ball themselves and cope with getting the data into their analysis package. We did this as a whole class instead of as individuals. 
* You could give them a `.wav` file and let them run the Python script that converts it to 1000 Hz.
* You could let them record the bounces with their computers and produce the `.wav` themselves.
