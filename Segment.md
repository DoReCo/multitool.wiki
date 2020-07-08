<a name="up"></a>The [multitool](https://github.com/DoReCo/multitool/wiki) is designed for oral corpus linguistics. It defines transcriptions as text aligned to audio/video, meaning time-aligned. The Segment is its simplest expression: a string (chain of characters for text) and two floats (decimal numbers for start and end points). 

The `Segment` class is in the 'Transcription.py' file, itself in the 'conversion_data.conversion' folder.

The class has no len() method. The class is non-iterable. A custom copy() method ensures full copy of the object. 

[1. Properties](#properties)
* [1.1. content](#pcontent)
* [1.2. time](#ptime)
* [1.3. ids](#pids)
* [1.4. unit](#punit)
* [1.5. metadata](#pmeta)

[2. Methods](#methods)
* [setparent()](https://github.com/DoReCo/multitool/wiki/setparent())
* [gettree()](https://github.com/DoReCo/multitool/wiki/gettree())
* [getfulltre()](https://github.com/DoReCo/multitool/wiki/gettree()#full)

[3. Remarks](#remarks)

# 1. Properties <a name="properties"></a>

The class's properties are:
* 'start' : (float, default '-1.') the starting time
* 'end' : (float, default '-1.') the ending time
* 'content' : (string, default empty) the text
* 'unit' : (boolean, default True) whether the segment should be processed
* 'id' : (string, default empty) an id(entifier)
* 'ref' : (string, default empty) a reference to an id(entifier)
* 'ppoint' : (pointer, default None) a pointer to a `Segment` object
* 'tier' : (Tier, default None) the segment's `Tier` object
* 'notes' : (list, default empty) a list of tuples (pos, tag, attrib, text) 
* 'metadata' : (dict, default empty) a dictionary of metadata

## 1.1. Content <a name="pcontent"></a>

To illustrate, we can store the sentence 'this is a sentence' as a Segment:
```
from conversion_data.conversion.Transcription import Segment

seg = Segment()                       # creates an empty Segment object
seg.content = "this is a sentence"    # sets the segment's text
```
## 1.2. Time <a name="ptime"></a>

We now have a sentence but it is unaligned: its start and end boundaries are '-1.', meaning it wouldn't register in a transcription tool. We can set those boundaries:
```
seg.start = 3.; seg.end = 5.          # sets the start and end times
```
Now our sentence starts at the third second and ends at the fifth, meaning a duration of three seconds. 

## 1.3. Ids <a name="pids"></a>

Some segments can be indirectly aligned: this is what 'id/ref' are for. In our example the segment has no identifier and no reference to another segment. We can change that too:
```
seg.id = "a24"                        # sets an identifier
seg.ref = "a8"                        # sets a reference
```
Note that this didn't erase time informations (start/end). What this means is that our segment can now be identified as 'a24', and that it refers to the segment 'a8'. Segment 'a24' could then be aligned using informations (start/end) from 'a24'. 

Note: it would be tempting to store complex relations this way (like anaphora or dependencies). This, however, should be done as content or, at worst, metadata. id/ref should be purely for alignment purposes; the risk otherwise would be conflicts between transcription tools. 

## 1.4. Unit <a name="punit"></a>

Say we have a second sentence, 'here is another sentence', this time starting and ending at 8.66 and 12.3 respectively:
```
seg2 = Segment(8.66,12.3,"here is another sentence")    # creates and fills the object
```
Our new segment has a content, start/end times but no id/ref. The real problem, however, is that between both sentences is a gap of around three seconds: some tools will require an empty segment there while others do not. Such segments, when needed, can be marked:
```
s_pause = Segment(5.,8.66,"","p0","")    # creates and fills the object
s_pause.unit = False                     # says the unit should not be processed
```
Our third segment, identified as 'p0' with an empty text (and an empty reference), is there to fill a gap. On export, it will be possible to tell the script to ignore that segment, to not export it, so as to get a clean result.

## 1.5. Metadata <a name="pmeta"></a>

While this is rare, `metadata` can be handled at the Segment level. As a reminder, 'metadata' here means any information around the transcription, that is, any information outside the text and its alignment: type, date, author, etc.

The multitool considers two types of metadata: metadata proper, stored in a dictionary, and `notes`, which are actually HTML tags within a segment's content. So let's say we want to note something about the second sentence, and then add for each segment if they are transliteration:
```
# note
seg2.notes.append((5,"note",{},"Lacks punctuation."))    # adds a note
# metadata
seg.metadata['transliteration'] = "False"                  # adds metadata
seg2.metadata['transliteration'] = "False"                 # idem
s_pause.metadata['transliteration'] = "False"              # idem
```
The notation system is burdensome: it is built to (re)store an HTML tag. As such, it is a 4-places tuple, with the first place being the tag's position within the segment's content. To abbreviate, restoring the note we stored would produce:
```
here <note>Lacks punctuation.</note>is another sentence
```
The dictionary on the third place is for the tag's attributes; the second place is for the tag's name and the fourth is the tag's actual text. It would be technically possible to use the notation system to (re)store any other expression within a segment's content, but the user should be mindful, again, of transcription tool conflicts.

As for metadata, it is user-defined and as such unpredictable. In our case, we now have a 'transliteration' type that, while boolean, we took care to store as string: this way while other users have no idea of what type of metadata we stored, they can at least expect only strings as values (which is how it is read from files anyway).

# 2. Methods <a name="methods"></a>

The Segment class only has a few methods:
* \_\_init\_\_() : initializes an empty Segment object
* copy() : returns a separate copy of the object
* [setparent()](https://github.com/DoReCo/multitool/wiki/setparent()) : sets the segment's parent
* getindexes() : retrieves the segment and tier's indexes
* [gettree()](https://github.com/DoReCo/multitool/wiki/gettree()) : gets all parent and children segments for that segment
* [getfulltre()](https://github.com/DoReCo/multitool/wiki/gettree()#full)

# 3. Remarks <a name="remarks"></a>

A few remarks about the `Segment` class.
* This class makes no sense by itself. It is only understandable as part of a Tier object, itself part of a Transcription object.
* The 'tier' property is for that purpose, allowing access to the segment's tier if need be.