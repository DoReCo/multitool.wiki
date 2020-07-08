<a name="up"></a>We will assume here that the user knows how to [import/export](https://github.com/DoReCo/multitool/wiki/Importing,-Exporting) files, and thus how to obtain a [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription) object. By 'manipulation' we mean, for the purpose of the '[multitool](https://github.com/DoReCo/multitool/wiki)', any operation other than conversion relying on that object.

Note that a sub-type of manipulations is operations within a given transcription. Those are handled by methods in the Transcription class, which we will briefly address (1). However, by 'manipulation' we mean scripts for more external purposes, like anonymization, merges, analysis, etc.

# 1. Internal operations

The Transcription class provides a series of methods (class functions) to operate on itself. This is usually to restructure the information imported from a file. The most important are:
* 'setchildtime()'
* 'setstructure()'

We will use them as examples. 'setchildtime()' is used to generate time boundaries to [tier](https://github.com/DoReCo/multitool/wiki/Tier)s that have none. 'setstructure()' ensures that the data structure is complete and consistent: for example that there is no ID conflict. 

Internal operations are mostly meant to be called automatically by other scripts. 'setstructure()' is constantly called by export scripts; likewise, file formats that require time boundaries for all segments will automatically call 'setchildtime()'. Those alter the Transcription object.

Some methods exist for manual use, like 'find()' or 'iterseg()'. Such methods, however, do not alter the Transcription object.
```
from conversion_data.transcription.fromElan import fromElan

trans = fromElan(path)
trans.setchildtime()
```
See the [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription) object for a list of methods.

# 2. External operations

External operations can involve one or more transcription objects, and provide any sort of output from transcription alteration to writing files or simple console output. They correspond to scripts relying on the Transcription class for more or less specific tasks. 

Such scripts are located, within the package, in the 'conversion_data.tools' sub-folder, or can be placed anywhere and imported in Python. Those scripts have no naming convention but should follow the tradition of the file name corresponding to the function name:
```
from conversion_data.tools.X import X
```
Where 'X' is our script. Those scripts should also, as much as possible, take a transcription object as their first parameter, but that is unreliable.

Once a manipulation script, that we will call 'tool', is imported in Python, the user only needs to import the required Transcription objects and then operate:
```
from conversion_data.conversion import fromX
from conversion_data.tools import toolA, toolB

trans1 = fromX.fromX(path1)            # imports a first Transcription
trans2 = fromX.fromX(path2)            # imports a second Transcription
toolA.toolA(trans1)                    # operates on the first Transcription
toolB.toolB(trans1,trans2,path)        # operates on both Transcriptions and uses a file's path
```
Once manipulations are done, the Transcription object can be exported or deleted entirely. 

Again: tools, that is, manipulation scripts, are unpredictable regarding their parameters and output (including on the Transcription object(s)) and the user should refer to their documentation or code before using them. 