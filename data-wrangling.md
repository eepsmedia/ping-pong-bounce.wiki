# Data Wrangling
You will need to decide how much of this "data wrangling" you want students to do, and how much you will do for them. This is an increasingly important skill.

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
1. Select one point per bounce, and delete the rest.
1. Make a new variable for the `bounce` number, starting with zero. So you have at least `bounce` and `time`.
1. Save the result in a new file.
### Plan B: Typing it in
1. Open the sound file in CODAP, Fathom, or, if you're desperate, in a spreadsheet such as Excel. 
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

