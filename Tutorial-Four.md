# Tutorial Four: *Sogetto Cavato*

## What is *Sogetto Cavato*

Composer [Josquin des Prez](https://en.wikipedia.org/wiki/Josquin_des_Prez) explored using [solfège](https://en.wikipedia.org/wiki/Solfège) syllables to create words in music, a practice he called *sogetto cavato*.

A famous example is his work [*Vive le roi*](https://imslp.org/wiki/Vive_le_Roy_(Josquin_Desprez)), where in he translaterates "Long live the king" (*vive le roi*) into solfège syllables. If we were contemporaries of Josquin, instead of *do* for the tonic pitch, we would use *ut*, which stands in for the 'v' in *vive le roi*. If we translate that into notation:

![*Vive le roi* as solfège syllabes](images/viveleroi.jpeg)

This sequence of pitches is then used as the *cantus firmus* for *Vive le roi*.

## Creating *Sogetto Cavato* in Py2MusicXML

*Sogetto cavato* translates text into notation. As Python can do this task, we can create a little bit of software that will translate a string into notation. This is handy, in no small part because we can make it reusable, but because it offers us possibilities for other things to translate.

### Dictionaries

In Python, there's a data type called a dictionary that is comprised of *key* and *value* pairs. It's sort of like a phone book - there's the key, or the person you're trying to call, and there's the value, the phone number. There are lots of other ways to look at this too, one of which could be a key, or a note, and a value, or letters that could be represented by that note.

A simple dictionary that would complete Josquin's task above would be like this, using set theory numbers for the pitch values:

```python

sc_dict = {
    'v': 0,
    'e': 2,
    'i': 4,
    'a': 5,
    'o': 7,
}
```

We can then create a little logic to make sure we're skipping letters that aren't in the list of keys.

```python

solfege_vowels = []

for key, value in sc_dict:
    solfege_vowels.append(key)

```

We can then write a function that will take a string, and translate it to a list of pitch classes.

```python

def convert_to_sogetto(string_to_convert):
    pc_list = []
    for letter in string_to_convert:
        if letter in solfege_vowels:
            pc_to_add = sc_dict[letter]
            pc_list.append(pc_to_add)

    return pc_list

```

