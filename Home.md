Welcome to the Metro wiki!

Metro ondersteund bij het ontwikkelen en verwerken van een metadata driven datawarehouse.

Metro wordt momenteel nog gevuld vanuit een excelsheet. In de sheet worden de volgende zaken vastgelegd:

AliasViews	Dataset to create alias views on dimensions
Bucket	Buckets can per part of the shortname of datasets in de publication layer
DatasetSrc	All Source Datasets (Files, API's, Tables)
DatasetSrcAttribute	Attributes Source Datasets
DatasetSrcFileFormat	Every type of source file has his own characteristics, like headers in source file, encoding type, compression etc
DatasetSrcFileProperties	if the Source dataset is a file, we need to some more information about the location of the file, the name and filemask and if there is a date in the filename
DatasetTrn	Transformation views are considered a source in Metro, so you'll have to define, the name, the flow and the attributes
DatasetTrnAttribute	Transformation View Attributes
DatasetSto_inprogress	
export	Export definitions
TestDefinition	
Testrule	
DataSource	Technical defintion of the Source system
DataSourceProperties	If Needed, divers proprties of a datasource can be defined per environment
DataTypeMapping	Different DataSource have different datatypes. Different Datasources are Mapped to the Metro Defined DataTypes
DefaultDatasetView	On this tab, you can define default views like every table in the schema[stg] gets a staging view
Flow	"Flows (load patterns)
Flows are used to define ""default"" data flows, for example: ""SRC_File"" --> ""Staging Table"" --> ""Persistant Staging Table"""
FlowLayer	In this tab the the actual flow (load pattern) is defined.
Group	"Groups" are used to group a set of datasets. It is mandatory to defining Source Datasets and Transformation Datasets
Layer	"Layers" are to define the pupose of a Datasource Schema, so the datawarehouse knows if the dataset belongs to a source, the DWH or maybe a Target System
LinkedService	Without linked services you cant connect to source or target systems with ADF
LinkedServiceProperties	Just to store the name of the ADF LinkedService name
Marker	Markers are a kind of snippetes used to store repetive pieces of code in templates, like "create schema" or "audit" snippets. If you adjust one, all the code of build templates have to be rebuild. Because there are real "database" dependencies between templates and the use of the markers.
MtaAttribute	All Datasets in the datawarehouse gets "default" meta attributes like "mta_loadDate", "mta_source" and so on. You must define them per schema and objecttype (Table or View)
RefType	Most tabs in this worksheet have drop selections. Some are even reused like ObjectType, DataType, RepositoryStatus. All these small sets are on this sheet
Schedule	In this Tab you can define a schedule, for example every Monday at 08:00
Schedules	In Schedules you define "what" to load with which "Schedule"
SchedulesDependencies	which schedule must wait to run before another is finished successfull
Schema	All datasets have a schema. The schema is the layer between the dataset and de datasource. File Datasets have a dummy Schema in Metro [src_file]
Segment	Organizational grouping of pubication table
Setting	Just General metro repository settings you can later use in the metro database. At the moment not really in use.
Template	The finisher for all your hard work in all these tabs. Here you can define create and load statements in a generic way. All your code in your Data Warehouse project will be generated from these templates. The Quality of your code will improve!
Contact	List of persons whom to contact in case of any issue
ContactGroup	Groups can be assigned to a dataset (logistics, supplier or just a contact group)
ContactPerson	All persons included in contact groups
XlsTabsToLoad	Just this sheet. You define the tab and the targettable in Metro. If loaded to metro the table is dropped and reloaded. With the [attribute] is "active" you can turn off loading a specific Tab to the Metro Database
Metro2DM	Datasets that are pushed from Metro to the DWH. Theses datasets will be used as reference sets for ADF to load and process data in the DWH
InformationSchema	Get metadata from DWH or defined Sources. At the moment only DWH metadata can be extracted
