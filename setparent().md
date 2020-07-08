<a name="up"></a>This method can be found in the [Segment](https://github.com/DoReCo/multitool/wiki/Segment) and [Tier](https://github.com/DoReCo/multitool/wiki/Tier) classes. We'll review both here as they do essentially the same thing.

The method's purpose is to safely set parent and children properties for `Segment` and `Tier` objects. 

This is done for the [transcription's structure](https://github.com/DoReCo/multitool/wiki/Structuring-the-transcription). To try and make that structure easier of access and use, pointers were introduced and the present method 'setparent()' is part of that effort.

[1. setparent()](#setp)
* [arguments](#parg)
* [returns](#pret)
* [example(s)](#pexs)
[2. Remarks](#rem)

# 1. setparent()

## Arguments <a name="parg"></a>
The function is overloaded. It only takes one argument that can be:
* 'name'        :    (string) the parent's name
* 'ind'         :    (integer) the parent's index
* 'seg/tier'    :    (pointer) the parent itself
It can also take no argument, in which case it will be equivalent to 'setparent(None)'. 

## Returns <a name="pret"></a>
It returns nothing upon completion, but sets 'ref' and 'ppoint' properties for the `Segment`, 'parent, 'pindex', 'ppoint' for the `Tier` and in the latter case also deals with the parent(s)'s 'children' and 'cpoints' properties.

If invalid names/indexes are entered as arguments, the function will revert to 'setparent(None)', meaning all parenting will be erased, all properties emptied.

Note that a tier object outside the transcription's list is a valid argument and will be parented, but the 'pindex' property will be set to '-1'.

## Example(s) <a name="pexs"></a>
Let's say we have three tiers, tiers 0-2, with tier_2 being a child of tier_1:
```
- tier_0
- tier_1
  - tier_2
```
We now want to change that hierarchy by making 'tier_0' the parent of 'tier_2':
```
tier_2.setparent(tier_0)         # by pointer
tier_2.setparent("tier0")        # by name
tier_2.setparent(0)              # by index
```
The method has removed tier_2 as a child of tier_1 and added tier_2 as a child of tier_0. 

However, even though we did change the tier hierarchy, the segment hierarchy hasn't changed and is therefore now incoherent: the 'tier_2' segments still point to segments of 'tier_1'. 

If we assume all tiers have the same number of segments, we can simply re-parent everything:
```
for a in range(len(tier_2)):
    tier_2.segments[a].setparent(tier_0.segments[a])
```
The loop above will re-attribute every segment of tier_2 to a parent segment in tier_0. Note here that tier_1 segments don't have to be altered as they do not store child properties.

In practice, attributing new parents for the segments is far more complex, which is why 'setparent()' doesn't deal with it directly: we don't know what case will arise; whether it will be a 1-to-1 equivalence as above, or if time codes can be used, or segment content, etc. All 'setparent()' can do is provide a safe way, once the relation is known, to establish it. 

# 2. Remarks
While 'setparent()' provides a safe way to tamper with a transcription's structure, the user should still remain vigilant. 
* 'setparent()' at the tier level will only set the tier's parent, not its segments
* 'setparent()' will remove all parenting for that object if the parameter is invalid
The philosophy behind it is that the user wants that parent set, so if it is an invalid parameter, the user wants that invalid parameter and the result will reflect it. 