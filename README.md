# Data Warehouse and Engineering Project  
Welcome to this SQL data warehouse repository. This project demonstrates the building of a comprehensive modern data warehousing solution with SQL Server, using the Extract, Transform and Load process and data modeling. This portfolio project highlights industry best practices in data engineering. 

## Table of Contents
- [Project Requirement](#Project-Requirement)
- [Specifications](#Specifications)
- [Tools & Technologies](#tools--technologies)
- [Design Data Architecture](#Design-Data-Architecture)
  	- [Choose Data Management Approach](#choose-data-management-approach)
  	- [Design Data Layer](#design-data-layer)
  	- [High Level Data Architecture](#high-level-data-architecture)
- [Project Initialization](#project-initialization)
  	- [Create Project Task on Notion](#Create-Project-Task-on-Notion)
    - [Objects Naming Convention](#objects-naming-convention)
    - [Table Naming Convention](#table-naming-convention)
    - [Column Naming Convention](#column-naming-convention)
    - [Create Database and Schema](#create-database-and-schema)
- [Build Bronze Layer](#build-bronze-layer)
  	- [Analyzing: Source System](#analyzing-source-system)
  	- [Dataset Explained](#dataset-explained)
  	- [Coding: Data Ingestion](#coding-data-ingestion)
  	- [Validating: Data Completeness and Schema checks](#validating-data-completeness-and-schema-checks)
- [Build Silver Layer](#build-silver-layer)
  	- [Analyzing: Explore and Understand Data](#analyzing-explore-and-understand-data)
  	- [Document: Draw Data Integration](#document-draw-data-integration)
  	- [Coding: Data Cleansing](#coding-data-cleansing)
		- [Clean and Load bronze.crm_cust_info](#clean-and-load-bronzecrm_cust_info)
  		- [Types of Transformations on bronze.crm_cust_info](#types-of-transformations-on-bronzecrm_cust_info)
		- [Clean and Load bronze.crm_prd_info](#clean-and-load-bronzecrm_prd_info)
		- [Types of Transformations on bronze.crm_prd_info](#types-of-transformations-on-bronzecrm_prd_info)
		- [Clean and Load bronze.crm_sales_details](#clean-and-load-bronzecrm_sales_details)
		- [Types of Transformations on bronze.crm_sales_details](#types-of-transformations-on-bronzecrm_sales_details)
		- [Clean and Load bronze.erp_cust_az12](#clean-and-load-bronzeerp_cust_az12)
		- [Types of Transformations on bronze.erp_cust_az12](#types-of-transformations-on-bronzeerp_cust_az12)
		- [Clean and Load bronze.erp_loc_a101](#clean-and-load-bronzeerp_loc_a101)
		- [Types of Transformations on bronze.erp_loc_a101](#types-of-transformations-on-bronzeerp_loc_a101)
		- [Clean and Load bronze.erp_px_cat_g1v2](#clean-and-load-bronzeerp_px_cat_g1v2)
		- [Types of Transformations on bronze.erp_px_cat_g1v2](#types-of-transformations-on-bronzeerp_px_cat_g1v2)
		- [Types of Transformations on bronze.erp_px_cat_g1v2](#types-of-transformations-on-bronzeerp_px_cat_g1v2)
  	- [Validate: Data Correctness Check](#validate-data-correctness-check)
- [Build Gold Layer](#build-gold-layer)
  	- [Analyzing: Explore Business Objects](#analyzing-explore-business-objects)
  	- [Coding: Data Integration](#coding-data-integration)
  	- [Validate: Data Integration Checks](#validate-data-integration-checks)
  	- [Document: Draw Data Model of Star Schema](#document-draw-data-model-of-star-schema)
  	- [Document: Create Data Catalog](#document-create-data-catalog)
- [YouTube Videos](#youtube-videos)



---
### Project Requirement
What does the business need?
To develop a modern data warehouse using SQL Server to consolidate sales data for analytical reporting and decision-making.  

---
### Specifications

Here, we spell out how it should work and what the expected results should look like. We want to ensure that the goal (or problem) is achieved (or solved) by the outcome produced. The key here is to bridge the gap between business requirements and technical implementation.

- **Data Sources**: Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality**: Cleanse and resolve data quality issues prior to analysis.
- **Integration**: Combine both sources into a single, user-friendly data model designed for analytical queries.
- **Scope**: Focus on the latest dataset only; historization of data is not required. Meaning, no need to implement a **Slowly Changing Dimension (SCD)**.
- **Documentation**: Provide clear documentation of the data model to support both business stakeholders and analytics teams. 



---
### Tools & Technologies
- **`SQL Server & SSMS`**: This is the main engine and UI for the project implementation.
- **`CSV`**: This is the file format of data from the source system.
- **`Draw.io`**: This is the tool for sketching the data architecture and data model
- **`Notion`**: Managing the project phases was done using this tool.
- **`GitHub`**: Documentation and sharing the project were achieved via this tool.


---
### Design Data Architecture

#### Choose Data Management Approach

A mind map depicting the types of data architecture can be seen below. For this project we are building a **data warehouse** using the **Medallion Architecture**.

![Alt text](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/docs/Concept%20of%20Data%20Architecture2.gif)

---
#### Design Data Layer

In this project, the **Medallion Architecture** was selected among other data warehouse approaches. In this section the specifications for each layer, that is,  Bronze, Silver, and Gold, are spelt out as seen in the display below.

![Alt text](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/docs/data%20layers.png?raw=true)


---
#### High Level Data Architecture
![Alt text](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/docs/data%20architecture.png?raw=true)


---
### Project Initialization

#### Create Project Task on Notion

Notion has been used to organise and manage the project into Phases and Tasks. There are six (6) Phases and several tasks under each phase. 
For example, under the **"Build Bronze Layer"** phase, the following are the tasks:
  - a. Analysing: Source systems
  - b. Coding: Data ingestion
  - c. Validating: Data completeness and schema checks
  - d. Documents: Draw data flow in Draw.io
  - e. Commit code to Git Repo

A list of all the phases can be seen in the display below.

![Alt text](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/docs/NotionProjectManagement.png)


---
#### Objects Naming Convention
Several objects, such as schemas, tables, columns, views and stored procedures, were created in this project. This document outlines the naming convention applied for proper identification and classification of these objects in the data warehouse.


#### General Rules
-   **Naming Convention**: The snake_case was used in this project. That is, all letters are in lower case, and words are separated by underscores (_)
-   **Language**: All words are in the English language.
-   **Avoid Reserved words**: No keyword in SQL Server is to be used as a name to prevent conflict within the system.

----
#### Table Naming Convention

#### Bronze Rules
- All names must start with the source system name, and table names must match their original names without renaming them.
- **`<sourcesystem>_<entity>`**
	- **`<sourcesystem>`**:Name of the source system (e.g., crm, erp).
	- **`<entity>`**:Exact table name from the source system.
	- Example: crm_customer_info, i.e., customer information from the CRM system.

#### Silver Rules
- All names must start with the source system name, and table names must match their original names without renaming them.
- **`<sourcesystem>_<entity>`**
	- **`<sourcesystem>`**:Name of the source system (e.g., crm, erp).
	- **`<entity>`**:Exact table name from the source system.
	- Example: crm_customer_info, i.e., customer information from the CRM system.

#### Gold Rules
- All names must use meaningful, business names for the tables, starting with the category prefix.
- **`<category>_<entity>`**
	- **`<category>`**: Describes the role of the table, such as dim (dimension) or fact (fact table).
	- **`<entity>`**: Describes the name of the table, which is aligned with the business domain. (e.g. customers, products, sales).
	- Examples:
 		- **`dim_customers:`** dimension table for customer data
   		- **`fact_sales:`** fact table for sales transactions

----
#### Column Naming Convention

##### Surrogate Keys
- All primary keys in dimension tables must use the suffix _key.
- **`<table_name>_key`**
	- **`<table_name>`**:Refers to the name of the table or entity the key belongs to.
	- `_key`:A suffix indicating that this column is a surrogate key.
	- Example: `customer_key` (refers to surrogate key in a dim_customers table.

##### Technical Columns
- All technical columns must start with the prefix dwh_, followed by a descriptive name indicating the column's purpose.
- **`dwh_<column_name>`**
	- dwh: Prefix exclusively for system-generated metadata.
	- **`<column_name>`**: Descriptive name indicating the column's purpose.
	- Example: `dwh_load_date` (refers to a system-generated column used to store the date when the record was loaded).

##### Stored Procedure
- All stored procedures used for loading data must follow the naming pattern:
- **`load_<layer>`**.
	- **`<layer>`**: Represents the layer being loaded, such as bronze, silver or gold.
	- Examples:
		+ load_bronze(Stored procedure for loading into bronze layer)
		+ load_silver(Stored procedure for loading into silver layer)



#### Create Database and Schema

The database and schema were created using the script from the link below.

[init_database.sql](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/scripts/init_database.sql)

---
### Build Bronze Layer

#### Analyzing: Source System
In a bid to analyze the source system, questions such as the following will be asked:

<ins>Business context & Ownership</ins> <br>
Who owns the data? What business process does it support? What system and data documentation exist, and  is there a data model and data catalog?

<ins>Architecture & Technology</ins> <br>
How is the data stored in the source system (e.g., SQL Server, Oracle, etc.)? What are the integration capabilities?

<ins>Extraction and Load</ins> <br>
Incremental or Full load? What are the Data scope & historical needs? What is the expected size of the extracts? Are there any data volume restrictions or limitations? How to avoid impacting the source system's performance?. Authentication and authorization. Need for token, VPN, ip whitelisting, or SSH Keys.


#### Dataset Explained
In this project, the dataset is downloaded from two sources, an **ERP** and a **CRM** application. These are saved in two different folders, and each is comprised of several .CSV files. A **pull extraction method** was used to get the data, and a **file parsing technique** was used by SQL Server to read them.<br>
To download and restore the dataset, here is the link. <br>
[Dataset](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/tree/main/dataset)

#### Coding: Data Ingestion
According to the Bronze Layer specifications above, we need to create tables that match the structure and data types of the source system. The code below were used in creating six(6) tables for the bronze layer. It checks if the table exists before creating it. Also, the 'GO' batch separator has been used to separate each table and the script can be run at once.

```sql
if OBJECT_ID ('bronze.crm_cust_info','U') is not null
	DROP TABLE bronze.crm_cust_info;
Create table bronze.crm_cust_info 
(
	cst_id int,
	cst_key nvarchar(50),
	cst_firstname nvarchar(50),
	cst_lastname nvarchar(50),
	cst_marital_status nvarchar(50),
	cst_gndr nvarchar(50),
	cst_create_date date
);
go

if OBJECT_ID ('bronze.crm_prd_info','U') is not null
	DROP TABLE bronze.crm_prd_info;
Create table bronze.crm_prd_info
(
	prd_id int,
	prd_key nvarchar(50),
	prd_nm  nvarchar(50),
	prd_cost int,
	prd_line nvarchar(20),
	prd_start_dt datetime,
	prd_end_dt datetime
);
go


IF OBJECT_ID('bronze.crm_sales_details','U' ) IS NOT NULL
	DROP TABLE bronze.crm_sales_details;
Create table bronze.crm_sales_details
(
	sls_ord_num nvarchar(50),
	sls_prd_key nvarchar(50),
	sls_cust_id int,
	sls_order_dt int,
	sls_ship_dt int,
	sls_due_dt int,
	sls_sales int,
	sls_quantity int,
	sls_price int
);
go



IF OBJECT_ID('bronze.erp_cust_az12','U' ) IS NOT NULL
	DROP TABLE bronze.erp_cust_az12;
Create table bronze.erp_cust_az12
(
	CID nvarchar(50),
	BDATE date,
	GEN nvarchar(50)
);
go



IF OBJECT_ID('bronze.erp_loc_a101','U') IS NOT NULL
	DROP TABLE bronze.erp_loc_a101;
Create table bronze.erp_loc_a101
(
	CID nvarchar(50),
	CNTRY nvarchar(50)
);
go


IF OBJECT_ID('bronze.erp_px_cat_g1v2','U') IS NOT NULL
	DROP TABLE bronze.erp_px_cat_g1v2
Create table bronze.erp_px_cat_g1v2
(
	ID nvarchar(50),
	CAT nvarchar(50),
	SUBCAT nvarchar(50),
	MAINTENANCE nvarchar(50)
);
go
```

The method used to bring data into the target system in this project is **Bulk Insert**. The Bulk Insert method loads a massive amount of data from files such as CSV	into the database. Bulk Insert differs from the **Insert** method, which loads data row by row.<br>

The specifications of the **Bulk Insert** are as follows:<br>

```sql
BULK INSERT bronze.crm_cust_info 
FROM 'c:\mydocument\dataprojectportfolio\datawarehouse\dataset\crm\custinfo.csv' 
WITH
( 
	FIRSTROW = 2, 
	FIELDTERMINATOR = ',', 
	TABLOCK
);
```


The code above loads data to our database; however, this needs to be tested to ensure the right data in each field/column and that the number of rows matches those of the source system. <br>

$\color{red}{\textsf{WARNING}}$ <br>
Running the code above more than once will duplicate the data in the target database; therefore, the following line must be written above the bulk insert code:<br>

```sql
TRUNCATE TABLE bronze.crm_cust_info 
```

This was done for the six(6) files from the source system, and because this will be used frequently, it was wrapped in a **Stored Procedure** called **bronze.load_bronze**

The Result message has been modified to communicate a better output. The message now includes a printout of tables being truncated and inserted. The message also includes the duration for loading each table and the entire Bronze layer. To this end, the following variables were declared:<br>
```sql
DECLARE @start_time DATETIME, @end_time DATETIME, @batch_start_time DATETIME, @batch_end_time DATETIME;
```
Also, the **Try ... Catch** method has been used. In the event of an error occurring, the $\color{purple}{\textsf{ERROR MESSAGE}}$ and $\color{purple}{\textsf{ERROR NUMBER}}$ will be displayed. <br> 

Below is the original message.<br>

![Alt text](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/docs/USE%20NO%20PRINT%20for%20Msg.png)

Here is the modified message below.<br>

![Alt text](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/docs/USE%20PRINT%20for%20Msg.gif)

#### Validating: Data Completeness and Schema Checks

The table structure from the source system, as well as the columns (fields), the data type, and the number of records, has been checked to ascertain completeness.<br>

Below are the scripts (code) for creating the data definition language for the bronze layer and the stored procedure to load the bronze layer

[ddl_bronze.sql](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/scripts/bronze/ddl_bronze.sql)<br>
[proc_load_bronze.sql](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/scripts/bronze/proc_load_bronze.sql)



---
### Build Silver Layer
The silver layer is critical as it is the ground for transformation. Each table in the bronze layer will be examined, and every column in each table will be inspected for data quality and transformed before being loaded to the silver layer.

#### Analyzing: Explore and Understand Data
The tables in the bronze layer were queried in order to  understand each one and the relationships among them. This has been documented in the next section below by a diagram.
```sql
	select top (1000)  * from bronze.crm_cust_info
	select top (1000)  * from bronze.crm_prd_info
	select top (1000)  * from bronze.crm_sales_details
	select top (1000)  * from bronze.erp_cust_az12
	select top (1000)  * from bronze.erp_loc_a101
	select top (1000)  * from bronze.erp_px_cat_g1v2
```


#### Document: Draw Data Integration
After querying the bronze layer tables, the knowledge derived has been depicted below:<br>

![Alt text](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/docs/Data%20Integration%20Siver.png)

#### Coding: Data Cleansing
From the **Design Data Layer** section above, the object type for the silver layer is tables. The bronze layer tables are similar to those of the silver layer, but an extra column is added to the silver layer tables to capture metadata. Some types metadata columns are: create date, update date, file location, and source system. In this project, the create date was added with the data type `DATETIME2` and a default value of `GETDATE()`

##### Clean and Load bronze.crm_cust_info

(1) Checking for nulls and duplicates.<br>
The ID field must be unique, and the code below does the check. 

```sql
	SELECT cst_id, COUNT(*)
	FROM bronze.crm_cust_info
	GROUP BY cst_id
	HAVING COUNT(*) > 1 OR cst_id IS NULL
```
Upon seeing duplicates and nulls in the cst_id column, IDs with the most recent date or time will be selected and others discarded. The code below solves this.
```SQL
	SELECT * FROM 
	(
		SELECT 	* ,
				ROW_NUMBER() OVER(PARTITION BY cst_id ORDER BY cst_create_date DESC) AS flag_last
		FROM bronze.crm_cust_info
		WHERE cst_id IS NOT NULL	
	
	) t WHERE flag_last = 1	
```



(2) Checking for leading and trailing spaces. <br>
The code below was used to identify values with unwanted spaces, and there are only two(2) columns affected:  cst_firstname and cst_lastname.
```sql
	SELECT CST_FIRSTNAME
	FROM bronze.crm_cust_info
	WHERE cst_firstname != TRIM(cst_firstname)
	
	SELECT cst_lastname
	FROM bronze.crm_cust_info
	WHERE cst_firstname != TRIM(cst_lastname)
```
The following lines were used to remove the unwanted spaces:
```SQL
	SELECT 
		TRIM(cst_firstname) AS cst_firstname,
		TRIM(cst_lastname) AS cst_lastname
	FROM bronze.crm_cust_info
```

(3) Checks for standardization and consistency. <br>
The two(2) columns needing this are `cst_marital_status` and `cst_gndr`, and the code below was used to that effect. The UPPER() and TRIM() functions have been added to take care of lowercase and unwanted spaces for future records. 
```sql
	SELECT	
		CASE WHEN cst_marital_status = 'M' THEN 'Married'
			WHEN cst_marital_status = 'S' THEN 'Single'
			ELSE 'n/a'
		END	[cst_marital_status]
      	,CASE WHEN UPPER(TRIM(cst_gndr)) = 'F' THEN 'Female'
			WHEN UPPER(TRIM(cst_gndr)) = 'M' THEN 'Male'
			ELSE 'n/a'
		END [cst_gndr]
	FROM 
	 	(
			SELECT 	* ,
				ROW_NUMBER() OVER(PARTITION BY cst_id ORDER BY cst_create_date DESC) AS flag_last
			FROM bronze.crm_cust_info
			WHERE cst_id IS NOT NULL	

		) t WHERE flag_last = 1	
```
(4) Loading into the Silver Table: **silver.crm_cust_info** <br>
Once all transformations have been carried out, we load them into the silver layer table. This was done as seen below:

```sql
INSERT INTO silver.crm_cust_info
	(
	   [cst_id]
      ,[cst_key]
      ,[cst_firstname]
      ,[cst_lastname]
      ,[cst_marital_status]
      ,[cst_gndr]
      ,[cst_create_date]
	)

SELECT [cst_id]
      ,[cst_key]
      ,TRIM([cst_firstname])
      ,TRIM([cst_lastname])
      ,CASE WHEN cst_marital_status = 'M' THEN 'Married'
			WHEN cst_marital_status = 'S' THEN 'Single'
			ELSE 'n/a'
		END	[cst_marital_status]
      ,CASE WHEN UPPER(TRIM(cst_gndr)) = 'F' THEN 'Female'
			WHEN UPPER(TRIM(cst_gndr)) = 'M' THEN 'Male'
			ELSE 'n/a'
		END [cst_gndr]
      ,[cst_create_date]
  FROM 
 (
	SELECT 
	* ,
	ROW_NUMBER() OVER(PARTITION BY cst_id ORDER BY cst_create_date DESC) AS flag_last
	FROM bronze.crm_cust_info
	WHERE cst_id IS NOT NULL	

) t WHERE flag_last = 1	

```
(5) Testing the data loaded into the Silver Layer to ensure cleanliness.
All the checks done above on the bronze.crm_cust_info will be tested against the silver.crm_cust_info. It is expected that there are no records or all clean data.


```sql
	SELECT cst_id, COUNT(*)
	FROM silver.crm_cust_info
	GROUP BY cst_id
	HAVING COUNT(*) > 1 OR cst_id IS NULL
```

```sql
	SELECT CST_FIRSTNAME
	FROM silver.crm_cust_info
	WHERE cst_firstname != TRIM(cst_firstname)
	
	SELECT cst_lastname
	FROM silver.crm_cust_info
	WHERE cst_lastname != TRIM(cst_lastname)
```

When testing for distinct values in the `cst_marital_status` and `cst_gndr` columns:<br>
For values in the `cst_marital_status` column, the following should appear: 'Married for 'M',  'Single' for 'S ', and 'n/a' for 'NULL'.<br>
For values in the `cst_gndr` column, the following should appear: 'Male for 'M',  'Female' for 'F' and 'n/a' for 'NULL'.<br>

```sql		
	SELECT	distinct cst_marital_status
	FROM 	silver.crm_cust_info

	SELECT	distinct cst_gndr 
	FROM 	silver.crm_cust_info
```
##### Types of Transformations on bronze.crm_cust_info:
- Removing unwanted spaces using the TRIM() function.
- Normalization and Standardization using the CASE statement to fill coded values.
- Remove duplicates by using the Windows function in a subquery.
- Handled null/missing values by using the CASE statement and specifying the 'n/a' for NULLS



##### Clean and Load bronze.crm_prd_info

(1) Checking for nulls and duplicates in the `prd_id` field using the code below.<br>

```sql
	SELECT prd_id, COUNT(*)
	FROM bronze.crm_prd_info
	group by prd_id
	HAVING prd_id IS NULL or COUNT(*) > 1
```
This returns no results, meaning this column is good.

(2) Derive other fields. Column `prd_key` is split into two(2) other fields by the codes below:

```sql
	SELECT TOP (1000) 
	 	prd_key,
    	REPLACE(SUBSTRING(prd_key,1,5),'-','_') as cat_id,
    	SUBSTRING(prd_key,7,len(prd_key)) as prd_key
	FROM [DataWarehouse].[bronze].[crm_prd_info]
```

(3) Check for unwanted spaces in column `prd_nm`.  The code below was used for this, but no results was displayed, indicating no unwanted spaces.

```sql
	SELECT [prd_nm]
	FROM bronze.crm_prd_info
	WHERE [prd_nm] != trim([prd_nm])
```
(4) Checking for NULLS and negative values in the prd_cost column
```sql
	SELECT 	prd_cost,
			ISNULL(prd_cost,0) AS prd_cost
	FROM bronze.crm_prd_info
	WHERE prd_cost < 0 OR prd_cost IS NULL
```

Handled null values by using the ISNULL() function to replace NULLS with '0'.<br>
This was done on the column `prd_cost`. 
```sql
	SELECT 	prd_cost,
			ISNULL(prd_cost,0) AS prd_cost
	FROM bronze.crm_prd_info
```

(5) Data enrichment. The code in the `prd_line` column were changed to be friendly rather than cryptic.
```sql
	SELECT 
	CASE UPPER(TRIM(prd_line))
		WHEN 'M' THEN 'Mountain'
		WHEN 'R' THEN 'Road'
		WHEN 'O' THEN 'Other Sales'
		WHEN 'T' THEN 'Touring'
		ELSE 'n/a'
	END AS prd_line
	FROM bronze.crm_prd_info
```
(6) Dealing with the `prd_start_dt` and `prd_end_dt`<br>
The test was to ensure `prd_end_dt` is not less than `prd_start_dt`. See the code below:

```sql
	SELECT 
		prd_start_dt,
		prd_end_dt
	FROM bronze.crm_prd_info
	WHERE prd_end_dt < prd_start_dt
```
Solving the result sets from the code above.
```sql
	SELECT 
		CAST(prd_start_dt AS DATE) AS prd_start_dt,
		CAST(LEAD(prd_end_dt) OVER(PARTITION BY prd_key ORDER BY prd_start_dt) -1 AS DATE) AS prd_end_dt
	FROM bronze.crm_prd_info
```
It should be noted that the DDL code for creating the silver table, silver.crm_prd_info, was modified to accommodate the result set. Specifically, the DATETIME data type was changed to DATE for columns `prd_start_dt` and `prd_end_dt`.

(7) Loading into the Silver Table: silver.crm_prd_info
```sql
INSERT INTO silver.crm_prd_info
	  ( [prd_id]
      ,[cat_id]
      ,[prd_key]
      ,[prd_nm]
      ,[prd_cost]
      ,[prd_line]
      ,[prd_start_dt]
      ,[prd_end_dt])
SELECT
	prd_id,
	REPLACE(SUBSTRING(prd_key,1,5),'-','_') as cat_id,
    SUBSTRING(prd_key,7,len(prd_key)) as prd_key,
	prd_nm,
	ISNULL(prd_cost,0) AS prd_cost,
	CASE UPPER(TRIM(prd_line))
		WHEN 'M' THEN 'Mountain'
		WHEN 'R' THEN 'Road'
		WHEN 'O' THEN 'Other Sales'
		WHEN 'T' THEN 'Touring'
		ELSE 'n/a'
	END AS prd_line,
	CAST(prd_start_dt AS DATE) AS prd_start_dt,
	CAST(LEAD(prd_end_dt) OVER(PARTITION BY prd_key ORDER BY prd_start_dt) -1 AS DATE) AS prd_end_dt
FROM bronze.crm_prd_info
```
(8) Testing the data loaded into **silver.crm_prd_info**<br>
Testing for duplicates and NULL in the product id
```sql
	SELECT prd_id, COUNT(*)
	FROM silver.crm_prd_info
	group by prd_id
	HAVING prd_id IS NULL or COUNT(*) > 1
```

Test for unwanted spaces
```sql
	SELECT prd_nm
	FROM silver.crm_prd_info
	WHERE prd_nm != trim(prd_nm)
```
Test for NULLS or negative values; there should be '0' instead.
```sql
	SELECT 	prd_cost
	FROM silver.crm_prd_info
	WHERE prd_cost < 0 OR prd_cost IS NULL
```
Testing data enrichment to see no cryptic values
```sql
	SELECT DISTINCT prd_line
	FROM silver.crm_prd_info
```
Test that prd_end_dt is not less than prd_start_dt
```sql
	SELECT 
		prd_start_dt,
		prd_end_dt
	FROM silver.crm_prd_info
	WHERE prd_end_dt < prd_start_dt
```

##### Types of Transformations on bronze.crm_prd_info:
- Derived columns from the original `prd_key` in bronze.crm_prd_info
- Handled NULL values by using the ISNULL() function to replace NULLS with '0'
- Data type casting the date column from DATETIME to DATE
- Normalization and Standardization using the CASE statement to replace coded values.
- Data enrichment to add new values.

##### Clean and Load bronze.crm_sales_details 

(1) Check for unwanted spaces in `sls_ord_num`.
```sql
	SELECT  
	       	sls_ord_num
	    	,sls_prd_key
	    	,sls_cust_id
	    	,sls_order_dt
	    	,sls_ship_dt
	    	,sls_due_dt
	    	,sls_sales
	    	,sls_quantity
	    	,sls_price
  	FROM bronze.crm_sales_details
 	WHERE sls_ord_num != TRIM(sls_ord_num)
```
The query returns a nil result set, meaning no unwanted spaces in the column.

(2) Checking the referential integrity (or orphaned records) of the product key in bronze.crm_sales_details and silver.crm_prd_info
```sql
	 SELECT  
	      	sls_ord_num
	    	,sls_prd_key
	    	,sls_cust_id
	   	 	,sls_order_dt
		    ,sls_ship_dt
		    ,sls_due_dt
		    ,sls_sales
		    ,sls_quantity
		    ,sls_price
  	FROM bronze.crm_sales_details
 	WHERE sls_prd_key NOT IN (SELECT prd_key FROM silver.crm_prd_info)
```
No result set was returned, indicating no referential integrity problem.

(3) Checking the referential integrity (or orphaned records) of the customer id in bronze.crm_sales_details and silver.crm_cust_info
```sql
	SELECT  
		    sls_ord_num
		    ,sls_prd_key
		    ,sls_cust_id
		    ,sls_order_dt
		    ,sls_ship_dt
		    ,sls_due_dt
		    ,sls_sales
		    ,sls_quantity
		    ,sls_price
	FROM DataWarehouse.bronze.crm_sales_details
	WHERE sls_cust_id NOT IN (SELECT cst_id FROM silver.crm_cust_info)
```
No results were returned, indicating no referential integrity issues.

(4) Checking for invalid dates on `sls_order_dt`, `sls_ship_dt` and `sls_due_dt`.
```sql
	SELECT  
			sls_order_dt
	FROM 	bronze.crm_sales_details
	WHERE   sls_order_dt <= 0 OR        --Where date is less than or equal to 0 
			LEN(sls_order_dt) != 8 OR   --Where date lenght is not equal to 8 digits
			sls_order_dt > 20500101 OR  --Where date is greater than 20500101 (unrealistic or outlier dates)
			sls_order_dt < 19000101     --Where date is less than 19000101 (unrealistic or outlier dates)
```
To fix the result set returned, see the code below.

```sql
		SELECT
    		CASE
        		WHEN sls_order_dt <= 0
		          OR LEN(sls_order_dt) != 8
		          OR sls_order_dt > 20500101
		          OR sls_order_dt < 19000101
            	THEN NULL
        		ELSE CAST(CAST(sls_order_dt AS VARCHAR(8)) AS DATE)
   			END AS sls_order_dt
		FROM bronze.crm_sales_details;
```
Checking for invalid dates in `sls_ship_dt` and `sls_due_dt` returned no results. However, to capture any future invalid dates, the CASE statement used for `sls_order_dt` was applied to them.

(5) Checking for invalid orders. 
The normal sequence is to place an order, ship the item, and estimate the due delivery date. <br>
Meaning, `sls_order_dt` should be less than  `sls_ship_dt` and should be less than `sls_due_dt` 

```sql 
		SELECT
		      sls_order_dt
		      ,sls_ship_dt
		      ,sls_due_dt
       FROM bronze.crm_sales_details
	   WHERE sls_order_dt > sls_ship_dt OR
	   		 sls_order_dt > sls_due_dt
```
The result set was empty, meaning no invalid orders.

(6) Checking the **business rule** is applied, that is  `sls_sales` = `sls_quantity` * `sls_price`. <br>
No negative numbers, no zeros, and no NULLS must be enforced.

```sql
	SELECT 
       sls_sales
      ,sls_quantity
      ,sls_price
  FROM bronze.crm_sales_details
  WHERE sls_sales != sls_quantity * sls_price OR
  		sls_sales <= 0 OR sls_quantity <= 0 OR sls_price <= 0 OR
		sls_sales IS NULL OR sls_quantity IS NULL OR sls_price IS NULL
```
Fixing the business rules enforcement.
```sql
	SELECT 
      old_sls_sales,
      old_sls_quantity,
      old_sls_price,
      CASE 
            WHEN sls_sales IS NULL OR sls_sales <= 0 OR sls_sales != sls_quantity * sls_price
            THEN sls_quantity * ABS(sls_price)
            ELSE sls_sales
      END AS sls_sales,
      sls_quantity,
      CASE 
            WHEN sls_price IS NULL OR sls_price <= 0 
            THEN sls_sales / sls_quantity
            ELSE sls_price
      END AS sls_price
  FROM bronze.crm_sales_details
```
(7) Inserting into the silver.crm_business_details<br>
Before loading into the silver layer table, the table structure is inspected to ensure it will accommodate data from bronze.crm_sales_details.
```sql
INSERT INTO silver.crm_sales_details
      (
       sls_ord_num
      ,sls_prd_key
      ,sls_cust_id
      ,sls_order_dt
      ,sls_ship_dt
      ,sls_due_dt
      ,sls_sales
      ,sls_quantity
      ,sls_price
      )
SELECT
       sls_ord_num,
       sls_prd_key,
       sls_cust_id,
       CASE
        		WHEN sls_order_dt <= 0
		          OR LEN(sls_order_dt) != 8
		          OR sls_order_dt > 20500101
		          OR sls_order_dt < 19000101
            	THEN NULL
        		ELSE CAST(CAST(sls_order_dt AS VARCHAR(8)) AS DATE)
   		END AS sls_order_dt,
       CASE
        		WHEN sls_ship_dt <= 0
		          OR LEN(sls_ship_dt) != 8
		          OR sls_ship_dt > 20500101
		          OR sls_ship_dt < 19000101
            	THEN NULL
        		ELSE CAST(CAST(sls_ship_dt AS VARCHAR(8)) AS DATE)
   		END AS sls_ship_dt,    
       CASE
        		WHEN sls_due_dt <= 0
		          OR LEN(sls_due_dt) != 8
		          OR sls_due_dt > 20500101
		          OR sls_due_dt < 19000101
            	THEN NULL
        		ELSE CAST(CAST(sls_due_dt AS VARCHAR(8)) AS DATE)
   		END AS sls_due_dt,
       CASE 
            WHEN sls_sales IS NULL OR sls_sales <= 0 OR sls_sales != sls_quantity * sls_price
            THEN sls_quantity * ABS(sls_price)
            ELSE sls_sales
      END AS sls_sales,
      sls_quantity,
      CASE 
            WHEN sls_price IS NULL OR sls_price <= 0 
            THEN sls_sales / sls_quantity
            ELSE sls_price
      END AS sls_price
  FROM bronze.crm_sales_details
```
(8) Testing the loaded data in silver.crm_sales_details. <br> 
Simply copy each checks above and change the schema from bronze to silver <br>

Testing for invalid date orders. 
```sql 
	SELECT *   
 	FROM silver.crm_sales_details
	WHERE sls_order_dt > sls_ship_dt OR sls_order_dt > sls_due_dt
```

Testing for negative numbers, zeros, and NULLS in columns `sls_sales` = `sls_quantity` * `sls_price`. <br>  
```sql
	SELECT DISTINCT
       sls_sales,
       sls_quantity,
       sls_price
  FROM silver.crm_sales_details
  WHERE sls_sales != sls_quantity * sls_price OR
  		sls_sales <= 0 OR sls_quantity <= 0 OR sls_price <= 0 OR
		sls_sales IS NULL OR sls_quantity IS NULL OR sls_price IS NULL
```

##### Types of Transformations on bronze.crm_sales_details:

- Handling invalid data (dates that are 0 or have more than 8 digits) to NULL
- Data type casting INT to VARCHAR and VARCHAR to DATE
- Handling invalid data and missing data for the sls_sales by deriving column from existing ones

##### Clean and Load bronze.erp_cust_az12
(1) Removing the extra characters "NAS" 

```sql
	SELECT
		CASE WHEN CID LIKE 'NAS%' THEN SUBSTRING(CID,4,LEN(cid))
				ELSE CID
		END as CID
	FROM bronze.erp_cust_az12
```
(2) Checking for invalid dates
```sql
	SELECT 
		bdate
	FROM bronze.erp_cust_az12
	WHERE BDATE < '19200101' OR BDATE > GETDATE()
```
Fixing invalid dates. 
```sql
	SELECT
		CASE WHEN bdate > GETDATE() THEN NULL
			 ELSE bdate
		END as bdate
	FROM bronze.erp_cust_az12
```
(3) Checking for unwanted spaces, missing and invalid Gender 
```sql
	SELECT DISTINCT
		gen
	FROM  bronze.erp_cust_az12
```
Fixing the gender column

```sql
	SELECT DISTINCT
		gen,
		CASE WHEN UPPER(TRIM(gen)) IN ('F', 'Female') THEN 'Female'
			 WHEN UPPER(TRIM(gen)) IN ('M', 'Male') THEN 'Male'
			 ELSE 'n/a'
		END as gen
FROM  bronze.erp_cust_az12
```

(4) Inserting data into the silver.erp_cust_az12<br>
```sql
INSERT INTO silver.erp_cust_az12
(
	CID,
	BDATE,
	GEN
)
SELECT 
	CASE WHEN CID LIKE 'NAS%' THEN SUBSTRING(CID,4,LEN(cid))
			ELSE CID
	END as CID,
	CASE WHEN bdate > GETDATE() THEN NULL
		 ELSE bdate
	END as BDATE,
	CASE WHEN UPPER(TRIM(gen)) IN ('F', 'Female') THEN 'Female'
		 WHEN UPPER(TRIM(gen)) IN ('M', 'Male') THEN 'Male'
		 ELSE 'n/a'
	END as GEN
FROM bronze.erp_cust_az12
```
(5) Testing the loaded data in silver.erp_cust_az12<br>

Testing for invalid dates
```sql
	SELECT 
		bdate
	FROM silver.erp_cust_az12
	WHERE BDATE < '19200101' OR BDATE > GETDATE()
```

Testing for unwanted spaces, missing and invalide Gender
```sql
	SELECT DISTINCT
		gen
	FROM  silver.erp_cust_az12
```

##### Types of Transformations on bronze.erp_cust_az12:
- Handled invalid values in the CID column and invalid dates for BDATE
- Data normalization by mapping the code to friendly values and handling missing values

##### Clean and Load bronze.erp_loc_a101
(1) Checking referential integrity between the cid column and the cst_key column in silver.crm_cust_info table
```sql
	SELECT cid 
	FROM bronze.erp_loc_a101
	WHERE cid not in (SELECT cst_key from silver.crm_cust_info)
```
The result shows there is an hyphen (a minus sign) that should be replace in the cid column
```sql
	SELECT cid,
			REPLACE(cid,'-','') as newcid
	FROM bronze.erp_loc_a101
	WHERE REPLACE(cid,'-','') 
		not in (SELECT cst_key FROM silver.crm_cust_info)
```
(2) Checking standardization and consistency 
```sql
	SELECT DISTINCT cntry
	FROM bronze.erp_loc_a101
```
To fix the inconsistencies:

```sql
	SELECT DISTINCT cntry,
		CASE WHEN TRIM(cntry) = ' ' THEN 'n/a'
			 WHEN TRIM(cntry)  IS NULL THEN 'n/a'
			 WHEN TRIM(cntry) = 'DE' THEN 'Germany'
			 WHEN TRIM(cntry) = 'USA' THEN 'United States'
			 WHEN TRIM(cntry) = 'US' THEN 'United States'
			 ELSE TRIM(cntry)
		END AS cntry
	FROM bronze.erp_loc_a101
```
(3) Inserting data into silver.erp_loc_a101
```sql
INSERT INTO silver.erp_loc_a101
(
	CID,
	CNTRY
)
SELECT 
	REPLACE(cid,'-','') as CID,
	CASE WHEN TRIM(cntry) = ' ' THEN 'n/a'
			 WHEN TRIM(cntry)  IS NULL THEN 'n/a'
			 WHEN TRIM(cntry) = 'DE' THEN 'Germany'
			 WHEN TRIM(cntry) = 'USA' THEN 'United States'
			 WHEN TRIM(cntry) = 'US' THEN 'United States'
			 ELSE TRIM(cntry)
		END AS CNTRY
FROM bronze.erp_loc_a101
```
(4) Testing the loaded data in silver.erp_loc_a101<br>
Test for consistency 
```sql
	SELECT DISTINCT cntry
	FROM silver.erp_loc_a101
```
##### Types of Transformations on bronze.erp_loc_a101:
- Handled invalid values in the CID column, removing the '-'
- Handled missing and blank values and unwanted spaces


##### Clean and Load bronze.erp_px_cat_g1v2
(1) Checking for unwanted spaces
 ```sql
	 SELECT *
	 FROM bronze.erp_px_cat_g1v2
	 WHERE CAT != TRIM(CAT) OR SUBCAT != TRIM(SUBCAT) OR MAINTENANCE != TRIM(MAINTENANCE)
```
No result was returned, indicating no unwanted spaces.
(2) Checking for data standardization or inconsistencies
```sql

 SELECT DISTINCT CAT
 FROM bronze.erp_px_cat_g1v2


 SELECT DISTINCT SUBCAT
 FROM bronze.erp_px_cat_g1v2

 SELECT DISTINCT MAINTENANCE
 FROM bronze.erp_px_cat_g1v2
```
All columns look good.

(3) Inserting clean data into  silver.erp_px_cat_g1v2

```sql

INSERT INTO silver.erp_px_cat_g1v2
(
	ID,
	CAT,
	SUBCAT,
	MAINTENANCE
) 
SELECT 
	ID,
	CAT,
	SUBCAT,
	MAINTENANCE
FROM bronze.erp_px_cat_g1v2
```

##### Types of Transformations on bronze.erp_px_cat_g1v2:
- No transformation was done

#### Validate: Data Correctness Check



---
### Build Gold Layer

#### Analyzing: Explore Business Objects
#### Coding: Data Integration
#### Validate: Data Integration Checks
#### Document: Draw Data Model of Star Schema
#### Document: Create Data Catalog

---
<ins>Data Lineage</ins>
![Alt text](https://github.com/Oyetola-Project-Profile/SQL-data-warehouse-project/blob/main/docs/data%20linage.png?raw=true)



---
### YouTube Videos
<details>
<summary>Click to expand</summary>
Production in progress.
</details>


---
<details>
<summary>Click to expand</summary>
Project in progress... Compiling ReadMe.md.
</details>
