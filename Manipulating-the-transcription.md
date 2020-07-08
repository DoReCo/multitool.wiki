<a name="up"></a>Once a [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription) object has been created (either empty or through [import](https://github.com/DoReCo/multitool/wiki/Importing,-Exporting)), it can be manipulated internally through its properties and methods. We will focus here on how to access and alter its structure.

We will do so in three parts: (1) through its 'tiers', (2) through its 'segments' and (3) through its 'metadata'. For that, however, we must make sure that users understand what those terms refer to (0).

* [0. Structure](https://github.com/DoReCo/multitool/wiki/Manipulating-the-transcription#0-structure)
* [1. Tiers](https://github.com/DoReCo/multitool/wiki/Manipulating-the-transcription#1-tiers)
* [2. Segments](https://github.com/DoReCo/multitool/wiki/Manipulating-the-transcription#2-segments)
* [3. Metadata](https://github.com/DoReCo/multitool/wiki/Manipulating-the-transcription#3-metadata)

# 0. Structure

A `transcription` is text aligned to audio/video. We use it here as an hyperonym for 'transcription, translation, annotation, ...' meaning any type of text that is aligned directly or indirectly to a source. While the Transcription object can be used for written data alone, it is designed for oral linguistics.

The minimal transcription is a chain of characters (string) associated with two time boundaries (or `timestamps`) that align it to the audio/video source. That minimal unit is called here a `segment`. A set of segments is called a `tier`. Therefore the Transcription object structures its `data`, that is, the actual transcription(s), as follows:
```
Transcription
    Tier0
        Segment0
        Segment1
        ...
    Tier1
        Segment0
        Segment1
        ...
    ...
```
With a set of tiers 0-to-n, each containing a set of segments 0-to-n. Segments and tiers have no semantics: they are purely technical units to regroup and align the text arbitrarily. It can be speakers, annotations, comments, etc including a mix, without constraint.

Tiers and segments can also be related to form a structure. We will call it here `parenting`, when a parent tier/segment has one or more child tiers/segments. This, in technical terms, will mean the child tier/segment requires the parent to exist to be of any use (it might otherwise not align). It is expected, if a tier has a parent, for all segments of that tier to have a parent segment from that parent tier:
```
Tier0 (parent=None)
    Segment0
    Segment1
Tier1 (parent=Tier0)
    Segment2 (parent=Segment0)
    Segment3 (parent=Segment0)
```
A segment cannot have its parent from another tier than the tier's parent; nor can a tier/segment have more than one parent. As such, the parenting system cannot be used for complex relations. 

As for `metadata`, it is all information surrounding that aligned text: information about the segment, about the tier, about the transcription, the speakers, the source or the whole corpus/project. 

# 1. Tiers

Tiers are stored as a list inside the Transcription object. It can be accessed directly, or by iteration, or by using the 'find()' method.
```
from conversion_data.Transcription import Transcription

trans = Transcription()              # creates an empty Transcription object
tier = trans.tiers[0]                # returns the first tier (error here, empty list)
for tier in trans:                   # iterates over the 'tiers' list
    break
index, tier = trans.find("name")     # returns a tuple with the tier
                                     # and its index in the 'tiers' list
```
The Transcription object doesn't provide a dictionary and users should create their own, should they find a need for it. 
```
d_tiers = {}
for a in range(len(trans)):
    tier = trans.tiers[a]            # for each tier...
    d_tiers[tier.name] = (a,tier)    # uses the tier's name as key
ind,tier = d_tiers.get("name")       # same as 'find()' but better
```
Tiers can be added manually or through the 'addtier()' method:
```
from conversion_data.Transcription import Tier

trans.tiers.append(Tier())           # manually adds a tier
trans.addtier()                      # ~same
trans.addtier("name",start,end,0)    # inserts a tier at index 0
trans.tiers.insert(0,                # ~same
            Tier("name",start,end) 
```
And they can be removed manually or through the 'removetier()' method:
```
trans.tiers.pop(0)                  # removes tier at index 0
trans.removetier(0)                 # ~same
```
The methods are meant to provide additional checks on the Transcription's `parenting` structure. To understand that, let's peruse the Tier object:
```
tier = trans.tiers[0]              # gets a tier
    # basic properties
tier.name = ""                     # how the tier is named (string)
tier.start = -1.; tier.end = -1.   # tier timestamps (float)
tier.truetype = ""                 # whether to handle segments by timestamps 
                                   # or by ids (string)
    # parenting properties
tier.parent = ""                   # tier's parent by name (string)
tier.pindex = -1                   # tier's parent by index (integer)
tier.children = []                 # tier's children by index (list<integer>)
```
When inserting a tier manually, 'pindex' and 'children' properties of other tiers can be affected. 

# 2. Segments

[Segments](https://github.com/DoReCo/multitool/wiki/Segment) are accessed at the tier level, either directly or through iteration:
```
seg = tier.segments[0]             # return the first segment (error here, empty list)
for seg in tier:                   # iterates over the 'segments' list
    break
```
The Transcription object provides no dictionary and users should create their own, should they find a need for it. There does exist methods to search for a segment by timestamps ('sethash()' and 'hash()') notably so as to approximate timestamps instead of having the exact mark, but those are slower and can prove unreliable.

Segments can be added manually or through the 'addsegment()' method, but can only be removed manually:
```
from conversion_data.Transcription import Segment()

tier.segments.insert(0,Segment())  # adds a segment object
tier.addsegment()                  # ~same
tier.segments.pop(0)               # removes that segment
```
Segments do also have a `parenting` structure to care about, but checking every other segment at each addition or removal would be too lengthy when a simple check, once all operations are done, is usually enough (see 'setstructure()'). 

As for a segment's properties:
```
seg = tier.segments[0]
    # basic properties
seg.start = -1.; seg.end = -1.     # timestamps (float)
seg.content = ""                   # transcription text (string)
seg.unit = True                    # whether this segment is a unit (bool)
    # parenting properties
seg.id = ""                        # id for parenting (string)
seg.ref = ""                       # reference to id (string)
```
Tiers rely on tier indexes for parenting, and default to tier names for their parent. Segments instead rely purely on segment ids. It is important to note that those ids are often altered, notably by 'setstructure()', meaning that it shouldn't be used as a segment's "name". 

A last remark about the `data` structure. It is easy to access tiers from the transcription, and to access segments from a tier. It is harder to navigate the `parenting` structure. But there can also be cases where one would want to access a tier from one of its segments, or the transcription from one of its tiers. For that purpose, segments and tiers have an extra-property 'tier' and 'trans' respectively, and the 'addsegment()' and 'addtier()' methods automatically fill that property. As a practical example:
```
1 def parentBySegment(tier):
2         # already parented
3     if tier.parent:
4         return (tier.pindex,tier.parent)
5         # We make dicts of ids
6     ld_segs = []
7     for ptier in tier.trans:
8         ld_segs.append({})
9         for seg in ptier:
10            ld_segs[-1][seg.id] = seg
11        # for each segment...
12    for seg in tier:
13            # We want a single 'ref' property
14        if not seg.ref:
15            continue
16            # We seek that 'ref' in our dicts
17        for a in range(len(ld_segs)):
18            id = ld_segs[a].get(seg.id)
19                # If the corresponding 'id' is there
20                # that tier must be the parent
21            if id:
22                tier.pindex = a
23                ptier = tier.trans.tiers[a]
24                tier.parent = ptier.name
25                ptier.addchild(tier.trans.find(tier.name)[0])
26                break
27            break
28    return (tier.pindex,tier.parent)
```
In this example, the function only takes a tier as parameter, meaning we don't have the Transcription object itself. However, on lines 7, 23 and 25, we use the 'trans' property from the Tier object to access it. 

This example also shows the `parenting` structure in action. Lines 6-10 show the creation of dictionaries on-the-fly for the purpose of this function -- which could prove inefficient to recreate for each tier to parent that way -- while lines 12-18 show the use of 'id' and 'ref properties to find a segment's parent. Lines 22-25, finally, show ho to parent tiers, with line 25 using the 'addchild()' to ensure the parent tier has our tier registered as a child.

In general, it is simpler for users to rely on 'setstructure()' at the transcription level to ensure all parenting informations are set. 

# 3. Metadata

