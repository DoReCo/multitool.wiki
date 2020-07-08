<a name="up"></a>A tier is a set of [Segments](https://github.com/DoReCo/multitool/wiki/Segment): it is basically one set of time-aligned data in a [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription). That set can be of any type: transcription, translation, annotation, speaker, comment, etc. 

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
* [setparent()](https://github.com/DoReCo/multitool/wiki/setparent())
* [getsegtree()](https://github.com/DoReCo/multitool/wiki/gettree()#tier)
* [getallchildren()](https://github.com/DoReCo/multitool/wiki/getallchildren())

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
* 'ppoint' : (pointer, default None) the parent tier
* 'children' : (list, default empty) a list of tier indexes
* 'cpoints' : (list, default empty) a list of tiers
* 'trans' : (Tier, default None) the tier's `Transcription` object
* 'metadata' : (dict, default empty) a dictionary of metadata

Additional properties ('level' and 'thash') are basically deprecated and can be ignored.

## 1.1. Name <a name="pname"></a>

So let's say we want to create a new Tier. It can be created completely empty:
```
from conversion_data.conversion.Transcription import Transcription, Tier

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

Many formats offer more than a tier's name to sort them. While that additional information would fall under '[tier metadata](#pmeta)', due to early versions a dedicated property is set for storing it. The 'type' property is an arbitrary string like 'word', 'eng', etc. It has no technical meaning: it is, really, metadata.
```
tier_0.type = "word"
```
As a side note, what constitutes the 'type' can vary depending on the format. 

Another property, 'truetype', is its polar opposite: it is not metadata, it has technical consequences and will be edited dynamically. The 'truetype' tells, during export, how the tier segments should be aligned: either as 'time-alignement', using time codes, or as 'symbolic-subdivision', using ids. By default, time-alignment will be used. If the wrong 'truetype' is used, the exported file can be broken, or the export itself can fail.
```
tier_0.truetype = "time"    # will be time-aligned
tier_0.truetype = "ref"     # will be subdivided
tier_0.truetype = "else"    # meaningless, default time-alignment applies
```
Usually, 'truetype' is decided automatically upon import. If a user wants to change how a tier is stored, that user would have to change the 'truetype' and, of course, ensure that the tier segments have the needed information. Transforming a "ref" tier into a "time" tier requires giving that tier's segments valid time codes.
```
tier_2 = trans.tiers[1]    # pointer to our second tier in 'trans'
tier_2.truetype = "time"   # we want that tier to be time-aligned
trans.setchildtime()       # a function to give tiers time codes through parenting
```
With the above code, assuming tier_2 was of truetype "ref" and thus had a parent, the 'setchildtime()' method will have given it time codes. It will still have its parent, but upon export it will technically be aligned according to time codes, not ids. 

Now the important part: within the Tier class, 'truetype' determines how the tier should be handled. But that property is not exported and, generally, in the exported format 'type' will determine how the tier should be handled.

If the tier has no 'type', for formats where 'truetype' matters an automatic 'type' will be defined. But if a 'type' already exists, preserving data prevents the export from overwriting it. This means it is up to the user, on top of changing 'truetype' and ensuring the information is there, to edit 'type' accordingly. Otherwise, the resulting file can break or the export itself can fail.

## 1.5. Parenting <a name="parent"></a>

What the [multitool](https://github.com/DoReCo/multitool/wiki) calls parenting can also be called 'dependency' or 'structure', etc. It is a tier (or segment) hierarchy where one tier is subordinated to another and so on. This is represented by 'parent' and 'children' properties, hence the name 'parenting' here.

For the Tier, the parenting system relies on three properties: 'parent', 'pindex' and 'children'. 

The first two, 'parent' and 'pindex', indicate the parent tier: the tier that it is subordinated to, dependent upon. While 'parent' indicates that tier's name, 'pindex' is more technical and indicates its index in the transcription's tier list. Assuming no two tiers have the same name, one property lets us automatically retrieve the other, and most of the time users will fill 'parent'. 
```
tier_2.parent = tier_0.name    # assigning parent by name
trans.tiers[0].pindex = 1      # assigning parent by index
```
Why two properties? Simply put, 'parent' is how that information is usually stored in file formats. 'pindex' is how the 'multitool' handles it for internal operations.

The 'children' property is a list of tier indexes corresponding to all the child tiers, meaning tiers that depend upon / are subordinated to ours. Since child tiers are usually not stored in file formats, only indexes are used here. Note that this list only contains tiers directly assigned to ours: their own children don't appear here.
```
tier_0.children = [1]         # manual assignment
tier_2.addchild(0)            # automatic assignment
```
Given our decisions for parent tiers, tier_0 has tier_2 (index 1 in 'trans.tiers') as a child; and tier_2 has the first tier (index 0) as child. The dedicated 'addchild()' method ensures child indexes remain sorted from lowest to highest. 

As a side note, the 'level' property serves to store the 'depth' of parenting. Basically at what layer in the hierarchy the tier is. It is however nearly never used anymore.

Those properties will only give direct parent and children for a given tier. No dedicated method exists to get all parent tiers above ours; but '[getallchildren()](https://github.com/DoReCo/multitool/wiki/getallchildren())' does exist to get all children, recursively. 

## 1.6. Metadata <a name="pmeta"></a>

Metadata is rare, but not uncommon, at the Tier level. As a reminder, 'metadata' here means any information around the transcription, that is, any information outside the text and its alignment: type, date, author, etc.

This metadata is stored in a dictionary:
```
tier_0.metadata['type'] = tier_0.type                      # adds metadata
tier_0.metadata['speaker'] = tier_0.name.split("_",1)[0]   # idem
tier_0.metadata['lastChecked'] = "Never"                   # idem
```
That dictionary is arbitrary. It can be redundant with already existing information, like 'name' and 'type'. Normally, automatic operations should fully ignore it -- but in practice, at least one key is 'reserved': 'speaker' will store the speaker the tier is assigned to. 

Metadata is user-defined and as such unpredictable. Our 'lastChecked' metadata could be anything, date, name, code... We take care to store it as a string: this way while other users have no idea of what type of metadata we stored, they can at least expect only strings as values (which is how it is read from files anyway).

# 2. Methods <a name="methods"></a>

The Tier class is starting to have more methods:
* \_\_init\_\_() : initializes an empty Tier object
* copy() : returns a separate copy of the object
* checktime() : set the tier's start/end times using segments
* addsegment() : inserts a new Segment to the tier
* [setparent()](https://github.com/DoReCo/multitool/wiki/setparent()) : sets the tier's parent
* addchild() : inserts a new child index to the tier
* [getsegtree()](https://github.com/DoReCo/multitool/wiki/gettree()#tier) : gets all parent and children segments for (a) given segment(s)
* [getallchildren()](https://github.com/DoReCo/multitool/wiki/getallchildren()) : gets all children tier indexes
* checksegment() : adds False unit segments between True ones if need be
* setids() : sets segment parents according to ids
* settimestamps() : sets segment parents according to time codes

It also has methods dedicated to checking the tier's structure:
* checkparenting() : ensures the parent relation is fully valid
* checkids() : checks if all segments have reference ids
* checktimestamps() : checks if there are negative or overlapping segments

And finally, more technical methods:
* reclaim() : ensures all segments point to that tier with their 'tier' property
* content() : accesses the segment contents directly

As a reminder, calling 'len()' or iterating over the tier is equivalent to calling 'len()' or iterating over its 'segments' property.

# 3. Remarks <a name="remarks"></a>

A few remarks about the `Tier` class.
* This class makes no sense by itself. It is only understandable as part of a Transcription object.
* The 'trans' property is for that purpose, allowing access to the tier's transcription if need be.
* The parent/children system is burdensome and might need rework (pointing directly to the relevant tier (or None) rather than indexes, who can easily break and require costly checks.