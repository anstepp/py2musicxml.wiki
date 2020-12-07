# Tutorial Two: A Major Scale

The following code produces a major scale.

```python
from py2musicxml.notation import Note, Part, Score

duration = 1
octave = 4

note_list = []

major_scale = [0, 2, 4, 5, 7, 9, 11, 12]

for pc in major_scale:
    note_list.append(Note(duration, octave, pc))

time_signature = [(4,4)]

part = Part(note_list, time_signature)

score = Score([part])

filename = 'diatonic_scale.musicxml'

score.convert_to_xml(filename)
```

![C Major](images/c_major.jpeg)

Some of this will look familiar from the [[Hello, World]] tutorial. The main difference is this bit of code:

```python
major_scale = [0, 2, 4, 5, 7, 9, 11, 12]

for pc in major_scale:
    note_list.append(Note(duration, octave, pc))
```

In this code, we have a list of pitch classes that constitute a major scale in the `major_scale` variable. The `for` loop iterates through the `major_scale` list, and with each iteration the corresponding `pc` variable is used to create a [[Note]] object that is appended to `note_list`.

Note that we've hard-coded the pitch classes. We could start on another pitch by offsetting to these pitches. This would produce an E flat major scale.

```python
major_scale = [0, 2, 4, 5, 7, 9, 11, 12]

starting_pitch = 3

for pc in major_scale:
    note_list.append(Note(duration, octave, pc + starting_pitch))
```

We could generalize this procedure to define a function to produce our major scale.

For instance:

```python
def major_scale_creator(octave, starting_pitch):
    dur = 1
    major_scale = [0, 2, 4, 5, 7, 9, 11, 12]
    scale_list = []
    for pc in major_scale:
        scale_list.append(Note(dur, octave, starting_pitch + pc))
    return scale_list
```

This function could then be called to create the major scale with more specificity than when the pitch classes were hard coded. Like so:

```python

e_flat_major = major_scale_creator(4, 3)

```

![E-flat Major](images/e_flat_major.jpeg)

Explore [[Tutorial Three]] for another way of building a Major Scale.