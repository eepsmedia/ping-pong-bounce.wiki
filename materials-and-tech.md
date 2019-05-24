# Materials and Technology
This is an intriguing use of technology. You do not have to settle for data that only “sort of” show an exponential pattern. Using the computer to aid in measurement creates new opportunities—precise times for 30 bounces in sequence!—but also new challenges, for example, deciding which point best represents the time of the bounce.

For a description of various paths for getting and analyzing data in this activity, [see the data wrangling page](data-wrangling).

## Balls and Surfaces
We used a ping-pong ball and a hard surface, simply because of the crisp sound of the ball bounce. You could use any ball or any surface, as long as you can hear it. Ping-pong balls have a very high bounce ratio, though; that means you can get lots of bounces, which is great.

You could conceivably use video—and count frames—but then your time resolution is only 1/30 of a second. This would be fine for a longer sequence of bounces, e.g., a basketball. 

Pro tip: If you do collect your own data and use a ping-pong ball, drop it from no higher than 10 cm. Any higher, and because of air resistance, the exponential will not fit as well.

## Recording the Sound
First of all: you don't have to record the sound. Use [our data from this repository](https://github.com/eepsmedia/ping-pong-bounce/tree/master/data) if you wish. 
* Easiest: give students the bounces themselves (`30 bounces.csv`)
* Harder but cool: give students the sound at 1000 Hz: (`sound of bounces 3.6 seconds.csv`)
* Hardest, coolest, quite a project: use raw data: (`pingpong.wav`). You will need to extract the data from that file (`pingpong raw.csv` is an example as CSV), but that's several hundred thousand points. To reduce that to a few thousand, smooth it to 1000 points per second. Look in [the **code** folder](https://github.com/eepsmedia/ping-pong-bounce/tree/master/code) for Python scripts to perform this magic. 

But if you want to record your own data, one plan (at the harder-but-cool level) is to use a [Vernier sound sensor](https://www.vernier.com/products/sensors/microphones/gdx-snd/) and its associated software. 

We used Vernier equipment originally in class, but we redid an analysis for this paper. In order to give readers [the actual sound](https://www.eeps.com/audio/pingpong.wav), we decided to record a high-quality sound file and use that as a source of data. 

We happen to have a license to Adobe Audition from another project, which is pretty deluxe. [Audacity](https://www.audacityteam.org/) is free and open source, and will do just as well. For either of those, just have your computer and its mike near the bouncing ball. There are many other programs that record sound; just be sure that it can output sound in some suitable format. For us, that format was `.wav`. 

## Analysis Software
Once you have sound data, what software should you use to do the rest of the analysis? Here are some thoughts.

### Fathom
We originally developed this activity using Fathom, which is perfect for it. It supports collecting data from Vernier sensors via the LabPro interface right out of the box; it lets you calculate new attributes (such as the intervals) within the software; it lets you make multiple graphs; it lets you copy one point per bounce and paste the points into a new collection; and happily plots several thousand points. 

The problem is, it will become obsolete the next time OS X updates, and there is currently no plan to avoid that problem. 

### Logger _Pro_ and its kin
The [native Vernier software](https://www.vernier.com/products/software/) is the best at getting data from the sensors at whatever data rate you want, but it's not as facile with general data analysis, managing different variables, copying subsets, and the like; and it does not support univariate graphs, so you can't look at the distribution of ratios. 

Also, no sliders (I think; it's been a while!)

### Desmos
https://www.desmos.com/calculator

This is the one most teachers are familiar with. Its formulas and functions are gorgeous, and the sliders are easy to use, making exploring functions and parameters a pleasure.

It has several problems, though, for this purpose:
* It supports a maximum of 50 data points.
* It's not flexible about plotting on different axes or rescaling.
* Its formulas do not include references to next or previous table rows, so you can't compute intervals from bounce times.

Given that Desmos is not really about data analysis, that's not surprising. So for me, Desmos is perfect for when you have interval data -- the time between your bounces -- and want to fit a function to them. But to get the interval data you need something else.

### CODAP
https://codap.concord.org

CODAP is a descendant of Fathom, and does it all, mostly. Its formulas and functions are not as pretty as those in Desmos, but it's much more capable in data analysis. 
* Formulas for new attributes can refer to other rows, with functions like `next()` and `prev()`.
* CODAP lets you make as many graphs as you want, including univariate graphs.
* Synchronous selection lets you see relationships across different representations.
* Although you cannot paste data from one dataset to another as in Fathom (yet), the _set aside_ feature lets you transition reasonably easily from the sound data (several thousand points, one point per millisecond) to one point per bounce.

What CODAP cannot do is record the sound data itself. It does read data from Vernier sensors, but not at as high a data rate as Fathom or Logger _Pro_. This is because it's running in a browser, and the wizards of that technology have not yet cracked that nut.

### Oh: Excel, Numbers, etc.
There is a potential role for regular old spreadsheets. Because you can address individual cells, they're not bad at making the calculations of intervals and ratios. 