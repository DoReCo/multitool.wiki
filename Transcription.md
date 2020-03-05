The whole [multitool](github.com/DoReCo/multitool/wiki/Multitool) package has been built around a 'Transcription' class. This class is a container for all information contained in transcription files. 

The transcription class is in the 'Transcription.py' file, itself in the 'conversion_data.conversion' folder. 

Using len() on it will return the number of tiers. Iterating over it will return its tiers. A custom copy() function ensures full copy of the object. A custom clear() function resets the object in an empty state.

# 1. Properties

The class's properties are:
* 'name' : (string,default empty) the transcription's name
* 'format' : (string) the transcription's format
* 'start' : (float, default '-1.') the transcription's starting time
* 'end' : (float, default '-1.') the transcription's ending time
* 'tiers' : (list, default empty) a list of 'Tier' objects
* 'dictionary' : (unused)
* 'metadata' : (default 'None') a 'Metadata' object
* 'notes' : (list of strings, default empty) notes at the transcription level
* 'timetable' : (list of floats, default empty) an ordered list of timestamps

Note: the transcription data is stored in 'tiers' while the transcription metadata is stored in 'metadata'. All other properties are secondary, dealth with automatically.

Note: 'name' and 'format' should be repeated in the 'Metadata' class. They are kept here for quick and easy access.

Note: a 'timetable' is neither automatically generated nor updated unless necessary. 

# 2. Methods

The transcription class provides methods to manipulate itself, usually to add, check, remove or reorganize the information it contains. 

## 2.1. Basic methods
* __init__() : initializes an empty transcription object
* __len__() : returns the length of the 'tiers' list
* __iter__() : initializes an iteration over the 'tiers' list
* __next__() : iterates over the 'tiers' list
* copy() : returns a separate copy of the object
* clear() : resets the transcription object to an empty state

## 2.2. Other methods

Dedicated methods ensure the safe addition and removal of tiers:
* addtier()
* removetier()

Other methods serve to automatically adjust timestamps:
* uptime()
* checktime()
* checkseg()

A set of methods are built to deal with the transcription structure:
* settimetable()
* setchildtime()
* checkstructure()
* setstructure()

While a few more are dedicated to retrieving information from the transcription:
* getparents()
* getsegtree()
* iterseg()
* find()

Finally there are methods to deal with the notion of 'speakers':
* tierSpeakers()
* transSpeakers()
* checkSpeakers()