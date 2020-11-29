# Time Signature

A time signature in Py2MusicXML is relatively similar to a time signature in music. To create a time signature, simply create a tuple with the top number first.

```python

time_signature = (4,4)

```

When creating a [[Part]] with a time signature, it is important to enclose the time signature in a list.

```python

time_signature = [(4,4)]

part = Part(note_list, time_signature)

```

If you use more than one time signature in the [[List]], it will cycle through these time signatures.

```python

time_signature = [(4,4), (3,4)]

part = Part(note_list, time_signature)

```