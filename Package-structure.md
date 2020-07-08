<a name="up"></a>To call the [multitool](https://github.com/DoReCo/multitool/wiki) a _package_ is a misnomer. It was first thought and used as a software proper and therefore retains that structure, with:
* 'conversion_data'    :    A folder containing all the data
* 'Multitool.pyw'      :    A script to provide a graphical interface
The current (08.07.2020) lack of such a GUI is why the folder containing the data, 'conversion_data', is being used like a package would, by importing its content into scripts.

The data folder, 'conversion_data', was also meant to be tampered with by users. This will become apparent with how it is structured. 

# 1. Structure <a name="struct"></a>

The structure is as follows:
```
multitool
- conversion_data
  - conversion
    | fromX.py
    | toX.py
    | Transcription.py
  - interface
    - collection
    | Collection.py
  - tools
| Multitool.pyw
```
A 'multitool' folder contains, at the top level, the GUI script 'Multitool.pyw' and the 'conversion_data' folder. The latter contains three folders 'conversion', 'interface' and 'tools'.

# 1.1. Conversion <a name="conv"></a>

The 'conversion' folder should always contain the script 'Transcription.py' containing the [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription) class. All other scripts in the package are meant to rely on that one.

It should otherwise only contain scripts to [import/export](https://github.com/DoReCo/multitool/wiki/Importing,-Exporting) files in different formats. Each script should be of the form 'fromX.py', where 'from' means import and 'X' is a conventional name for the format; or 'toX.py' where 'to' means export and 'X' is the same. 'fromPraat.py' should always designate the script to import a transcription from a file of the format associated with 'Praat'.

Those files should themselves follow some conventions for their content that we won't address here.

# 1.2. Interface <a name="int"></a>

The 'interface' folder is meant to contain all scripts and data required for the graphical user interface (GUI). It is currently unused. 

While its content may later change, it currently contains a 'collection' folder where 'save' files would keep track of a user session: GUI options/tabs, file/folder paths, etc; this would include a default save containing a link to the last session loaded. No decision has been made yet on using xml or json as the format, but those save files must be human-readable.

It also contains a 'Collection.py' script meant to provide an equivalent class for the GUI, to keep track of the package ('conversion_data'), of its imports, of file/folder paths, of the transcriptions and their tiers, etc. Anything a session needs, with a session possibly relying on more than one instance of that class. 

Depending on the GUI's requirements, more scripts may be added with their own sub-folder to be able to handle a script's parameters, though ideally that should be avoided.

# 1.3. Tools <a name="tools"></a>

The 'tools' folder is meant to contain all scripts for [external operations](https://github.com/DoReCo/multitool/wiki/External-operations), that is, operations on one or more Transcription instances after import and before export. 

Such scripts can be generic, such as 'merge', 'cut', etc for typical operations; or they can be project-specific scripts, only useful in a certain context and put there for convenience. While that folder is justified for generic operations, those are in practice rarely employed: it is safer and quite fast to simply code that on the side, and such pre-made scripts would only be useful for the GUI. The GUI, in turn, has trouble handling external operations to begin with. 

# 2. User customization <a name="custom"></a>

The 'multitool' would be redundant if it was only another [Pepper](https://corpus-tools.org/pepper/userGuide.html). The Salt model is more universal and there is nothing the multitool could do that Pepper couldn't. All Pepper does, however, the multitool might not.

But the multitool, with its simpler, more semantical model and more basic code is also more accessible. Its model is rather straight-forward and its scripts meant to be as simple as can be, with the objective being that people with little expertise could still be able to tweak them or add more according to their needs. 

This is why conventions are made explicit concerning conversion scripts and why a 'tools' folder exists. While non-experts are expected to use a GUI, limited to pre-scripted operations and what the interface allows, anyone else should be able to apply the multitool included on cases that weren't foreseen. 

That philosophy is also why the multitool should not be installed as a 'package' hidden in Python's library but put in a working directory to add/edit/remove scripts at will. 

# 3. Graphical interface <a name="gui"></a>

While the multitool can be used through command lines and scripts, many users aren't engineers (and, as they noted, shouldn't need to be). The demand for a graphical user interface (GUI) is constant and the multitool's goal is to provide one.

But, due to the above philosophy of user customization, that interface cannot be static. It needs to allow the user to load a collection of files, to handle the imports, then handle operations on imported transcriptions, then handle exports; all the while being as accessible to the user as possible. 

Efforts to implement that have so far failed.