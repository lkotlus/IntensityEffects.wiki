# What you need to know

There are five things that must be configured before recording some hits: BPM, Lines, BPL, Tolerance, and Start Late. Let's take a look at each of these in order to get an understanding of what they are and why you need them.

## BPM

This is the only one of these that you should know already. If you don't, please learn how the effects engine/music works and come back. BPM, or Beats Per Minute, is the frequency of beats during a song. This BPM value should be set to the overall BPM of the ***section*** of the song that you are working on. I specified that it is the section of the song due to the fact that many songs have parts played in half or double time, and some songs change BPM entirely.

## Lines

This is where things get a little strange. There is probably a musical term for what this is that I have never learned, but here we are. A cycle is a constant amount of time during which hits are played. There can be any number of lines for what you are trying to record, so just listen to it carefully. A line will typically be the amount of time for the drums or whatever instrument you are programming to finish the first part of whatever pattern they follow. Get ready for some sick A Capella skills. Imagine a song with drums that go like "bum bum bum bum bum ... bum ... bum - bum bum bum ... bum". You can recognize a pattern with those hits and arrange them like this:

<pre>bum bum bum bum bum ... bum
bum  -  bum bum bum ... bum</pre>

This has created two lines due to the pattern! These two lines repeat indefinitely, so once their timing is figured out and the effects are programmed, you have this somewhat complex drum beat programmed purely through intensity effects on a single cue! Oh yeah, it's all coming together. If you MUST hear the actual beat that I have just described, listen to [Silent Night (Emmanuel)](https://www.youtube.com/watch?v=kB6_y7HsFZw) and skip to the 35 second mark. An important note: all of the hits that light up together vertically in the above example can essentially be thought of as the same hit. The first "bum" of line 1 and the first "bum" of line 2 can be combined into a single effect. More on this later.

## BPL

So in the previous section I mentioned that lines are a constant amount of time. Well the amount of time in a line is determined by the BPM and the BPL, or Beats Per Line. BPL is just the number of beats at the given BPM that occur in a line. The amount of beats in a line is completely up to you, but each song will probably fit best with a particular value. This does, however, change the way that things can end up working. If you have the starting drums to [Seven Nation Army](https://www.youtube.com/watch?v=0J2QdDbelmY) (skip to ~10 seconds for this), you could do a single effect to cover the simple beat. Seven Nation Army is 124 BPM, so if you want to have a single effect for the drums, you would do 124 BPM, 4 lines, and 1 BPL. That would look like this:

<pre>bum1
bum1
bum1
bum1</pre>

Because each hit labeled "bum1" aligns with the ones in the other lines vertically, they can be considered a single hit. But what if you wanted to have an effect that alternates? Well then you would have 124 BPM, 2 lines, and 2 BPL. That would look like this:

<pre>bum1 bum2
bum1 bum2</pre>

The "bum1" beats combine and the "bum2" beats combine to create an alternating effect. This can go even further, doing just 1 line to create four individual effects for each hit on the drums. The settings for this would be 124 BPM, 1 line, and 4 BPL.

<pre>bum1 bum2 bum3 bum4</pre>

You could increase to 8, 16, and any number of beats per line to have a unique effect for each drum hit.

## Tolerance

Tolerance should probably never be touched by the user, but it can be if you must mess with it. Tolerance is the maximum number of milliseconds in difference between hits in different lines to combine them. Consider a recording with 2 lines. If a hit in line 1 is 20 milliseconds into the line, and a hit in line 2 is 26 milliseconds into the line, then they are on 6 milliseconds off from one another, which is well within the margins of human-error. Because of this, the program will decide that they are the same hit and place them at the average of their two positions and join them into one hit. 70 milliseconds works for nearly everything, but if the length of your lines is any shorter than 200 BPM at 4 BPL, you might want to lower the tolerance. Realistically, this will never happen. If you aren't completely sure of what you are doing, keep it at 70.

## Start late

Get ready to listen to another hyper-specific example! Listen to the beginning of [The Joy](https://www.youtube.com/watch?v=WYcpL6otp_Y), and pay attention to when the exciting intro starts. The drums do not start exactly when most of the band starts, the drum beat is a little bit later than that. In most scenarios, when you start recording your hits, a hit is recorded the instant the recording starts. This makes sense for most cases. But in a case with The Joy, where you want to have a single cue for the hype part of the song but the drums do not start on that hit, you can hit the check box next to "Start Late", which will disable that default immediate beat when the recording starts. When recording this song, you would start recording right at the beat drop and then click along to the drums when they come up. 