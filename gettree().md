This method can be found in the [Segment](https://github.com/DoReCo/multitool/wiki/Segment) class, with its variation 'getsegtree()' in the Tier class. We'll review both here as they do essentially the same thing.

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

# 1. gettree() <a name="seg"></a>

## Arguments <a name="sargs"></a>
* t_ind : (integer,default -1) the tier index
* s_ind : (integer,default -1) the segment index

No argument needed: tier and segment indexes are automatically retrieved if not provided.

## Returns <a name="sret"></a>
* l_master : (list<tuple>,default empty) the list of parent and children segments

Each tuple contains:
* (integer) a tier index
* (integer) that tier's parent/child index
* (list<integer>) a list of segment indexes
* (integer) their parent/child segment index

Tuples are in order from the highest parent (with child tier/segment indexes) to the current segment, then to the last children (with parent tier/segment indexes). Children segments are regrouped by tier (following the tier parenting order) in linear order within that tier (from first to last segment). 

## Example(s) <a name="sexs"></a>

A typical case is having a sentence, divided in words, divided in morphemes, and both words and morphemes are glossed. The structure thus could look like this:
```
sentence
- words
- w_gloss
-- morphemes
-- m_gloss1
-- m_gloss2
```
Assuming each corresponds to a Tier, that means we have a Transcription with six Tiers 