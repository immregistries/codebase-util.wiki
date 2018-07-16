The codebase project contains three main repositories:
* [codebase](https://github.com/immregistries/codebase): The XML and source files that contain the code, this is the codebase
* [codebase-util](https://github.com/immregistries/codebase-util): Java routines that are used to maintain and update the codebase
* [codebase-client](https://github.com/immregistries/codebase-client): Java library to quickly use the codebase (not required for use)

The codebase project is desgined to support Immunization Information System (IIS) needs when processing immunization data. It is currently used by the [MQE Project](https://github.com/immregistries/mqe/wiki) and the [Aggregate Analysis Reporting Tool (AART) Project](https://www.immregistries.org/aggregate-analysis-reporting-tool)

While optimized for Java projects, the codebase itself is in XML and thus system architecture agnostic. It is designed to hold all the CDC defined concepts plus additional information necessary for data quality and testing purposes. 