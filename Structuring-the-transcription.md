<a name="up"></a>A [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription) contains a list of [tiers](https://github.com/DoReCo/multitool/wiki/Tier), each of which containing a list of [segments](https://github.com/DoReCo/multitool/wiki/Segment). By default, those are independent from each other but users may want to set a hierarchy among them.

This can be called a 'structure', 'hierarchy' or 'dependencies'. The [multitool](https://github.com/DoReCo/multitool/wiki) calls it 'parenting'. 

1. [Principle](#princ)
2. [Ids](#ids)
3. [Parents](#par)
4. [Pointers](#point)
5. [Remarks](#rem)

# 1. Principle <a name="princ"></a>

Note that this is different from multi-level annotations proper, where a segment of one tier might refer to several segments of several other tiers. This would require a completely different system (currently 'segment.metadata', as of 08.07.2020) and trying to use the system presented here for this purpose would break operations and exports. A segment/tier hierarchy is a purely one-to-one relationship where a segment has a single parent segment (or none) and a tier has a single parent tier (or none).

To illustrate:
```
Transcription tiers:
- 0_'Sentences'
  - 1_'sentence translation'
  - 2_'words'
    - 3_'word translation'
    - 4_'part-of-speech'
    - 5_'morphemes'
      - 6_'morpheme translation'
      ...
- 17_'notes'
```
Here we have 18 tiers, from-0-to-17. Some are independent, like '17'. In that case tier_17 has no 'parent' and no 'child'. The others either have a 'parent', one or more 'children', or both. A 'parent' is simply a tier above in the hierarchy; a 'child', a tier below in the hierarchy. As such, tier_0 ('Sentences') has no parent but two children (plus sub-children) while tier_2 has one parent, tier_0, and three children, tiers 3-5 (plus sub-children). Tier_6 has tier_5 for parent (plus super-parents) and so on. 

The [Tier](https://github.com/DoReCo/multitool/wiki/Tier) class only stores direct parent and children: it can only have only one parent but however many children. For obvious reasons, if tier_5 stores tier_6 as its child, tier_6 should be storing tier_5 as its parent; the system must be coherent.

Likewise, segments can also have parents and children. Again, to illustrate:
```
Tier 0: a1:'i went to the park' a2:'it was cold' ...
Tier 2: a23:'i' a24:'went' a25:'to' ... a28:'it' a29:'was' ...
Tier 4: ... a107:'verb:spast' a108:'prep' ... a111:'pro:det' ...
```
Here we display the partial content of three tiers, that is, their segments(' content). Segment 'a1' is a sentence and segments a23-25 are words related to it, just as segments a28-29 are related to sentence a2. Therefore 'a1' is the parent of a23-25, etc.

The [Segment](https://github.com/DoReCo/multitool/wiki/Segment) class only stores the direct parent: it can only have one parent (or none). For obvious reasons, the parent segment should be from a parent tier; the system must be coherent. Ideally, all segments from a tier that has a parent should also have a parent, although that is not always necessary: it should still be desirable and achieved if at all possible. 

# 2. Ids <a name="ids"></a>

The [segment relies on ids](https://github.com/DoReCo/multitool/wiki/Segment#pids) to keep track of parents. Each 'segment' is attributed a unique 'id' property in the form of a string. A 'ref' property then stores the id of the parent segment. 
```
seg1.id = "a1"; seg23.id = "a23"    # manually setting ids
seg1.ref = ""                       # no parent segment
seg23.ref = seg1.id                 # parent segment (id 'a1')
```
This system simply mirrors how file formats store that information. This makes retrieving the actual parent segment rather cumbersome however. Here is with lists:
```
tier_0 = seg.tier.trans.tiers[seg.tier.pindex]
pos = 0; lt = len(tier_0); pseg = None
for seg in tier_2:
    for a in range(pos,lt):
        pseg = tier_0.segments[a]
        if seg.ref == pseg.id:
            pos = a+1; break
    ...
```
And here is with dictionaries:
```
tier_0 = seg.tier.trans.tiers[seg.tier.pindex]
d_segs = {}
for seg in tier_0:
    d_segs[seg.id] = seg
for seg in tier_2:
    pseg = d_segs.get(seg.ref)
    ...
del d_segs
```
While the latter is more convenient, it still requires building a local dictionary with little gain if, as the lists assume, segments are in linear order, as is usually the case for corpus linguistics.

Setting parents is usually quite fast, since a single property is required, and the only trouble is obtaining the id.

# 3. Parents <a name="par"></a>

The [tier relies on parenting](https://github.com/DoReCo/multitool/wiki/Tier#parent) to keep track of parents and children. This is constituted by three properties:
* parent      (string)
* pindex      (integer)
* children    (list<integer>)
The first two (parent/pindex) track the parent tier while the third (children) tracks the child tiers. The 'parent' property tracks the parent tier's name while the 'pindex' property tracks its position (index) in the transcription's list of tiers. 
```
tier_0.parent = ""             # no parent
tier_2.parent = tier_0.name    # parent by name
tier_0.pindex = -1             # no parent
tier_2.pindex = 0              # parent by index
tier_0.children = [1,2]        # children by index
tier_2.children = [3,4,5]      # idem
```
It is clearer here that only direct parents/children are stored within a given tier/segment, as the children lists only list direct children indexes. [getallchildren()](https://github.com/DoReCo/multitool/wiki/getallchildren()) and [gettree()](https://github.com/DoReCo/multitool/wiki/gettree()) should be used to extend the search to all parents/children, direct or indirect.

The 'parent' property mirrors how file formats store that information, while the index system is for automatic retrieval. It is however different from the id system the segments use and a bit cumbersome too:
```
parent_tier = tier.trans.tiers[tier_2.pindex]    # retrieval by index
parent_tier = tier.trans.find(tier_2.parent)     # retrieval by name
parent_tier = None                               # idem without 'find()'
for tier in tier.trans:
    if tier.name == tier_2.parent:
        parent_tier = tier; break
d_tiers = {}                                     # idem with dict
for tier in tier.trans:
    d_tiers[name] = tier
parent_tier = d_tiers.get(tier_2.parent)
```
Here 'trans' is a [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription) object stored as a pointer in the 'tier' object. Note that the 'find()' method doesn't use a dictionary: it does loop through all tiers.

Setting parents and children can also be cumbersome, notably to main the system's coherence. Each time one property is modified, all other properties should follow suit, and the parent tiers are affected too:
```
tier_2.parent = "sentence translation"    # tier_2 change of parent
tier_2.pindex = 1                         # requires a new index
tier_0.children.remove(2)                 # requires child removal
tier_1.addchild(2)                        # requires child addition
```
This usually means accessing the previous parent tier before edition, and the new parent tier after edition, which adds to the burden. Not doing so creates incoherences that can break operations and exports.

# 4. Pointers <a name="point"></a>

Given that 'ids' and 'parents' were cumbersome and different of use, a third system was implemented relying on pointers to unify them. This system relies on two properties:
* 'ppoint'    (pointer)
* 'cpoints'   (list<pointer>)
By pointer we mean that the property points to the object itself. The 'ppoint' property stores the parent object while 'cpoints' stores the children objects. Segments have the 'ppoint' property while tiers have both 'ppoint' and 'cpoints'. 
```
tier_0.ppoint = None                # no parent
tier_2.ppoint = tier_0              # parent pointer (tier)
tier_0.cpoints = [tier_1,tier_2]    # children pointers (tier)
seg1.ppoint = None                  # no parent
seg23.ppoint = seg1                 # parent pointer (segment)
```
This way, direct access to the parents and children is provided, making for quick and unified search:
```
parent_tier = tier_2.ppoint    # retrieval by pointer (tier)
parent_seg = seg23.ppoint      # retrieval by pointer (seg)
```
That said, manual edition becomes even more burdensome: segments require editing both 'ref' and 'ppoint' while tiers require editing 'parent,pindex,ppoint' and 'children,cpoints' for the old and new parent tiers.
```
tier_2.ppoint = tier_1         # tier_2 change of parent
tier_2.parent = tier_1.name    # requires a new name
tier_2.pindex = 1              # requires a new index
tier_0.children.remove(2)      # requires child removal
tier_0.cpoints.remove(tier_2)  # requires child pointer removal
tier_1.addchild(2)             # requires child addition
tier_1.cpoints.append(tier_2)  # requires child pointer addition
```
This is why manual edition of parenting relationships, when involving pointers, should be left to the dedicated [setparent()](https://github.com/DoReCo/multitool/wiki/setparent()) method for both segments and tiers.

Note also that both tier and transcription classes have a 'cleanp()' method to set all 'ppoint' properties to 'None', as well as all 'cpoints' properties to '[]'. This way, any forgotten pointer (of objects still in the transcription) can be dealt with, after which the 'setstructure()' method can reset those pointers according to ids or parent/pindex and ensure the systems' coherence.

It is also possible to set segment pointers using ids with the 'setids()' method in the tier class; or set segment pointers using time codes with the 'settimestamps()' method in the tier class. In both cases, it will only alter pointers, and its success will depend purely on whether ids/refs are properly set or if time codes are properly aligned (children segments should not be partly or fully outside the parent's time codes). 
```
tier_2.trans.cleanp()          # cleaning all pointers from all tiers and segments
tier_2.setids()                # setting tier_2 segment pointers using ids/refs
tier_2.settimestamps()         # setting tier_2 segment pointers using time codes
for seg in tier_2:             # setting 'ref' according to the obtained pointers
    seg.ref = seg.ppoint.id    
```
Note that in the above illustration, a subsequent operation sets 'ref' properties for all segments: this should only be done if users are absolutely certain that the pointers are right. Pointers should be set according to 'ref', never the opposite. In this case however we assume time codes were right and therefore resorted to this to keep the system coherent.

# 5. Remarks <a name="rem"></a>
Problems remain to ensure the safe manipulation of a transcription's structure. Users should be aware that:
* When copying a tier, the copy will retain 'parent', 'pindex' and 'children' properties intact, but 'ppoint' and 'cpoints' will be cleaned. 
* When removing a tier, the pointers will keep pointing to it (and its segments). The 'removetier()' method at the transcription level has yet to be revised to deal with that.
* Likewise, the 'addtier()' method at the transcription level has yet to be revised and will break 'pindex' and 'children' properties. 
In short, the 'ref' property for the segment and the 'parent' property for the tier are the most reliable trackers of parent-child relations. Indexes can break and pointers can lead to objects that should not exist anymore, or to objects they shouldn't be a child/parent of anymore. 

But as long as the user is careful, pointers will provide the most practical way to access data within the transcription's structure.