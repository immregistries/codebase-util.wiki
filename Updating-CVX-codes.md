The Codebase project is based on the code sets maintained by the CDC. These codes are transferred into the codebase as an additive process. New information, especially new codes, are transferred in. Missing information, such as descriptions and other information may be added as well. But no information that is already in the code base is updated or changed. This means that if the CDC updates descriptions or other additional information this will not be reflected in this process. This allows this project to receive new information but to ensure that any changes follow a community process for acecptance. 

The URL for the CDC code sets are here: [https://www.cdc.gov/vaccines/programs/iis/code-sets.html](https://www.cdc.gov/vaccines/programs/iis/code-sets.html)

Two projects will need to be checked out and opened in Eclipse:
* [https://github.com/immregistries/codebase-util](https://github.com/immregistries/codebase-util)
* [https://github.com/immregistries/codebase](https://github.com/immregistries/codebase)

The codebase-util should be imported as a Java project. The codebase should be imported as a generic project. (Codebase contains no Java code, it is just a set of XML files.)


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