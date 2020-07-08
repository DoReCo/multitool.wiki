<a name="up"></a>The [multitool](https://github.com/DoReCo/multitool/wiki)'s main task is to convert file formats. To do that, it follows [Pepper](https://corpus-tools.org/pepper/)'s swiss-knife approach. This means there are two steps: (1) importing and (2) exporting. As a reminder though, the scripts themselves need to be imported in Python first (0).

# 0. Python imports

If they are not yet imported, import/export scripts must be imported in Python. One way to do it is to use the ['import'](https://docs.python.org/3/reference/import.html) mechanism. Import/export scripts are located, within the package, in the 'conversion_data.conversion' sub-folder:
```
from conversion_data.conversion import X            # imports the script's file
from conversion_data.conversion.X import X          # imports the script's function
from conversion_data.conversion.X import X as 'Y'   # renames the imported script function
from conversion.data.conversion import X,Y,Z        # imports multiple script files
```
Where 'X' is the import/export script. The third line is to remind users that 'X' can be renamed as 'Y', although script names should be explicit enough already. The fourth is to import multiple scripts at the same time.

Note that the import/export scripts will themselves import the ['Transcription.py'](https://github.com/DoReCo/multitool/wiki/Transcription) script.

# 1. Importing

To import a transcription means, for the purpose of the 'multitool', to transform a given file into a [Transcription](https://github.com/DoReCo/multitool/wiki/Transcription) object. To import a file, one needs to know:
* The file's path
* The file's format

The 'format' is usually associated with a given tool, task or collection and referred as such, instead of its extension. This is also due to some formats sharing the same extension ('.xml' for example) or a given format able to have more than one file extension. This is why formats are referred to as 'Praat', 'TEI', 'Pangloss', etc. 

Using the file format, the user picks the right import script. Import scripts are named following the convention 'fromX.py' where 'X' is the format. For 'Praat' (.TextGrid) it would be 'fromPraat.py'. All that's needed then is this Python code:
```
from conversion_data.conversion.fromX import fromX

trans= fromX(path)
```
Where 'path' is the file's path and 'fromX' the import function for the given format. This will read the file and store the information in 'trans' as a Transcription object.

Some import scripts can have more parameters (than just the file's path). Those are in **kwargs, meaning additional parameters should be of the form 'key=value'. A typical parameter is the file's encoding: 'encoding="utf-8"'. Additional parameters always have default options. 

2. Exporting

To export a transcription means, for the purpose of the 'multitool', to transform a given Transcription object into a file. To export, one needs to know:
* The file's path
* The file's format
* The transcription object

Export scripts are named following the convention 'toX.py' where 'X' is the format. For 'TEI' (.xml) it would be 'toTEI.py'. On top of the path and the format, though, an export requires the actual transcription object. For the example in (1) it would be 'trans'. The code then would be:
```
from conversion_data.conversion.toX import toX

toX(path,trans)
```
The file at the path 'path' will be either created or overwritten (mode 'w'). It is assumed file management has been done at a previous point and that the user intends to overwrite pre-existing files. 

Two notes: one, this function returns nothing, it writes the file and nothing else; two, the Transcription object 'trans' remains unchanged. Alterations do occur, but should not affect the actual information stored, meaning further conversions should be unaffected:
```
from conversion_data.conversion import fromX, toX, toY, toZ

trans = fromX.fromX(p1)
toY.toY(p2,trans)
toX.toX(p3,trans)
toZ.toZ(p4,trans)
```
This is relatively trivial but exporting to Y should not affect exporting to X nor exporting to Z: the same transcription can be used for multiple exports. Note that in this example we imported script files in Python, and so we call 'toX.toX()', that is, 'module.function()'. 

Also, if there is only one conversion done and no need for a transcription object, the user can directly do:
```
from conversion_data.conversion import fromX, toY

toY.toY(p2, fromX.fromX(p1))
```
This is purely for convenience as a Transcription object will still be created, stored in memory, and then sent to the export script. 

Finally, export scripts can also have more parameters through **kwargs (see (1)).

3. GUI and multiple files

The current GUI (March 9, 2020) allows for basic import and export. Simply double-click on 'Multitool.pyw', select the files on the left, the import and export formats and execute. This interface is called to change so we won't expand further.

On the coding side, we will simply remind users how to import/export multiple files. We will rely on the 'os' package, though other exist (like Pathlib):
```
from conversion_data.conversion import fromX, toY, toZ
import os

for file in os.listdir(folder_path):
    if file.endswith(import_ext):
        trans = fromX.fromX(os.path.join(folder_path,file))
        toY.toY(path2,trans,encoding='utf-8')
        toZ.toZ(path3,trans,sym='_')
```
While the GUI handles it for the user, it has severe limitations notably on additional parameters. Since those are **kwargs, du to their unpredictability, the interface can't customize them. It will also generalize the parameters it does allow to set to all files, whereas a custom loop can condition those. In this last example, 'toZ' can take a 'sym' parameter set here as the symbol "_". What this does depends on the script itself.


[Return to the menu](#up) | [Home](https://github.com/DoReCo/multitool/wiki)