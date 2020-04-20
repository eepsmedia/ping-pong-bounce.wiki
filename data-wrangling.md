# Data wrangling
You will need to decide how much of this "data wrangling" you want students to do, and how much you will do for them. This is an increasingly important skill.

But first, why is this an issue? There are two challenges here, one technical, one conceptual. 

* If you use a Vernier (or Pasco, or...) sound sensor, you can set the data rate. To get good data, you need at least 1000 points per second, which means you'll have a "sound" data set of at least 3000 points. But you may not have a sensor. You will, however, have a phone, which is newer technology and can make excellent sound recordings easily at a CD data rate: 44100 points per second. But this implies a data file with maybe 150,000 points, which will bring CODAP to its knees. You will also have to get the data from the `.wav` file into a form you can read. This means extracting the data from the file and also converting, say, every group of 44.1 points into a single value to reduce the data rate. (Why bother even having a `.wav` file? Because you can actually _listen_ to it!)

* Once you have the time-series sound data --- sound pressure against _time_ --- you then convert those 3000 points into maybe 30 points by identifying the times of the bounces themselves, eventually getting interval against _bounce number_. This is another view of the data, but one that is no longer a picture of the sound itself, but rather a succinct description of the phenomena (the bounces) you can see in the original data. It can be hard for students to understand this transformation and the relationship of one graph to the other. Do not hesitate to linger over this and return to it again and again; and be skeptical of any student's apparent deep understanding!

## Getting smoothed (Vernier-like) sound data
By this we mean, the file with a few thousand points; the paper's file has about 3600 points, one every 0.001 second.

* Use Vernier hardware and software set to collect data at 1000 Hz, then get the results into a suitable format, e.g., a `.csv` file. You will probably need to trim the data or use "triggering" to eliminate the time before the sound starts or after it ends. 
* Use one of the files from this repository! Look in the `data` folder; use `pingpong1000Hz.csv` or `pingpong1000 using SD.csv`. To learn about the difference check out our page on [whether to use mean or standard deviation](mean-or-sd).
* Use other audio recording software to make a (trimmed) `.wav` file at 44100 points per second. Make it monaural: one channel only, please! Then run the python program `smoothWAVdataTo1000Hz.py` in this repository. If you use python, this is a piece of cake. To make the recording, Audacity works and is free. 

## Getting one case per bounce
You now have maybe 4000 points representing 4 seconds of sound. Each case has a `time` and a sound `level` (though maybe with different names). You need to turn this data into a new dataset with one case per bounce. That dataset should have, at a minimum, the `bounce` number and the `time` of the bounce. Notice that the sound level is no longer part of the data. 

### Plan A: Selection method
1. Open the sound file in CODAP, Fathom, or, if you're desperate, in a spreadsheet such as Excel. 
1. Make a graph showing sound level as a function of time.
1. Select one point per bounce, and delete the rest. (In CODAP, you could also **Set Aside** the rest.)
1. Make a new variable for the `bounce` number, starting with zero. So you have at least `bounce` and `time`.
1. Save the result in a new file.
### Plan B: Typing it in
1. Open the sound file in CODAP, Fathom, or, if you're desperate, in a spreadsheet such as Excel. (If you have audio editing software, you could open the original `.wav` file or `.mp3` or whatever.)
1. Make a graph showing sound level as a function of time.
1. Zoom in to each bounce, and write down the time.
1. Starting with bounce number zero, enter the bounce numbers and times in a new file, e.g., a CODAP table or a spreadsheet.
### Plan C: Copy our data
1. Get the file `pingPong 30 bounces.csv` from the `data/` directory in this repository

## Getting the interval data and elapsed times

If you used Plan C above, this step is already done.

At this point you have bounce numbers and times for each bounce. But there is more to do before you model. You must compute the intervals between the bounces, and you might want elapsed time since the first bounce, or the ratios between adjacent intervals. 

> We will describe how to get the computer to do this. But at this point you might have between 10 and 30 bounces to deal with. If you have a classroom full of students, it is not too hard to calculate these by hand and simply type them in. 

Using the computer? OK, first, let's do intervals. You will model the time _between_ the bounces, not the bounces themselves. So make a new column, perhaps called `interval`, that computes the time between the current bounce and the next one. 

In CODAP or Fathom, the formula will look like this: 

> `next(time) – time`

If you intend to model the cumulative time (an extension in the paper), you will also need the elapsed time _from the first bounce_. We made a new column called `elapsed` with this formula:

> `time – first(time)`

If you want the ratios, and you want them less than one, the CODAP/Fathom formula would be:

> `next(interval) / interval`

All of these formulas are easy to implement using cell addressing in spreadsheets. I will not describe them here.

## Modeling

Now you're ready to model. If you plan to use CODAP, you're ready.

But if you want to use Desmos, you have to get the data from where you are into that program. If you're in a spreadsheet, just copy the relevant columns of cells and paste into a Desmos panel. You will get a table, and the graph will scale to fit the points. 

The tricky bit is selecting the relevant parts. If you just want two columns in your Desmos document (`bounce` and `interval`), you have to make sure to copy only those two columns. This might require moving them next to each other first. You would not copy `time`, and that's fine. You don't need it for the modeling step.

If you're in CODAP and want to model in Desmos, it will be easiest to export the data to `csv`, open it in a spreadsheet, even Google Sheets, and then import that into Desmos as before.

