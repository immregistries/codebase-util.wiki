Two projects will need to be checked out and opened in Eclipse:
* [https://github.com/immregistries/codebase-util](https://github.com/immregistries/codebase-util)
* [https://github.com/immregistries/codebase](https://github.com/immregistries/codebase)

The codebase-util should be imported as a Java project. The codebase should be imported as a generic project. (Codebase contains no Java code, it is just a set of XML files.)


# Update Process

**Step 1**: Check out consensus branch [https://github.com/immregistries/codebase/tree/consensus](https://github.com/immregistries/codebase/tree/consensus)

**Step 2**: Download new codes from CDC website:
The URL for the CDC code sets are here: [https://www.cdc.gov/vaccines/programs/iis/code-sets.html](https://www.cdc.gov/vaccines/programs/iis/code-sets.html) 

Choose "XML New" format unless otherwise noted. Right-click on browser window and "Save as..." - Save to dev\codebase\cdc-source on your local machine:
1. cpt ("CPT mapped to CVX" save in xml format)
2. cvx
3. cvxvis 'CVX mapped to VIS'
4. NDClinker 'NDC crosswalk tables>NDC table access' download 3 different tables in flat file format (DO NOT format flat files)
5. tradename (product name)
6. vac2vg (cvx mapped to vaccine group)
7. vis (vis barcode lookup table - use XML version)
8. visurl (vis url table - use XML version)

**Step 3**: In Eclipse, format XML files (Ctrl + Shift + F) so they are the same as before and that the changes CDC is making are what you would expect. Normally we only see a few changes each month from CDC, so if this process is run every month the files should be basically the same. If they are quite different then either one of the downloads was done incorrectly or CDC has made a big change in their export formats.

**Step 4**: Compare changes in SourceTree.  

**Step 5**: Run the UpdateFromCDCSource (codebase-util>src/main/java>org.open.openimm...>Update FromCDCSource.java). 

This can be done by command line, but it's easiest to do from directly in Eclipse. Make sure you have the codebase-util project in the same folder as the codebase project and the codebase project is named codebase. The tool assumes that codebase is located at "../codebase". Right click on the file in the file view on the left side, and select Run As >> Java Application. 

**Step 6**: Compare changes in SourceTree. The changes you saw coming from CDC should show up in the sets XML files.

**Step 7**: Run the CompileCodesets just as in Step 4. 

**Step 8**: Compare changes in SourceTree to verify. 

**Step 9**: Commit to the "consensus" branch of the repository

# Process Details of the UpdateFromCDCSource

The UpdateFromCDCSource transfers coded values from the CDC sets into the project with the assumption that new codes, concepts, and links made by the CDC should be automatically pulled into the code base project. Here is a description of the different logic steps that are taken and their implications.

## readLinkFile()

Reads the NDC linker file from the CDC that defines how NDC sell codes are linked to NDC use codes. This process creates maps that allow for the next steps to read the NDCs and create links between them. 

## readCodesetUnitOfSale() and readCodesetUnitOfUse()

Read both files and add new codes to the the appropriate NDC set. Also, if a code is not mentioned in these files, mark it has expired by setting it as not to be used a year from today. 

## updateVaccineGroup()

Add new vaccine groups that the CDC has defined. 

## updateCvx()

Add new CVX or update values that are not yet set in the project: 
* label: Only if not already set
* description: Only if not already set, will also add Notes to the description if any notes are defined
* codeStatus: Always set to valid
* conceptType: Status from CDC is mapped as follows: Never Active => never active, Pending => pending, Non-US => foreign vaccine,  Inactive, Active or [any other value] => vaccine

The use Inactive/Active status is used to help determine if the vaccine should be updated as to when it is assumed to be Active and Inactive. If Active then the notBefore date is set to the lastUpdate date. If Inactive the notAfter date is set to the lastUpdate date. 

## updateCpt()

New codes are added, and field are updated if not set. All codes are marked as Valid and linked to CVX codes. 

## updateVis()

Update VIS information. 

## updateMvx()

Update similar to the CVX. MVX are marked with valid before and after dates based on Active/Inactive status. 

## updateTradename()

Updates the vaccine product concept and links them to the MVX and CVX codes. 

## crossLink()

The last step is to make sure that all concepts that are linked one way are linked back the other direction. In the codebase project there are no one way link. Any link that exists one direction also exists semantically the other direction. So cross link makes sure this happens.

Cross link also checks to make sure that all the links reference a valid concept in the other table. If it doesn't exist then the link is removed. 