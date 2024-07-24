# Fixing your mistakes

Editing is one of the most powerful capabilities of this program. Beats can be added, removed, split, joined, and moved to your liking. There can be a little bit of a learning curve with knowing exactly what to do when editing the beats, but once you get the hang of it, it really isn't very difficult.

## Add

Adding beats is very intuitive. When adding, no other beats can be selected. Simply hit the add button and then click anywhere on any of the beat lines.

## Remove

Only one beat can be removed at a time. When removing, you must have the beat already selected. Click on the beat that you want to remove and then hit the remove button.

## Move

Move allows you to visually edit the offset of a beat by adjusting its placement on the beat lines. If a beat is moved to a point where it can enter the next or previous beat line, it will. Only one beat can be moved at a time. To move a beat, select it, hit the move button, and then use the left and right arrow keys to adjust its position. Hit enter when you are finished.

## Edit Offset

The offset of a beat can be edited in a more straightforward and precise manner through the edit offset button. Only one beat can be edited this way at a time. Select the desired beat, hit edit offset, change the offset number located in the collapsible area, and then hit enter.

## Split

Some beats are automatically (or manually) joined together into one beat. You can tell that this is the case when two beat dots are selected after clicking just one. If this is not desired, the beats can be split. Only beats that have been joined can be split. Select the joined beats that you want to split, and hit the split button. They will be converted into individual beats.

## Join

Join is the most complicated editing option, as not all beats can be joined together. There is two criteria for joining beats: unique cycles and uniformity. The former is easy, you can only join beats that are on different cycles. The former is a bit more complicated. Consider the following scenario:

<pre>-  -  bum1  -
-  -  bum1  -
-  -   -    -
-  -   -    -</pre>

The two bum1 beats appear to be joinable on account of the fact that they are vertically aligned, but recall that a single effect requires a constant frequency, but these beats do not have a constant frequency. there are 0 cycles of space between the first and second, but there are 2 cycles between the second and first. Because of this, they cannot be joined together. A good test to visualize if beats are uniform is to double the cycles on a piece of paper, place where the beats are, and then see if a single sine wave could hit all of them. The paper would look like this:

<pre>-  -  bum1  -  -  -  bum1  -  -  -  -  -  -  -  -  -  -  -  bum1  -  -  -  bum1  -  -  -   -   -  -  -   -   -</pre>

It should be apparent that any wave with a constant oscillation is unfit for such roots 🤓.

So anyways, whenever multiple beats are selected that are both on unique cycles and uniform, the join button will be available. Hit join, and they will snap together at their average positions.