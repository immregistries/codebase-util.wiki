The codebase is divided into folders that hold the XML files:
* **base\Compiled.xml**: This is the main artifact that the codebase project creates. It holds all the codes in their final state, ready to be used by the codebase-client or by any system reading this file directly. 
* **base\sets**: This is the same information as the Compiled.xml but each codeset table in it's own file. These would not normally be used directly, they are an intermediate step in the creation of the Compiled.xml. They also help when trying to see the history of changes for an individual code set table. They are easier to work with than the entire combined set. 
* **base\archive**: Older versions of files, not used any more
* **cdc-source**: Downloads from the CDC. These are kept for reference and are used by the codebase-util to update the individual code set tables in base\sets. 
* **other-source**: These are additional files that have been used to set the relationships between codes. The CDC codeset doesn't have everything that is needed, so these files were added to supplement. They are stored in the source repository for reference purposes. 

![Process and Organization](https://raw.githubusercontent.com/immregistries/codebase/master/images/Codebase%20Organization%20and%20Process.png)

