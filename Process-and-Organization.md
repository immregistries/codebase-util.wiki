## Organization

The Codebase project is based on the code sets maintained by the CDC. These codes are transferred into the codebase as an additive process. New information, especially new codes, are transferred in. Missing information, such as descriptions and other information may be added as well. But no information that is already in the code base is updated or changed. This means that if the CDC updates descriptions or other additional information this will not be reflected in this process. This allows this project to receive new information but to ensure that any changes follow a community process for acceptance. 

The codebase is divided into folders that hold the XML files:
* **base\Compiled.xml**: This is the main artifact that the codebase project creates. It holds all the codes in their final state, ready to be used by the codebase-client or by any system reading this file directly. 
* **base\sets**: This is the same information as the Compiled.xml but each codeset table in it's own file. These would not normally be used directly, they are an intermediate step in the creation of the Compiled.xml. They also help when trying to see the history of changes for an individual code set table. They are easier to work with than the entire combined set. 
* **base\archive**: Older versions of files, not used any more
* **cdc-source**: Downloads from the CDC. These are kept for reference and are used by the codebase-util to update the individual code set tables in base\sets. 
* **other-source**: These are additional files that have been used to set the relationships between codes. The CDC codeset doesn't have everything that is needed, so these files were added to supplement. They are stored in the source repository for reference purposes. 

![Process and Organization](https://raw.githubusercontent.com/immregistries/codebase/master/images/Codebase%20Organization%20and%20Process.png)

## Process 

The process begins by downloading the most recent code values from the CDC. These are stored in the base\sets directory. The person who downloads this verifies that the data looks basically the same, except for updates CDC has made since the previous download.

Then UpdateFromCDCSource is run to read the CDC base data and add new concepts and links to the sets of data. The person who does this can verify the changes made by looking at source control to see what updates have been made to the sets. The process is careful to make sure the codes are always stored in the same order and in a neat XML format so it is easy to compare and find differences. 

Then the person merging in the codes can run CompileCodesets. This makes the final Compiled.xml that can then be distributed. 

## Merging and Releasing

This entire process should be conducted in the consensus branch of codebase. Once this is complete the codes should be tested to verify that they work correctly with MQE and that new codes can be processed. Once this is done then the consensus branch should be merged with the trunk. MQE clients who then update will receive the latest set of codes. 