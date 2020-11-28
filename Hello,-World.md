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