# Tutorial Three: A Major Scale, Another Way

In [[Tutorial Two]] we built a major scale by hard coding the pitch classes from a C. We concluded writing a function that would return a list of notes that was a major scale based on our selected starting pitch.

There are more sophisticated ways of creating series of pitches, namely by using intervals. In this manner, we can create more abstract representations of compositional content, allowing for larger uses. This is, in essence, the founding ideal of Py2MusicXML - prototyping for compositional purposes.

Here is the rewritten previous tutorial to instead focus on interval instead of direct pitch classes.

```python

from py2musicxml.notation import Note, Part, Score

duration = 1
octave = 4

note_list = []

major_scale_intervals = [2, 2, 1, 2, 2, 2, 1]

pc = 0

for interval in major_scale:
    pc += interval
    note_list.append(Note(duration, octave, pc))

time_signature = [(4,4)]

part = Part(note_list, time_signature)

part_list = [part]

score = Score(part_list)

filename = 'diatonic_scale.musicxml'

score.convert_to_xml(filename)

```

The big changes are the `major_scale_intervals` and the `for` loop.

The list `major_scale_intervals`, instead of containing the pitch classes for a C major scale, instead consist of distances - whole or half steps. In this case, we will be procedurally following these distances