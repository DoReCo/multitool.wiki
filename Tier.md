A tier is a set of [Segments](https://github.com/DoReCo/multitool/wiki/Segment): it is basically one set of time-aligned data in a [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription). That set can be of any type: transcription, translation, annotation, speaker, comment, etc. 

The `Tier` class is in the 'Transcription.py' file, itself in the 'conversion_data.conversion' folder.

Calling len() or iterating over that class will return the length or iterate over its set of Segments. A custom copy() method ensures full copy of the object. 

[1. Properties](#properties)
* [1.1. name](#pname)
* [1.2. time](#ptime)
* [1.3. segments](#psegs)
* [1.4. type](#ptype)
* [1.5. parenting](#parent)
* [1.6. metadata](#pmeta)

[2. Methods](#methods)
* [getsegtree()](https://github.com/DoReCo/multitool/wiki/gettree()#tier)

[3. Remarks](#remarks)

# 1. Properties <a name="properties"></a>

The class's properties are:
* 'name' : (string, default empty) the tier's name
* 'start' : (float, default '-1.') the starting time
* 'end' : (float, default '-1.') the ending time
* 'segments' : (list, default empty) a list of `Segments`
* 'type' : (string, default empty) the tier's type
* 'truetype' : (string, default empty) how the tier is actually aligned (time code or reference)
* 'parent' : (string, default empty) the parent tier's name
* 'pindex' : (int, default '-1') the parent tier's index
* 'children' : (list, default empty) a list of tier indexes
* 'trans' : (Tier, default None) the tier's `Transcription` object
* 'metadata' : (dict, default empty) a dictionary of metadata

Additional properties ('level' and 'thash') are basically deprecated and can be ignored.

## 1.1. Name <a name="pname"></a>

So let's say we want to create a new Tier. It can be created completely empty:
```
from conversion_data.conversion import Transcription, Tier

trans = Transcription()      # we need a Transcription instance for this example
tier_0 = Tier()              # creates an independent tier 'tier'
trans.addtier()              # creates a tier dependent on our Transcription 'trans'
trans.addtiers()             # creates a tier dependent on our Transcription 'trans'
```
With the above code, we have created three empty tiers: one independent in variable 'tier_0' and two stored in 'trans'. All are identical in content and the first thing we want, including for the softwares that will display them, is a name to set them apart.
```
count = 0; tier_0.name = "tier_0"
for tier in trans:
    count += 1; tier.name = "tier_"+str(count)
```
Now, each tier has a different name, incremented from 0 to 2. Note that in practice and for corpus linguistics, those names will usually contain metadata for humans about the speaker, the type of annotation, etc, on arbitrary conventions. Since it is arbitrary, [import/export](https://github.com/DoReCo/multitool/wiki/Importing,-Exporting) never automatically parses it: the user would have to parse that manually:
```
for tier in trans:
    tier.metadata['speaker'],tier.type = tier.name.split("_",1)
    tier.name = tier.type
```
We have iterated over every Tier object in our transcription and used a naming convention "speaker_type" to fill the information the import couldn't provide. We've also renamed the tiers with only the type, possibly because we'll export in a format that stores speakers. 

## 1.2. Time <a name="ptime"></a>

A tier's starting and ending times can vary depending on the format. It can either be the start of its first segment and end of its last; or it can be the start and end of the transcription itself. Most often this information is not important for corpus linguistics, and therefore automatically assigned purely as a technical matter.
```
tier_0.checktime()                                    # automatic assignment
trans.checktime()                                     # automatic assignment
for tier in trans:
    tier.start = trans.start; tier.end = trans.end    # manual assignment
```
Calling 'checktime()' at a Tier level will assign time codes according to that tier's segments. Calling 'checktime()' at the Transcription level will assign time codes according to the transcription's own start/end times (which is what our manual loop also does).

Note that the Transcription's 'checktime()' will also try to adjust the first and last segments' time codes accordingly: caution is advised. Conversely, manual assignment can cause a discrepancy between the tier and its segments: if an export format could break on such a discrepancy, it will usually automatically reassign those time codes.

## 1.3. Segments <a name="psegs"></a>

The core function of a `Tier` is to contain a set of `Segments`. This is done by the 'segments' property. For corpus linguistics, that set is meant to be ordered by time codes from earliest to latest. In practice, there is no guardrail as the goal is to preserve data as much as possible: what the user wants is what the user gets.
```
tier_0.segments.append(Segment(4.5,5.1,"think"))   # we manually add an empty segment to tier_0
tier_0.addsegment(0,4.3,4.5,"I")                   # we do the same with a dedicated method
```
Using the dedicated 'addsegment()' method is only useful for code brevity and in specific cases. It will simply call 'insert()' on the 'segments' list, using the first property, here '0', as index.

Editing a segment is done purely manually: meaning it must be accessed either directly in the list or through iteration. The latter case being costly for individual or few segment(s), the user might want to create an ad hoc dictionary instead; iteration is for operations involving all segments.
```
tier_0.segments[1].content = "are"    # direct manipulation
for seg in tier_0:                    # iteration
    if seg.content == "I":
        seg.content = "We"; break
```
Deleting a segment can only be done manually. The main reason being that data should be preserved and as such, segment deletion is the exception. Given the [Segment](https://github.com/DoReCo/multitool/wiki/Segment) structure, notably ids, deleting a segment can break the transcription. Additionally, deleting a segment mid-list can be a costly operation. 
```
tier_0.segments.pop(0)    # manual deletion
```
A dedicated method to delete a (set of) segment(s) could be devised, relying on [getsegtree()](https://github.com/DoReCo/multitool/wiki/gettree()#tier) to delete the corresponding children segments, but so far there has never been a need for it: users would do such deletions through annotation softwares.

## 1.4. Type <a name="ptype"></a>

