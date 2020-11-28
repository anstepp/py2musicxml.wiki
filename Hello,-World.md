The below code will output a MusicXML file that contains just a middle c.

```python

from py2musicxml.notation import Note, Part, Score

duration = 4
octave = 4
pitch_class = 0

middle_c = Note(duration, octave, pitch_class)

our_part = Part([note_list])

our_score = Score([our_part])

our_score.convert_to_xml("middle_c.musicxml")

```

Each line does something unique that allows us to create our importable MusicXML file. We can walk through each line together.

This line is an *import* statement that is used to give our script access to the [[Note]], [[Part]], and [[Score]] objects from the [[py2musicxml.notation]] namespace.

```python
from py2musicxml.notation import Note, Part, Score
```

Without this line, we can't use Py2MusicXML! It is also important to note we're not importing all of Py2MusicXML, just the three objects we need for this score. If you wanted to, you could import other libraries here, but we don't need any.

On the next three lines:

```python
duration = 4
octave = 4
pitch_class = 0
```

we declare three *variables* called `duration`, `octave`, and `pitch_class`. We assign them values that are integers. Each value represents something musically. In Py2MusicXML, the value 1 represents a quarter note. So, we assign a 4 to `duration` to get a whole note. Py2MusicXML handles all that under the hood - you don't have to worry about how, just that if you want a duration, relate it to a quarter note = 1. We assign a 4 to `octave`, and a pitch class of 0. Py2MusicXML uses [scientific pitch notation](https://en.wikipedia.org/wiki/Scientific_pitch_notation) for the octave, and set theory pitch class notation.

The next line is where things get good.

```python
middle_c = Note(duration, octave, pitch_class)
```

This is where we create a [[Note]] using Py2MusicXML. Congratulations! In this case, we just create a middle c, just one note. Notice that the [[Note]] object has three variables in the parenthesis where we call it called `duration`, `octave`, and `pitch_class`. These are the three variables we just declared in the previous bit of code. This is convenient, so we can remember what goes where. 



