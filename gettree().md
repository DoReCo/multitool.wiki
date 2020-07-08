<a name="up"></a>This method can be found in the [Segment](https://github.com/DoReCo/multitool/wiki/Segment) class, with its variation 'getsegtree()' in the [Tier](https://github.com/DoReCo/multitool/wiki/Tier) and [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription) classes. We'll review both here as they do essentially the same thing.

The method's purpose is to return all parent and children segments for a given (set of) segment(s). 

By 'parent' and 'children' we mean a structure relying on the [ids](https://github.com/DoReCo/multitool/wiki/Segment#pids) system, where a segment's parent is the segment it refers to; and the segment's child(ren) is/are the segment(s) that refer to it. 

[1. gettree()](#seg)
* [arguments](#sargs)
* [returns](#sret)
* [example(s)](#sexs)

[2. getsegtree()](#tier)
* [arguments](#targs)
* [returns](#tret)
* [example(s)](#texs)

[3. getfulltree()](#full)
* [arguments](#fargs)
* [returns](#fret)
* [example(s)](#fexs)

[4. Remarks](#remarks)

# 1. gettree() <a name="seg"></a>

## Arguments <a name="sargs"></a>
* t_ind : (integer,default -1) the tier index
* s_ind : (integer,default -1) the segment index

No argument needed: tier and segment indexes are automatically retrieved if not provided.

## Returns <a name="sret"></a>
* l_master : (list<tuple>) the list of parent and children segments

Each tuple contains:
* (integer) a tier index
* (integer) that tier's parent/child index
* (list<integer>) a list of segment indexes
* (integer) their parent/child segment index

Tuples are in order from the highest parent (with child tier/segment indexes) to the current segment, then to the last children (with parent tier/segment indexes). Children segments are regrouped by tier (following the tier parenting order) in linear order within that tier (from first to last segment). 

If the Segment has no tier, the list is simply returned empty, without warnings.

## Example(s) <a name="sexs"></a>

A typical case is having a sentence, divided in words, divided in morphemes, and both words and morphemes are glossed. The structure thus could look like this:
```
0 sentences
1 - words
2 -- w_gloss
3 -- morphemes
4 --- m_gloss1
5 --- m_gloss2
```
Assuming each of those corresponds to a Tier, that means we have a Transcription with six Tiers. We can use parent/children properties to reproduce the structure:
```
from conversion_data.conversion import Transcription

trans = Transcription()                                      # creates a new transcription
l_names = [("sentences",""),("words","sentences"),           # our tier names (and their related tier)
           ("w_gloss","words"),("morphemes","words"),
           ("m_gloss1","morphemes"),("m_gloss2","morphemes")]
for name,p_name in l_names:
    trans.addtier(name); trans.tiers[-1].parent = p_name     # add the tier and give it a parent tier
    trans.tiers[-1].checkparenting()                         # complete parent infos (indexes)
```
Now the 'morphemes' tier, for example, has two children ('m_gloss1' and 'm_gloss2') and is their parent tier, and so on. Note that 'sentences' has no parent: it is at the structure's top.

With this structuring in place, let's say we have a word and we would like to have all information related to it (Part-of-Speech, morphemes and their glosses...). We'll act as if our tiers weren't empty and that we knew the word we wanted. We'll use the 'gettree()' function to get all related information:
```
w_tier,w_ind = trans.find("words")    # get the tier
seg = w_tier.segments[x]              # get the segment (at index 'x')
l_segs = seg.gettree(w_ind,x)         # get the segments
```
We didn't need to provide 'w_ind' and 'x' but since we have that information already... We now have a list 'l_segs' containing tuples. Let's use that list.

What matters to us is only children segments (POS, morphemes and glossing), so we'll find our current segment first. 
```
pos = -1; seg = None
for a in range(len(l_segs)):    # for each tuple...
    tuple = l_segs[a]
    if tuple[0] == tuple[1]:    # ... the tier will be its own parent...
        pos = a; break
    elif tuple[0] == w_ind:     # ... or we can also check more directly.
        pos = a; break
```
As a reminder, in those tuples tiers above ours (ours is 'words', so above is only 'sentences') provide their child tier index (tuple[1]), while tiers below ours (that would be 'w_gloss', 'morphemes', etc) provide their parent tier index. But our tier will provide itself. So even if we don't have our tier's index, we can easily tell which tuple is ours.

From there, we have all relevant information related to that segment (word). We can access it using indexes:
```
for a in range(pos+1,len(l_segs)):    # for each child tier
    tuple = l_segs[a]
    ctier = trans.tiers[tuple[0]]     # the tier
    print(ctier.name+":")
    for ind in tuple[2]:
        cseg = ctier.segments[ind]    # the segment
        print("\t"+cseg.content)
```
Here we only use it to print the tier's name and the segments' content. One typical use would be to attribute time boundaries to the children segments:
```
dur = seg.end-seg.start                          # our segment duration
for a in range(pos+1,len(l_segs)):
    ctier = trans.tiers[l_segs[a][0]]
    if ctier.type == "time":                     # there should already be timestamps here
        continue
    l_csegs = l_segs[a][2]                       # list of child segments on that tier
    ls = len(l_csegs)                            # we get a divider
    for a in range(ls):
        cseg = ctier.segments[l_csegs[a]]
        cseg.start = seg.start+(dur*(a/ls))      # get start time
        cseg.end = seg.start+(dur*((a+1)/ls))    # get end time
```
In this example, we attribute artificial time boundaries to the children segments. Another example could be checking how many morphemes that word has, etc. It is particularly useful to switch from a partition structure, as used by the [multitool](https://github.com/DoReCo/multitool/wiki), to more linear structures in given formats when exporting.

# 2. getsegtree() <a name="tier"></a>

## Arguments <a name="targs"></a>

For the Tier class, arguments are:
* t_ind : (integer, default -1) the tier index
* l_ind : (list<integer>, default empty) a list of segment indexes

For the Transcription class, there is only:
* l_segs : (list<(t_ind,l_ind)>, default empty) a list of tuples for Tier getsegtree() methods

If no argument is provided, all segments from all tiers (or just all segments at the Tier level) will be selected.

## Returns <a name="tret"></a>

For the Tier class, returns:
* l_master : (list<list<tuple>>, default empty) for each segment in 'l_ind' its list of tuples

For the Transcription class, returns:
* l_master : (list<list<list<tuple>>>, default empty) for each tier in 'l_segs', for each segment in 'l_ind'...

The Transcription class's method simply calls for each tier's 'getsegtree()' method, but the Tier class's method doesn't rely on the Segment class's 'gettree()' method: it has its own code, notably so as to not rebuild a dictionary each time. 

## Example(s) <a name="texs"></a>

'getsegtree()' methods are meant to do the same as 'gettree()', but at higher levels. Using the same six tiers structures as in the above example:
```
l_master = trans.getsegtree()               # do it for all segments of all tiers
l_master = trans.getsegtree([(w_ind,[x])])  # do it only for segment 'x' in tier "words"
l_segs = l_master[0][0]                     # identical to 'l_segs = seg.gettree()'
```
At the Transcription level, we can store parent/child segments for virtually every segment in our transcription, or be more selective. In the latter case, the information we obtained is exactly the same as with the Segment level above.

Likewise at the Tier level:
```
l_master = w_tier.getsegtree()              # do it for all segments in that tier
l_master = w_tier.getsegtree(w_ind,[x])     # do it only for segment 'x'
l_segs = l_master[0]                        # identical to 'l_segs = seg.gettree()'
```
Note that, at the Transcription level, if no argument is given then all tiers are processed, and returned, in tier order (their order in the 'tiers' list), not according to the tier structure (parent-to-children).

# 3. getfulltree() <a name="full"></a>

## Arguments <a name="fargs"></a>
* t_ind : (integer, default -1) the tier index
* l_ind : (list<integer>, default empty) a list of segment indexes
* dict  : (boolean, default False) a **kwarg, whether to return a dictionary or not

No argument needed: tier and segment indexes are automatically retrieved if not provided.

## Returns <a name="fret"></a>
Either (dict==False):
* l_master : (list<tuple>>, default empty) the list of parent and children segments
Or (dict==True):
* l_master : (dict<integer:list<integer>>, default empty) the dictionary of parent and children segments

If a dictionary is returned, the keys are tier indexes and the values are list of segment integers. The segment itself is still contained in it and so its tier index will be among the keys.

## Example(s) <a name="fexs"></a>

While 'gettree()' and 'getsegtree()' seek to return parent and children segments, they don't return all segments in that hierarchy. 'getfulltree()' will also seek segments that are children of parent segments. To illustrate:
```
- Tier_0     seg1 seg2
  - Tier_1   seg3 seg4 seg5
  - Tier_2   seg6 seg7 seg8
    - Tier_3 seg9 seg10 seg11 seg12 seg13
```
Let's assume four tiers 0-3, and that we want to check all segments for 'seg10' in tier_3. With 'gettree()', we'll obtain, say, 'seg1-seg6-seg10'. That is, 'seg1' and 'seg6' are parent segments of 'seg10'. With 'getfulltree()' however, we'll obtain, say, 'seg1-seg3-seg4-seg6-seg10'. What happened? Well, 'seg3' and 'seg4' are children of 'seg1'. They are indirectly related to our own segment 'seg10'. 

For our segment's children, 'gettree()' and 'getfulltree()' are equivalent, but as for its parent segments, 'getfulltree()' can return more segments by exploring the complete hierarchy. 
```
d_master = seg10.getfulltree(3,2,True)    # get the dictionary
l_segs = d_master.get(1)                  # get segment indexes from tier_1
for ind in l_segs:                        # get each segment
    seg = seg10.tier.trans.tiers[1].segments[ind]
```
In general, exports should only require 'gettree()' while for analysis purposes 'getfulltree()' can be more interesting. 

# 4. Remarks <a name="remarks"></a>

The 'gettree()' method is specifically for the segment structure. For the tier structure, 'getparents()' (in the Transcription class) and '[getallchildren()](https://github.com/DoReCo/multitool/wiki/getallchildren())' (in the [Tier](https://github.com/DoReCo/multitool/wiki/Tier) class) are the methods used. No 'gettree()' equivalent exists for tier structure. 

The tuples returned can be daunting, notably due to relying on integers. Each tuple corresponds to a tier, with the first two variables related to the tier; and the last two variables related to the segments. 