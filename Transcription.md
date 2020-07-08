The whole [multitool](https://github.com/DoReCo/multitool/wiki) package has been built around a 'Transcription' class. This class is a container for all information contained in transcription files. 

The transcription class is in the 'Transcription.py' file, itself in the 'conversion_data.conversion' folder. 


Calling len() or iterating over that class will return the length or iterate over its set of [Tier](https://github.com/DoReCo/multitool/wiki/Tier/_edit)s. A custom copy() method ensures full copy of the object. A custom clear() function resets the object in an empty state.

[1. Properties](#properties) <a name="up"></a>
* [1.1. name](#pname)
* [1.2. format](#pformat)
* [1.3. time](#ptime)
* [1.4. tiers](#ptier)
* [1.5. timetable](#ptable)
* [1.6. metadata](#pmeta)

[2. Methods](#methods)
* [getsegtree()](https://github.com/DoReCo/multitool/wiki/gettree()#tier)

[3. Remarks](#remarks)

# 1. Properties <a name="properties"></a>

The class's properties are:
* 'name' : (string,default empty) the transcription's name
* 'format' : (string,default empty) the transcription's format
* 'start' : (float, default '-1.') the transcription's starting time
* 'end' : (float, default '-1.') the transcription's ending time
* 'tiers' : (list, default empty) a list of 'Tier' objects
* 'dictionary' : (unused)
* 'metadata' : a 'Metadata' object
* 'notes' : (list of strings, default empty) notes at the transcription level
* 'timetable' : (list of floats, default empty) an ordered list of timestamps

## 1.1. Name <a name="pname"></a>

Let us create an empty Transcription object. It doesn't require a name, but we can provide one:
```
from conversion_data.conversion.Transcription import Transcription

trans_0 = Transcription()    # creates an empty transcriptions
trans_0.name = "transcription zero"
trans_1 = Transcription("transcription one")
```
Transcription names are rarely stored in the file format and, on import, would default to the file name. 

## 1.2. Format <a name="pformat"></a>

When exporting, it is practical to know what original format the transcription is from. This can be deceiving if manipulations happened in-between, especially merging, but in most cases it is a good way to ensure safe and lossless conversion, notably for metadata.

A format will be attributed on import and checked on export. The 'format' property is not meant to be manually edited and users should check import scripts for naming conventions, as well as export scripts for what expectations a given format would cause.

Note: 'name' and 'format' should be (and are on import) repeated in the 'Metadata' class. They are kept here for quick and easy access.

## 1.3. Time <a name="ptime"></a>

A transcription being aligned with a given (audio/video) source, it is expected to have time codes. This can be assigned manually or automatically:
```
trans_0.start = 0.; trans_0.end = 148.6    # manual times
trans_2 = Transcription("T_02",0.,148.6)   # manual on creation
trans_1.uptime()                           # automatic by segments (default)
trans_2.uptime(1)                          # automatic by tiers
```
Time codes are in seconds, stored as floats and exported with 3 decimals (milliseconds). Here our transcriptions start at second 0 and have a duration of ~148 seconds.

## 1.4. Tiers <a name="ptier"></a>

The core function of a `Transcription` is to contain a set of `Tiers`. This is done by the 'tiers' property. Each [tier](https://github.com/DoReCo/multitool/wiki/Tier) is its own micro-transcription and contains the actual data. 
```
trans.tiers.append(Tier())          # add tier manually
trans.addtier()                     # same through 'addtier()'
trans.addtiers()                    # same through 'addtiers()'
```
No dedicated method exists for editing / (re)moving a tier. 

## 1.5. Timetable <a name="ptable"></a>

Some formats will want a 'timetable', that is, a list of all the time codes from all [segments](https://github.com/DoReCo/multitool/wiki/Segment) in all [tiers](https://github.com/DoReCo/multitool/wiki/Tier). In case of multiple exports, to prevent having to re-construct it each time, a dedicated 'timetable' property is provided:
```
trans.settimetable()                # automatic generation
for time in trans.timetable:
    print("{:.3f}".format(time))    # prints a float
```
If automatically generated, that timetable is ensured to be sorted from smallest to highest. 

## 1.6. Metadata <a name="pmeta"></a>

Most of the metadata is handled at the transcription level and we thus need to resort to a dedicated 'Metadata' class. 

Ensuring lossless conversion is near impossible when it comes to metadata. Formats don't store the same metadata, don't store them in the same places or in the same manner and as a result, automatic export could either add a lot of messy metadata or, on the opposite, lack some of it. Corpus linguistics will keep being plagued by it, especially with the advent of video corpora and sociolinguistic imperatives.

# 2. Methods <a name="methods"></a>

The transcription class provides methods to manipulate itself, usually to add, check, remove or reorganize the information it contains. Given how many there are, we'll regroup them.

Initialization:
* \_\_init\_\_() : initializes an empty transcription object

Tier addition/deletion:
* addtier()
* addtiers()
* removetier()

Time codes manipulation:
* uptime()
* checktime()
* checkseg()

Transcription structure:
* settimetable()
* setchildtime()
* checkstructure()
* setstructure()

Getting information:
* getparents()
* [getsegtree()](https://github.com/DoReCo/multitool/wiki/gettree()#tier)
* iterseg()
* find()

Handling speakers:
* tierSpeakers()
* transSpeakers()
* checkSpeakers()

# 3. Remarks <a name="remarks"></a>

The transcription class has a lot of methods built depending on encountered needs. Some are meant to make manual manipulations easier while others seek to streamline exports. 

In principle, an objective is lossless conversion, meaning no alteration to (meta)data. What's imported should be exported 'as is', as much as physically possible. In practice, 'checkstructure()' can alter that data to ensure that the export at least won't crash and the resulting file can at least be opened. Without it, broken data will produce broken data or break the conversion -- and make the [multitool](https://github.com/DoReCo/multitool/wiki) crash. With it, broken data will produce broken data but that broken data should be exported and readable.

[Return to the menu](#up) | [Home](https://github.com/DoReCo/multitool/wiki)