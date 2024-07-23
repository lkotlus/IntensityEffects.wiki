# What you need to know

There are five things that must be configured before recording some beats: BPM, Cycles, BPC, Tolerance, and Start Late. Let's take a look at each of these in order to get an understanding of what they are and why you need them.

## BPM

This is the only one of these that you should know already. If you don't, please learn how the effects engine/music works and come back. BPM, or Beats Per Minute, determine the frequency of beats during a song. This BPM value should be set to the overall BPM of the ***section*** of the song that you are working on. I specified that it is the section of the song due to the fact that many songs have parts played in half or double time, and some songs change BPM entirely.

## Cycles

This is where things get a little strange. There is probably a musical term for what this is that I have never learned, but here we are. A cycle is a constant amount of time during which beats are played. There can be any number of cycles for what you are trying to record, so just listen to it carefully. A cycle will typically be the amount of time for the drums or whatever instrument you are programming to finish the first part of whatever pattern they follow. Get ready for some sick A Capella skills. Imagine a song with drums that go like "bum bum bum bum bum ... bum ... bum - bum bum bum ... bum". You can recognize a pattern with those beats and arrange them like this:

<pre>bum bum bum bum bum ... bum
bum  -  bum bum bum ... bum</pre>

This has created two cycles due to the pattern! These two cycles repeat indefinitely, so once their timing is figured out and the effects are programmed, you have this somewhat complex drum beat programmed purely through intensity effects on a single cue! Oh yeah, it's all coming together. If you MUST hear the actual beat that I have just described, listen to [Silent Night (Emmanuel)](https://www.youtube.com/watch?v=kB6_y7HsFZw) and skip to the 35 second mark. An important note: all of the beats that light up together vertically in the above example can essentially be thought of as the same beat. The first "bum" of cycle 1 and the first "bum" of cycle 2 can be combined into a single effect. More on this later.

## BPC

So in the previous section I mentioned that cycles are a constant amount of time. Well the amount of time in a cycle is determined by the BPM and the BPC, or Beats Per Cycle. BPC is just the number of beats at the given BPM that occur in a cycle. The amount of beats in a cycle is completely up to you, but each song will probably fit best with a particular value. This does, however, change the way that things can end up working. If you have the starting drums to [Seven Nation Army](https://www.youtube.com/watch?v=0J2QdDbelmY) (skip to ~10 seconds for this), you could do a single effect to cover the simple beat. Seven Nation Army is 124 BPM, so if you want to have a single effect for the drums, you would do 124 BPM, 4 cycles, and 1 BPC. That would look like this:

<pre>bum1
bum1
bum1
bum1</pre>

Because each beat labeled "bum1" aligns with the ones in the other cycles vertically, they can be considered a single beat. But what if you wanted to have an effect that alternates? Well then you would have 124 BPM, 2 cycles, and 2 BPC. That would look like this:

<pre>bum1 bum2
bum1 bum2</pre>

The "bum1" beats combine and the "bum2" beats combine to create an alternating effect. This can go even further, doing just 1 cycle to create four individual effects for each beat on the drums. The settings for this would be 124 BPM, 1 cycle, and 4 BPC.

<pre>bum1 bum2 bum3 bum4</pre>

You could increase to 8, 16, and any number of beats per cycle to have a unique effect for each drum beat.

## Tolerance

Tolerance should probably never be touched by the user, but it can be if you must mess with it. Tolerance is the maximum number of milliseconds in difference between beats in different cycles to combine them. Consider a recording with 2 cycles. If a beat in cycle 1 is 20 milliseconds into the cycle, and a beat in cycle 2 is 26 milliseconds into the cycle, then they are on 6 milliseconds off from one another, which is well within the margins of human-error. Because of this, the program will decide that they are the same beat and place them at the average of their two positions and join them into one beat. 70 milliseconds works for nearly everything, but if the length of your cycles is any shorter than 200 BPM at 4 BPC, you might want to lower the tolerance. Realistically, this will never happen. If you aren't completely sure of what you are doing, keep it at 70.

## Start late

Get ready to listen to another hyper-specific example! Listen to the beginning of [The Joy](https://www.youtube.com/watch?v=WYcpL6otp_Y), and pay attention to when the exciting intro starts. The drums do not start exactly when most of the band starts, the drum beat is a little bit later than that. In most scenarios, when you start recording your beats, a beat is recorded the instant the recording starts. This makes sense for most cases. But in a case with The Joy, where you want to have a single cue for the hype part of the song but the drums do not start on that beat, you can hit the check box next to "Start Late", which will disable that default immediate beat when the recording starts. When recording this song, you would start recording right at the beat drop and then click along to the drums when they come up. 