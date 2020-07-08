<a name="up"></a>This method can be found in the [Tier](https://github.com/DoReCo/multitool/wiki/Tier) class. Its purpose is to return all child tiers recursively.

By 'parent' and 'children' we mean a structure relying on [tier indexes](https://github.com/DoReCo/multitool/wiki/Segment#pids), where a tier's parent is the tier it depends on / is subordinated to; and the tier's child(ren) is/are the tier(s) that depend on it / are subordinated to. 

[1. getallchildren()](#tier)
* [arguments](#targs)
* [returns](#tret)
* [example(s)](#texs)

[2. Remarks](#remarks)

# 1. getallchildren() <a name="tier"></a>

## Arguments <a name="targs"></a>
* mode :  (integer,default 1) the mode
* index : (integer,default -1) this tier's own index

No argument needed: 'index' automatically retrieved.

## Returns <a name="tret"></a>
* l_struct : (list<tuple>) the list of child tiers (including itself).

Each tuple contains:
* (integer) a tier index
* (integer) that tier's parent index
* (list<integer>) that tier's 'children' list

In mode '0', children are ordered by 'level', from highest to deepest; and within a level, linearly according to 'children' lists. In mode '1', children are ordered linearly following 'children' lists recursively.

If the tier has no child, it will still return one tuple (itself) in 'l_struct'. 


## Example(s) <a name="texs"></a>

A typical case would be to delete a tier. Due to parenting, other tiers (children) might rely on it and its deletion would make an exported format fail. Therefore, we would first want to check if any tier depends on it. Let us build such a structure first:
```
from conversion_data.conversion import Transcription

trans = Transcription()                             # empty transcription                       
for a in range(0,10):
    trans.addtier("tier_"+str(a))                   # create the tier
    if a > 0:                                       # set the parent
        trans.tiers[a].parent = "tier_"+str(a-1)
trans.checkstructure()                              # global check
```
Note that we call 'checkstructure()' to avoid writing a loop over 'checkparenting()' for each tier. This fills 'pindex' and 'children' for us.

We now have ten tiers, from 'tier_0' to 'tier_9', each parent of the next. If we wanted to delete, say, 'tier_4', we would have to check which tiers depend on it ('tier_5' and ongoing):
```
l_struct = trans.tiers[4].getallchildren()          # get all children tiers
for a in range(len(l_struct),0,-1):
    trans.tiers.pop(l_struct[a][0])                 # remove children tiers
trans.tiers.pop(4)                                  # remove the tier
```
In this case we decide to remove all children tiers too. Note that we don't loop over the entire list of children: the first tuple is always our own tier, here 'tier_4'. In this case 'l_struct' has indexes [4,5,6,7,8,9] and we removed 'tier_9', then 'tier_8', etc. (Note: this being Python, we leave actual deletion to the garbage collector.)

Since each tier is simply the parent of the next, choosing a 'mode' here would have no incidence: the result would be equivalent. But in practice, structures can be more complex. 
```
for a in range(4,6):
    trans.tiers[a].parent = "tier_1"               # new parents
    trans.tiers[a].checkparenting()                # local check
for a in range(8,10):
    # same for 'tier_2'
trans.tiers[2].parent = "tier_0"; trans.tiers[2].checkparenting()
```
Here we assigned tiers 4 and 5 to 'tier_1', that now has [2,4,5] as children. 'checkparenting()' will handle 'pindex' and 'children' including on other tiers. We also assigned tiers 8 and 9, to 'tier_2', that now has [3,8,9] as children. And finally we assigned tier 2 to 'tier_0', that now has [1,2] as children. The final structure is:
```
tier_0
- tier_1
-- tier_4, tier_5
--- tier_6
---- tier_7
- tier_2
-- tier_3, tier_8, tier_9
```
This structure has 4 'levels' of depth, with 'tier_0' being at level 0 and 'tier_7' being at level 4. Now, let's recover all children from 'tier_0':
```
tier_0 = trans.tiers[0]
tier_0.getallchildren(0)    # mode 0
tier_0.getallchildren(1)    # mode 1
tier_0.getallchildren()     # default mode 1
```
In mode 0, this is what we obtain:
```
[
    (0,0,[1,2])      # level 0
    (1,0,[4,5])      # level 1
    (2,0,[3,8,9])
    (4,1,[])         # level 2
    (5,1,[6])
    (3,2,[])
    (8,2,[])
    (9,2,[])
    (6,5,[7])        # level 3
    (7,6,[])         # level 4
]
```
As a reminder, the tuple contains (tier_index, parent_tier_index, list_of_children_indexes). Meaning (3,2,[]) reads ('tier_3' with parent 'tier_2' and no child tier).

The first tuple is always the tier itself. By level 2, tiers follow the order at which children were introduced: 'tier_1' children first, then 'tier_2' children. Level 3 tiers don't appear before level 2 tiers are exhausted. 

In mode 1, this is what we obtain:
```
[
    (0,0,[1,2])
    (1,0,[4,5])
    (4,1,[])         # tier_1 children
    (5,1,[6])
    (6,5,[7])        # tier_5 children
    (7,6,[])         # tier_6 children
    (2,0,[3,8,9])
    (3,2,[])         # tier_2 children
    (8,2,[])
    (9,2,[])
]
```
As soon as we meet a child that has children, we start listing the children, and this recursively. If tier 5 had an additional child 'tier_a', it would wait until after 'tier_7' but before 'tier_2' to appear.

Obviously, mode 1 is more adapted to loops and is generally used, hence it being the default argument.

# 1. Remarks <a name="remarks"></a>

The 'getallchildren()' method is meant to dynamically access the parenting structure for this tier.

It has a comparable 'getparents()' method at the [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription) level that iterates over 'getallchildren()'. This will provide a parenting structure for the entire transcription. 

Note that 'getallchildren()' doesn't check whether those children still exist: if one doesn't, the method will raise a 'ValueError' and crash. Hence all the 'checkparenting()' and 'checkstructure()' we did in the above examples. 