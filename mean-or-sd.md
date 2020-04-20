# Mean or standard deviation or what
This is esoteric but cool.

If you get your data from a sensor, the sensor will report the sound level at some rate, for example, 1000 times per second. If you do that, it stands to reason that your time for the bounce will be measured to the nearest 0.001 seconds. 

But what happens during that millisecond? The air pressure hitting your eardrum actually fluctuates greatly, at rates that are much higher than 1 kHz. If the sound level varies _during_ the time interval, what does the Vernier sensor report? The sound level that happens to be there at that instant? The _mean_ of the sound levels over the past millisecond? 
There may be lots of wiggles that are never reflected in the data.
How should that affect your data analysis?

Now: if you don't have a Vernier sensor, and you record your data at 44100 Hz, that is, CD-quality, how do you deal with the data? A few seconds easily exceeds 150,000 points. CODAP and Desmos can't handle that. So we need to reduce those 150,000 points to something manageable, and that's why we're talking about 1000 points per second, that is, only a few thousand points. 

To do that, we compress about 44 points of original data into one value. There are various ways to do that. Another strategy is to take the mean. I think that's equivalent to what Vernier does, if only because it kinda looks the same. But you can imagine being deceived by this. Why? Because sound values are both positive and negative, so it's possible that you'll have a lot of sound but get a zero mean. 

An alternative is to average the absolute value of the sound, or square the sound value first to make it positive. That sounds familiar...aha! We could just use standard deviation. It makes sense because we're asking, what's a typical distance of the sound level _from zero_. This is also a convenient choice because there is already a standard deviation function in the `numpy` package in python, the computer language we're using to do this data compression. 

And a beautiful thing happens. Now all the data are positive and it becomes easier to recognize exactly when the bounce sound begins. 

Here are two graphs:
<table>
<tr> <th>Using mean</th><th>Using SD</th></tr>
<tr>
<td><img src = "https://www.eeps.com/assets/pingpong-bounce-one-using-mean.png" width=300 height=300></td>
<td><img src = "https://www.eeps.com/assets/pingpong-bounce-one-using-SD.png" width=300 height=300></td>
</tr>
<tr>
<td>Data in the paper is like this.</td>
<td>This gives slightly cleaner results.</td>
</tr>
</table>

Notice how much cleaner the SD version is! And think about how we would choose a point to represent the bounce time. In the mean version, I've generally picked the highest amplitude. But that may not be best; in the SD it's much clearer when the bounce sound begins. An informal test suggests that using "bounce onset time" from the SD version gives a very clean exponential result.

In addition, in the SD version, you can see the "echo" about 10 ms after the main bounce, and you can see that the later possible signal in the mean version, at about `time` = 170 ms, may not be real after all.  
