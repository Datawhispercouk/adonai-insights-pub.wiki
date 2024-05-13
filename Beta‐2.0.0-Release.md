
# AdonAI Insights- API Release  `Beta-2.0.0`  

# What's New ? :star: 
With this new release, we have bought in a plethora of new features (and a few bug fixes :grin: )

# Features 

## Analytics 
We have added a new channel allowing you to query your databases to answer your queries from the table content. Our in-house developed tech stack allows you to train our bot for your database, verify it and use it to chat using your own data in a structured format. You can leverage it to get graphs and answers from the chatbot. 

## VDS 
A **Virtual Data Space (VDS)** is an advanced digital framework designed to manage and regulate access to various data storage types and formats within an organization. It acts as a virtual layer that integrates diverse data sources, ranging from structured channels such as databases like SQL or MySQL, to unstructured data, including documents and files used in Retrieval Augmented Generation (RAG) systems.
The core purpose of a VDS is to centralize and streamline access to data, ensuring that information is consistently available, secure, and usable across different groups of users. A VDS offers a secure environment tailored to specific user needs by providing a unified interface for data management. This setup not only improves the usability of data but also maintains high security standards and enhances operational efficiency across the organization.

![vds_design](https://dwassets.blob.core.windows.net/assets/vds_concept.png)

## User Roles  and Permissions
The platform has defined Roles for different kinds of users. You can create users for any of the roles mentioned in the matrix below. Reach out to us for any custom roles! 

| Permission            | Customer Admin (Role 4) | Data Admin (Role 3) | Power User (Role 2) | RAG Power User (Role 1) |
|-----------------------|--------------------------|---------------------|---------------------|-------------------------|
| UploadFile            | ✓                        | ✓                   | ✘                   | ✘                       |
| DownloadFile          | ✓                        | ✓                   | ✘                   | ✘                       |
| ViewFiles             | ✓                        | ✓                   | ✘                   | ✘                       |
| DeleteFiles           | ✓                        | ✓                   | ✘                   | ✘                       |
| CreateClient          | ✘                        | ✘                   | ✘                   | ✘                       |
| UpdateClient          | ✘                        | ✘                   | ✘                   | ✘                       |
| DeleteClient          | ✘                        | ✘                   | ✘                   | ✘                       |
| GetClient             | ✓                        | ✘                   | ✘                   | ✘                       |
| GetClientList         | ✘                        | ✘                   | ✘                   | ✘                       |
| GetAPIKey             | ✓                        | ✘                   | ✘                   | ✘                       |
| GetUsers              | ✓                        | ✘                   | ✘                   | ✘                       |
| AddDBConfig           | ✓                        | ✓                   | ✘                   | ✘                       |
| UpdateDBConfig        | ✓                        | ✓                   | ✘                   | ✘                       |
| GetDBConfig           | ✓                        | ✓                   | ✘                   | ✘                       |
| GetDBConfigProperty   | ✓                        | ✓                   | ✘                   | ✘                       |
| ChatUnstructured      | ✓                        | ✓                   | ✓                   | ✓                       |
| ChatStructured        | ✓                        | ✓                   | ✓                   | ✘                       |
| CreateUser            | ✓                        | ✘                   | ✘                   | ✘                       |
| CreateMachineUser     | ✓                        | ✘                   | ✘                   | ✘                       |
| CreateSession         | ✓                        | ✓                   | ✓                   | ✓                       |
| GetSession            | ✓                        | ✓                   | ✓                   | ✓                       |
| GetSessions(list)     | ✓                        | ✓                   | ✓                   | ✓                       |
| CreateAdminUser       | ✘                        | ✘                   | ✘                   | ✘                       |
| CreateEmbeddings      | ✓                        | ✓                   | ✘                   | ✘                       |
| TrainingAdministration| ✓                        | ✓                   | ✘                   | ✘                       |


## Divisions 
**Divisions** is a logical representation of a group of users which can be used to denote departments, hierarchy,etc. This divisions are then used to assign VDS such that each user doesnt need to be assigned a VDS. 

## Chat History and chat context 
Now your previous messages on a session can be retrieved and the previous messages can serve as context for your next question. You can ask follow up questions on the previous answers. 

## Variables 

Variables are customizable filters you can employ to manage access to your data within both unstructured and structured data environments. These variables enhance the security and relevance of query results across different channels:

a. Unstructured Data Channel (RAG Files): Define variables to control access to specific documents based on variable values. For instance, if a document is intended only for a particular department, you can assign a department-specific variable to that document. A user must have a matching variable assignment to access the document. This ensures that only authorized personnel can view sensitive or relevant files.

b. Structured Data Channel (Analytics): Use variables to impose conditions on structured data queries. For example, a variable such as `department_id` can be integrated into your SQL queries. This variable is derived from user metadata, and the SQL query will include conditions based on the variable to filter results appropriately.


## Usage Example:

Consider a scenario where you want a specific department or merchant to access both generic documents relevant to all merchants and contractual documents specific to that particular merchant. Additionally, you may want the merchant to view only their transactions from a transactions table.

To achieve this, you would define a variable named `merchant_id`. The customer administrator can then set this variable’s value for each user, linking each to a specific merchant ID. The variable can be set to “*” for users authorised to view all documents.

When creating a Virtual Data Space (VDS)—let’s call it “Merchants”—you can assign the `merchant_id` variable. Now, whenever a document is uploaded and indexed by the AI, you can specify who can view the document: “*” for all users or a specific `merchant_id` for restricted access.

The same approach applies to the Analytics. When querying the transactions table, the system ensures that only records pertinent to the assigned `merchant_id` are considered, maintaining data privacy and relevancy.

This method of using variables allows for precise control over document and data access, tailored to the needs of different users and departments within your organization. 


More instructions ahead!

# Changes
There are a couple of architectural changes in this release. 

## Fileservice
Fileservice APIs are now depreceated and won't be available for use. The files can be uploaded Via `VDS` APIs. 

## Session Management 
The sessions earlier would point to the same data source which was static. Now Sessions are linked with individual `VDS , so while creating session, `vds_id` needs to be supplied while creating the session and once a session is created, the associated vds cannot be changed for that session. 

Now session POST endpoint uses body below: 
```
{
  "vds_id": "string"
}
```

# APIs 
You can check all the APIs on Fast API Docs on  `{host_url}/docs`! 
Below are few of the major API changes in this release!

## Machine APIs
| Request Type | Endpoint               | Description                 |
|--------------|------------------------|-----------------------------|
| POST         | /machine/login  |This API was /machine/token, it is renamed for uniformity  |

## User APIs
| Request Type | Endpoint               | Description                 |
|--------------|------------------------|-----------------------------|
| POST         | /user/tags/{user_name} | Add Or Update Tags By User, it overrides whatever tags are there  |
| GET          | /user/tags/{user_name} | Got Tags By User            |


## Division:


| Request Type | Endpoint                               | Description                   |
|--------------|----------------------------------------|-------------------------------|
| GET          | /divisionservice/division              | Get Division Details Entry    |
| POST         | /divisionservice/division              | Create Division Entry         |
| PUT          | /divisionservice/division/(division id)| Edit Division Endpoint        |
| DELETE       | /divisionservice/division/(division_id)| Delete Division Endpoint      |
| GET          | /divisionservice/division/(division_id)| Get Division Details Entry    |




## VDS: 

A Virtual Data Space (VDS) is an advanced digital framework designed to manage and regulate access to various data storage types and formats within an organization. It acts as a virtual layer that integrates diverse data sources, ranging from structured channels such as databases like SQL or MySQL, to unstructured data including documents and files used in Retrieval Augmented Generation (RAG) systems.

The core purpose of a VDS is to centralize and streamline access to data, ensuring that information is consistently available, secure, and usable across different groups of users. By providing a unified interface for data management, a VDS offers a secure environment tailored to specific user needs. This setup not only improves data usability but also maintains high-security standards and enhances operational efficiency across the organization.

## VDS Usage 

The VDS can be created using a VDS name of your choice (unique). Once a VDS is created, its data content can be changed by its vds_id, and its name cannot be changed.  

A VDS has two types of data. RAG (*retrieval augmented generation*) for chat based on docs and Structured Data Sources, which imply databases like SQL, MySQL, etc. Each VDS can have multiple RAG files and a single data source (*we will introduce support for multiple data sources in future!*).  RAG in it's core works the same as it's previous releases, the only difference being the use of VDS RAG instead of file service.  

VDS also has a concept of variables. When you define variables for VDs, only those variables can be used in the RAG and the Data source.

On RAG, to define variables for each file, you can use the file name in the API to add variables.

The  Structured Data Source contain a connection to a database. To train our models with your data infrastructure, it needs to be trained. For training, there are 3 components to it:  

a. `DDL Commands`—The database's DDL commands need to be generated. For MYSQL, we can generate the DDL commands automatically from the database. This API is part of `trainingservice`
b. `DML` - This data is used to increase the accuracy of the training further. Currently, it supports an Excel file to train it. You must use the  ` POST /vdsservice/vds/(vds_id}/structured_data_sources/(data_source_id}/files` to upload a file for a data source. If you upload a DML use the key `doc_type = "dml"`.  [ Sample DML File](https://dwassets.blob.core.windows.net/assets/dml_chinook.xlsx)  
c. `DOC` - This trains the LLM to give better results for complex queries involving joins and more precise naming conventions.  If you upload a doc, use the key `doc_type = "doc"`.   [Sample Doc File](https://dwassets.blob.core.windows.net/assets/doc_chinook.txt)  

You could add variables to structured data sources as well!

Below are the endpoints! You can check out more info in `{host}/docs`!


| Request Type | Endpoint                                                              | Description                                          |
|--------------|-----------------------------------------------------------------------|------------------------------------------------------|
| GET          | /vdsservice/vds                                                       | Create Vos                                           |
| DELETE       | /vdsservice/vds                                                       | Delete Vds                                          |
| GET          |  /vdsservice/vds/{vds_id}                                             | Get VDS details for a vds                            |
| PUT          |  /vdsservice/vds/{vds_id}                                             | Update VDS details for a vds (only tags)                       |
| GET          | /vdsservice/vds/list                                                  | List Vds                                             |
| POST         | /vdsservice/vds/(vds_id)/structured_data_sources                      | Add Structured Data Sources for a vds (limited to 1 per vds) |
| GET          | /vdsservice/vds/(vds_id)/structured_data_sources                      | List Datasources for a vds                          |
| GET          | /vdsservice/vds/(vds_id)/structured_data_sources/{data_source_id}     | Get Data Source                                      |
| DELETE       | /vdsservice/vds/(vds_id)/structured_data_sources/(data source id)     | Delete Structured Data Source                        |
| POST         | /vdsservice/vds/(vds_id)/structured_data_sources/{data_source_id}/files | Upload files to a Data Source                       |
| DELETE       | /vdeservice/vds/(vds_id}/structured_data_sources/(data_source_id}/files| Delete Files Added to a data source                 |
| GET          | /vdsservice/vds/(vds_id}/structured_data_sources/(data_source_id}/files| List Files Added to a data source                   |
| GET          | /vdsservice/vds/(vds_id}/structured_data_sources/(data_source_id)/files/download | Download Files added to a datasource       |
| POST         | /vdsservice/vds/{vds_id}/structured_data_sources/{data_source_id}/variables  | Push variables for a datasource  (overwrite method)  |
| GET          | /vdsservice/vds/{vds_id}/structured_data_sources/{data_source_id}/variables  | Get variables for a datasource    |
| POST         | /vdsservice/vds/(vds_id/rag/files                                   | Upload Rag files                                     |
| DELETE       | /vdservice/vds/(vds_id)/rag/files                                    | Delete Rag files                                     |
| GET          | /vdsservice/vds/(vds_id}/rag/files                                   | Get list of files                                    |
| GET          | /vdsservice/vds/(vds_id)/rag/files/download                          | Download Rag File                                    |
| GET          | /vdsservice/vds/(vds_id)/(data_source_id}/db-connection              | Test the added DataSource                            |
| POST         | /vdsservice/vds/{vds_id}/rag/files/metadata                          | Add metadata for a file  (overwrite method)          |
| GET          | /vdsservice/vds/{vds_id}/rag/files/metadata                          | Getmetadata for a file                               |





## Training :

Once necessary docs are uploaded on VDS Data Source, you can use the APIs below to start training respective categories namely `ddl`, `dml` and `docs`. When all these are ready then you can trigger `/train-vanna-ai`
to train the model as a whole and then you can use sessions chat service to chat with the chat apis. 

| Request Type | Endpoint                                                           | Description                        |
|--------------|--------------------------------------------------------------------|------------------------------------|
| POST         | /trainingservice/{vds_id}/{data_source_id}/generate-ddl-commands   | Generate Ddl Commands for the added data source |
| GET          | /trainingservice/{vds_id}/{data_source_id}/ddl-commands            | Get Ddl Commands for the data source |
| GET          | /trainingservice/{vds_id}/{data_source_id}/dml-commands            | Get Dml Commands                    |
| GET          | /trainingservice/{vds_id}/{data_source_id}/db-docs                 | Get Db Docs                        |
| POST         | /trainingservice/{vds_id}/{data_source_id}/training          | Train with database                     |
| DELETE       | /trainingservice/{vds_id}/{data_source_id}/training-data           | Remove Training Data               |
| POST         | /trainingservice/{vds_id}/{data_source_id}/custom-sql              | Run Custom Sql                     |

## Session and Chat:

| Request Type | Endpoint                                      | Description                                   |
|--------------|-----------------------------------------------|-----------------------------------------------|
| POST         | /sessionservice/session                       | vds_id needs to be supplied for creating a session |
| POST         | /chatservice/chatbot-rag/(session_id)        | Use the ragbot to query documents in the vds  |
| POST         | /chatservice/chatbot-structured/(session_id) | Use the analytics bot to query databases in the vds | 

Once chat session is created you can use the chat service APIs to use respective chat service. The structured chat service also returns data figures that can be used to display charts. You can refer the `/docs` for more details on response.

The structured chat supports various kinds of charts. You can ask for the chart type in the query itself!

The charts available are: 

1. Scatter Plots
2. Line Plots
3. Bar Charts
4. Pie Charts
5. Box Plots
6. Histograms
7. Violin Plots
8. Heatmaps
9. 3D Scatter Plots
10. 3D Surface Plots
11. Bubble Charts
12. Polar Charts
13. Ternary Plots
14. Funnel Charts
15. Waterfall Charts
16. Candlestick Charts
17. Contour Plots
18. Streamline Plots
19. Choropleth Maps


