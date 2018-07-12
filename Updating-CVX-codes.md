The Codebase project is based on the code sets maintained by the CDC. These codes are transferred into the codebase as an additive process. New information, especially new codes, are transferred in. Missing information, such as descriptions and other information may be added as well. But no information that is already in the code base is updated or changed. This means that if the CDC updates descriptions or other additional information this will not be reflected in this process. This allows this project to receive new information but to ensure that any changes follow a community process for acecptance. 

The URL for the CDC code sets are here: [https://www.cdc.gov/vaccines/programs/iis/code-sets.html](https://www.cdc.gov/vaccines/programs/iis/code-sets.html)

Two projects will need to be checked out and opened in Eclipse:
* [https://github.com/immregistries/codebase-util](https://github.com/immregistries/codebase-util)
* [https://github.com/immregistries/codebase](https://github.com/immregistries/codebase)

The codebase-util should be imported as a Java project. The codebase should be imported as a generic project. (Codebase contains no Java code, it is just a set of XML files.)


# Update Process

Step 1: Check out consensus branch [https://github.com/immregistries/codebase/tree/consensus](https://github.com/immregistries/codebase/tree/consensus)

Step 2: Download new codes from CDC website and choose "XML New" format unless otherwise noted:
1. cpt ("CPT mapped to CVX")
2. cvx
3. cvxvis 'CVX mapped to VIS'
4. NDClinker 'NDC crosswalk tables>NDC table access' download 3 different tables in flat file format (DO NOT format flat files)
5. tradename (product name)
6. vac2vg (cvx mapped to vaccine group)
7. vis (vis barcode lookup table - use XML version)
8. visurl (vis url table - use XML version)

Step 3: Compare changes in SourceTree. Verify that format of files are the same and that the changes CDC is making are what you would expect. Normally we only see a few changes each month from CDC, so if this process is run every month the files should be basically the same. If they are quite different then either one of the downloads was done incorrectly or CDC has made a big change in their export formats. 

Step 4: Run the UpdateFromCDCSource. This can be done by command line, but it's easiest to do from directly in Eclipse. Make sure you have the codebase-util project in the same folder as the codebase project and the codebase project is named codebase. The tool assumes that codebase is located at "../codebase". Right click on the file in the file view on the left side, and select Run As >> Java Application. 

Step 5: Compare changes in SourceTree. The changes you saw coming from CDC should show up in the sets XML files.

Step 6: Run the CompileCodesets just as in Step 4. 

Step 7: Compare changes in SourceTree to verify. 

Step 8: Commit to the repository

