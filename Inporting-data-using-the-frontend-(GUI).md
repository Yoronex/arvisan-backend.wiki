Since version 0.10.0, Arvisan has integrated its [input data parser](https://github.com/Yoronex/arvisan-input-parser) into the backend and frontend. This new GUI replaces the CLI provided by the input parser and allows everyone to replace the existing data with fresh data. Therefore, this feature should only be enabled if you are the sole user of your Arvisan instance.

## Prerequisites
Importing graphs via the GUI is only possible when your Neo4j database instance and backend are installed and running on the same host machine. This is due to limitations in Neo4j, as importing .csv files is not possible from remote machines due to security reasons. 

To use the frontend for importing data, you should have set the `GRAPH_IMPORT_LOCATION` environment variable to the location of the Neo4j import directory of your DBMS home directory.

When using the provided Docker Compose file, everything will be preconfigured for you out of the box. To disable the import functionality, simply remove the environment variable from the backend service in `docker-compose.yml`.

If the preconditions are not met, the "Seeder" button in Arvisan will be disabled.

## How to use
In the "Overview" modal in Arvisan, there is a "Seeder" button at the top. If you click this, a new modal will open with the input parser. This modal has two tabs. The first tab (Parse) takes raw input data files (the same as the Arvisan Input Parser takes) and uses the input parser as a dependency to parse the sent files. Each type of file is optional, so remove any file fields for files you do not wish to parse. More information about the input files can be found [in this readme file](https://github.com/Yoronex/arvisan-input-parser/blob/master/docs/data-sources/README.md).

Optionally, you can also choose the option to include a "Layer"-layer (between the Application and Sublayer layers) and/or to anonymize the graph.

When you have chosen your files, there are two options to choose from: you can either parse the files and download them as a `.zip` file, or you can immediately continue with importing the data. For these processes, the Arvisan Input Parser is called in the background. Therefore, the process of parsing can be followed from the Arvisan backend console. 

The second tab (Import) takes a `nodes.csv` and an `relationships.csv` file to skip the parsing and directly import the graph. These are also the two files that are returned by the parser if you choose to download the parsed graph. Note that this step skips any graph validation, so you have to make sure your input is correct by yourself.

Note that these operations (parsing and importing) can take several minutes, depending on the size of the input data. Do not close the browser when the parsing is taking place. You can follow the progress from the backend logs.

## Developer notes
One of Arvisan's dependencies, TSOA, contains a bug that causes multi file uploads not to be handled correctly. For now, this has been manually fixed to allow the uploading of files for the parser. A PR has been opened for this issue (see https://github.com/lukeautry/tsoa/pull/1620). Once this PR has been merged and released, the TSOA dependencies should be reverted back to their original npm counterparts.