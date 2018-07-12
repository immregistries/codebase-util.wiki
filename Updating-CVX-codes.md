The Codebase project is based on the code sets maintained by the CDC. These codes are transferred into the codebase as an additive process. New information, especially new codes, are transferred in. Missing information, such as descriptions and other information may be added as well. But no information that is already in the code base is updated or changed. This means that if the CDC updates descriptions or other additional information this will not be reflected in this process. This allows this project to receive new information but to ensure that any changes follow a community process for acecptance. 

The URL for the CDC code sets are here: [https://www.cdc.gov/vaccines/programs/iis/code-sets.html](https://www.cdc.gov/vaccines/programs/iis/code-sets.html)

Two projects will need to be checked out and opened in Eclipse:
* [https://github.com/immregistries/codebase-util](https://github.com/immregistries/codebase-util)
* [https://github.com/immregistries/codebase](https://github.com/immregistries/codebase)

The codebase-util should be imported as a Java project. The codebase should be imported as a generic project. (Codebase contains no Java code, it is just a set of XML files.)

The codebase is divided into folders that hold the XML files:
* **base\Compiled.xml**: This is the main artifact that the codebase project creates. It holds all the codes in their final state, ready to be used by the codebase-client or by any system reading this file directly. 
* **base\sets**: This is the same information as the Compiled.xml but each codeset table in it's own file. These would not normally be used directly, they are an intermediate step in the creation of the Compiled.xml. They also help when trying to see the history of changes for an individual code set table. They are easier to work with than the entire combined set. 
* **base\archive**: Older versions of files, not used any more
* **cdc-source**: Downloads from the CDC. These are kept for reference and are used by the codebase-util to update the individual code set tables in base\sets. 
* **other-source**: These are additional files that have been used to set the relationships between codes. The CDC codeset doesn't have everything that is needed, so these files were added to supplement. They are stored in the source repository for reference purposes. 

# Update Process

Download new codes from CDC website and choose "XML New" format unless otherwise noted:
1. cpt ("CPT mapped to CVX")
2. cvx
3. cvxvis 'CVX mapped to VIS'
4. NDClinker 'NDC crosswalk tables>NDC table access' download 3 different tables in flat file format (DO NOT format flat files)
5. tradename (product name)
6. vac2vg (cvx mapped to vaccine group)
7. vis (vis barcode lookup table - use XML version)
8. visurl (vis url table - use XML version)

Compare changes in SourceTree before committing