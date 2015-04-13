# Some use cases

- [create a new data package from existing database](#create-from-data)
- [derive a new data package from existing data packages by computation](#derive-new)
- [update a data package for new input data (create a new version)](#develop-with-new-data)
- update algorithm to create a data package (create a new version)
   - variant: use a new data package as input
- use data in data package without the tool
- visualize data flow
- create a reproducible set of data packages
- publish how-to-reproduce document


# Use case details

## <a name="create-from-data"></a>Create a new data package from existing  database

There are existing data that are to be converted to packages.

- `ws new PACKAGE-NAME`  (create workspace for a new package)
- `cp data-files PACKAGE-NAME/output`  (copy data into workspace)
- `cd PACKAGE-NAME`
- `ws pack --to REPOSITORY`  (create package from workspace)


## <a name="derive-new"></a>Derive a new data package from existing data packages by computation

- `ws new PACKAGE-NAME`  (create workspace for a new package)
- `cd PACKAGE-NAME`
- `ws mount PACKAGE1 NAME1`  (make data from `PACKAGE1` [version] available at `input/NAME1`)
- ...
- `ws mount PACKAGEn NAMEn`  (make data from `PACKAGEn` [version] available at `input/NAMEn`)
- create some program under the current directory (e.g. python or STATA scripts) that uses data from `input` and produces some data under `output`
- run the program
- `ws pack --to REPOSITORY`  (create package from workspace)


## <a name="develop-with-new-data"></a>Update a data package for new input data (create a new version)

- `ws develop PACKAGE`  (create workspace )
- `ws mount NEW-INPUT-PACKAGE NEW-INPUT-NAME` (make data from `NEW-INPUT-PACKAGE` available at `input/NEW-INPUT-NAME`)
- modify code
- run code
- `ws pack`


# Concepts

- package - abstract, an identifier only
- package [version] - concrete instance, sealed, has a unique and permanent identifier, contains data, code to produce the data and references to input data
- workspace - a work in progress package version - has no identifier
- repository - store for package versions, typically a designated local directory
