The Note object allows you to create a py2musicxml note.

The arguments are: duration, octave, and pitch class.

An example:

```python

# a chromatic scale in quarter notes

chromatic_scale = []

for x in range(11):
    chromatic_scale.append(Note(1, 4, x))

```

It can coexist with [[Rest]] objects in a list that is fed to a [[Part]] object.

You can print a note, and it will give the duration, octave, and pitch class.