### Table of Contents 
1. [About](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#about)
2. [Script Format](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#script-format)
   1. [jdbc.query()](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcqueryselectquery)
   3. [jdbc.execute(selectQuery)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcexecuteselectquery)
   4. [jdbc.getNextUniqueName()](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcgetnextuniquename)
   5. [jdbc.getTable(userId, tableName, tableType)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcgettableuserid-tablename-tabletype)
   6. [jdbc.getTable(tableId)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcgettabletableid)
   7. [jdbc.getTable(generatedName)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcgettablegeneratedname)
   7. [jdbc.downloadTable(table)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcdownloadtabletable)
   8. [jdbc.uploadTable(sourceName, targetName, tableType, originalColumns)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcuploadTablesourceName-targetName-tabletype-originalcolumns)
   9. [jdbc.deleteTable(tableId)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcdeletetabletableid)
   10. [jdbc.addTableTag(Long tableId, String tagName)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcaddtabletaglong-tableid-string-tagname)
   10. [jdbc.getTableTags(tableId)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcgettabletagstableid)
   11. [jdbc.deleteTableTag(tableId, tagName)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcdeletetabletagtableid-tagname)
   12. [jdbc.getTableHeaderInfo(tableId)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcgettableheaderinfotableid)
   13. [jdbc.saveTableHeaderInfo(tableId, headerInfo)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcsavetableheaderinfotableid-headerinfo)
   14. [jdbc.deleteTableHeaderInfo(tableId)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcdeletetableheaderinfotableid)
   15. [jdbc.postgresExternalQuery(String host, String database, String username, String password, String sql)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcpostgresexternalquerystring-host-string-database-string-username-string-password-string-sql)
   16. [jdbc.batchInsert(generatedName, columns, params)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcbatchinsertgeneratedname-columns-params)
3. [How To Write Script](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#how-to-write-script)
   1. [How to read input](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#how-to-read-input)
   2. [How to create new tables](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#how-to-create-new-tables)
   3. [Future modifications](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#future-modifications)
4. [How To Upload](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#how-to-upload)
5. [How To Execute](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#how-to-execute)
6. [Example](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#example)

# About
"Generic Executor" has a mechanism that allows to execute python scripts without significant restrictions.

# Script Format
All "generic" scripts **MUST** be wrapped inside `Generic` class and has function named execute_generic with two parameters: `input` and `jdbc`.

Example:

```
class Generic:
    def execute_generic(self, input, jdbc, info):
        return
```

### More about `input` parameter
It's a dictionary that represents user input deserialized from JSON object.
For example user provided following input:

```
{"a":["1", "2"], "b": "c"}
```
- Array ["1", "2"] could be accessed in this way: `input['a']`
- String "c" could be accessed in this way: `input['b']`

### More about `info` parameter
It's an object that provide access to following fields:

* `ownerId` - id of the user who is responsible for script execution
* `flowId` - id of the document to which belongs input parameters
* `scriptOrder` - execution order of the script in whole document


### What is `jdbc` parameter
A java object that helps to make calls to database. It exposes several methods that allow to execute direct search queries in database and to get/create/modify/delete entities such as table, tags, header-info.

#### jdbc.query(selectQuery)
Returns a list of dictionaries, each dictionary represents a {column_name:column_value} pair.
For example following call:
```
jdbc.query("SELECT * FROM hello_world")
```

May return following object:
```
[{'id': 1, 'name': 'John'}, {'id': 2, 'name': 'Joe'}]
```

#### jdbc.execute(selectQuery)
Does not return any value and could be use for queries like this:

```
jdbc.execute("DROP TABLE IF EXISTS hello_world")
```

#### jdbc.getNextUniqueName()
Returns an unique generated string which looks like: `generated_1584473284845`. This method does not require any parameter and is intended to be used in naming new tables/columns.
```
jdbc.getNextUniqueName()
```

#### jdbc.getTable(userId, tableName, tableType)
Each uploaded table could be identified by following params: user Id who uploaded the table, table name and table type(one of EXCEL_TABLE, WORD_TABLE)

**Accepts**:
1. userId - id of the user who uploaded the table(could be the same as ownerId from `def execute_generic(self, input, jdbc, info):`)
2. tableName - name of the table
3. tableType - one of two string values: `EXCEL_TABLE`, `WORD_TEXT`

**Returns** `null` if table does not exists or the caller does not have read permission, otherwise an object that represents the `table` entity and looks like:
```
{
	"id": 3322,
	"name": "testTable",
	"tableType": "EXCEL_TABLE",
	"generatedName": "generated_1601355748153",
	"columns": [{
		"original": "numerus",
		"generated": "generated_1601355748145"
	}, {
		"original": "language",
		"generated": "generated_1601355748146"
	}, {
		"original": "id1",
		"generated": "generated_1601355748147"
	}, {
		"original": "value1",
		"generated": "generated_1601355748148"
	}, {
		"original": "lookup_id",
		"generated": "generated_1601355748149"
	}, {
		"original": "lookup_text",
		"generated": "generated_1601355748150"
	}]
}
```

#### jdbc.getTable(tableId)
Each uploaded table could be identified by its id

**Accepts**:
1. tableId - id of the table

**Returns** `null` if table does not exists or the caller does not have read permission, otherwise an object that represents the `table` entity and looks like:
```
{
	"id": 3322,
	"name": "testTable",
	"tableType": "EXCEL_TABLE",
	"generatedName": "generated_1601355748153",
	"columns": [{
		"original": "numerus",
		"generated": "generated_1601355748145"
	}, {
		"original": "language",
		"generated": "generated_1601355748146"
	}, {
		"original": "id1",
		"generated": "generated_1601355748147"
	}, {
		"original": "value1",
		"generated": "generated_1601355748148"
	}, {
		"original": "lookup_id",
		"generated": "generated_1601355748149"
	}, {
		"original": "lookup_text",
		"generated": "generated_1601355748150"
	}]
}
```
#### jdbc.getTable(generatedName)

Each uploaded table could be identified by its generatedName field

**Accepts**:
1. generatedName - name that represents real table name in database with the data which was uploaded by the user

**Returns** `null` if table does not exists or the caller does not have read permission, otherwise an object that represents the `table` entity and looks like:
```
{
	"id": 3322,
	"name": "testTable",
	"tableType": "EXCEL_TABLE",
	"generatedName": "generated_1601355748153",
	"columns": [{
		"original": "numerus",
		"generated": "generated_1601355748145"
	}, {
		"original": "language",
		"generated": "generated_1601355748146"
	}, {
		"original": "id1",
		"generated": "generated_1601355748147"
	}, {
		"original": "value1",
		"generated": "generated_1601355748148"
	}, {
		"original": "lookup_id",
		"generated": "generated_1601355748149"
	}, {
		"original": "lookup_text",
		"generated": "generated_1601355748150"
	}]
}
```
#### jdbc.downloadTable(table)
Clone table from analysis24 database to one of processing schemas

#### jdbc.uploadTable(sourceName, targetName, tableType, originalColumns)
Method allows to upload processed table to analysis24 database. First it uploads provided table to analysis24 database. Then it alters newly created table with `id` column(as primary key). After it makes modifications in 2 database tables: `tables`, `table_columns`. If the record in `tables` table with the provided `name`, `table_type` and `owner_id`(user who called the script no need to pass it as a parameter back-end knows it from execution context) does not exists, then it creates it. Then it creates records in `table_columns` table where maps columns from newly created table to columns from `originalColumns`.

**Accepts**:
1. sourceName - name of the table in processing schema.
2. tableName - name of the table which should be added in `tables`(could be the name of already existed table in this case tables record will be updated with new generated_name)
3. tableType - one of two string values: `EXCEL_TABLE`, `WORD_TEXT`
4. originalColumns - list of original (not generated) column names that represents all column names from new table(which should be created from select query) without `id` column

**Returns** an object that represents the `table` entity and looks like:
```
{
	"id": 3322,
	"name": "testTable",
	"tableType": "EXCEL_TABLE",
	"generatedName": "generated_1601355748153",
	"columns": [{
		"original": "numerus",
		"generated": "generated_1601355748145"
	}, {
		"original": "language",
		"generated": "generated_1601355748146"
	}, {
		"original": "id1",
		"generated": "generated_1601355748147"
	}, {
		"original": "value1",
		"generated": "generated_1601355748148"
	}, {
		"original": "lookup_id",
		"generated": "generated_1601355748149"
	}, {
		"original": "lookup_text",
		"generated": "generated_1601355748150"
	}]
}
```
#### jdbc.deleteTable(tableId)
Deletes record from `tables` table with provided id and all its database relations.

**Accepts**:
1. tableId - id of the table

**Returns** true if table was deleted

#### jdbc.addTableTag(Long tableId, String tagName)

Adds provided tag to a table with provided id;

**Accepts**:
1. tableId - id of the table


#### jdbc.getTableTags(tableId)

Get all available tags for table with provided id;

**Accepts**:
1. tableId - id of the table

**Returns** empty list if there are no tags, otherwise a list of tag names, e.g:

```
["tag1", "tag2"]
```

#### jdbc.deleteTableTag(tableId, tagName)

Deletes provided tag from a table with provided id

**Accepts**:
1. tableId - id of the table
2. tagName - name of the tag


#### jdbc.getTableHeaderInfo(tableId)
Gets header_info record associated with provided table id

**Accepts**:
1. tableId - id of the table

**Return** `null` if there is no header_info, otherwise an object that looks like this:
```
{
	"cornerInfo": "cornerInfo",
	"headerInfo": "headerInfo",
	"labelInfo": "labelInfo",
	"tableInfo": "tableInfo"
}
```

#### jdbc.saveTableHeaderInfo(tableId, headerInfo)
Creates/updated header_info record associated with provided table id. Accepts object that has been returned by [jdbc.getTableHeaderInfo(tableId)](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#jdbcgettableheaderinfotableid) or json string that represents this object or a python object that looks like:
```
{
	"cornerInfo": "cornerInfo",
	"headerInfo": "headerInfo",
	"labelInfo": "labelInfo",
	"tableInfo": "tableInfo"
}
```

**Accepts**:
1. tableId - id of the table
2. headerInfo - header info object

**Returns** header info object that looks like:
```
{
	"cornerInfo": "cornerInfo",
	"headerInfo": "headerInfo",
	"labelInfo": "labelInfo",
	"tableInfo": "tableInfo"
}
```
#### jdbc.deleteTableHeaderInfo(tableId)
Deletes header_info record associated with provided table id.

**Accepts**:
1. tableId - id of the table

#### jdbc.postgresExternalQuery(String host, String database, String username, String password, String sql) 
Executes query in external postgres database. Server tries to establish connection using default postgres port `5432`
**Accepts**:
1. host - The host name of the server
2. database - Name of the database to connect
3. username - user login
4. password - user password
5. sql - SQL query that returns data

#### jdbc.batchInsert(generatedName, columns, params)
Inserts data in batch
**Accepts**:
1. generatedName - generated name of the table
2. columns - generated column names
3. params - two dimensional list

Example of usage:
```
class Generic:
    def execute_generic(self, input, jdbc, info):
        # get table object e.g:
        # {"id":1,"name":"table_name","tableType":"EXCEL_TABLE","generatedName":"generated_1601355748153","columns":[]}
        table = jdbc.getTable(input['id'])

        # download table to processing schema
        jdbc.downloadTable(table.id)

        # get list of generated column names
        generated_columns = [column.generated for column in table.columns]

        # get list of original column names
        original_columns = [column.original for column in table.columns]

        # create insert parameters: two dimensional list
        params = [['record_' + str(i) for i in range(len(generated_columns))] for x in range(10)]

        # call batchInsert to insert all data in a single call
        jdbc.batchInsert(table.generatedName, generated_columns, params)

        # upload table back to public schema
        jdbc.uploadTable(table.generatedName, table.name, 'EXCEL_TABLE', original_columns)
        return 'DONE'
```


### What is `ownerId` parameter
An identity of the user who responsible for(caused) script execution.

# How To Write Script

## How To Read Input
We allow users to upload their `.csv` files as tables without any restriction. Therefore, to avoid potential conflicts and security issues we replace actual table name and its column names with generated unique ones. The mapping between original and generated names is stored in two tables: `tables` and `table_columns`.

Script writers should assume that script users don't know anything about _generated names_. Based on this, if your script expects table name or column name as an input parameter, then you need to convert it from `original` to `generated`. Example below shows how to do that.

### Example. 

#### Precondition:
Generic script accepts table name and column name, in order to extract some data and process it. Script receives following input string: `{"table":"sample", "column":"lookup_text"}`.

Table "**tables**" looks as following:

| id  |     generated_name      |        name         |
|-----|-------------------------|---------------------|
|1    | generated_1584473224765 |       sample        |

Table "**table_columns**" looks as following:

| id  |        generated        |  original   | table_id|
|-----|-------------------------|-------------|---------|
| 52  |generated_1584473224762  |lookup_id    | 1       |
| 53  |generated_1584473224763  |lookup_text  | 1       |

 
#### Solution:
**Step 1**. Get generated_name (real table name): 
```
input_table_name = input['table']
table_record = jdbc.query('SELECT * FROM tables WHERE name=\'' + input_table_name + '\'')[0]
generated_name = table_record['generated_name']
```
**Step 2**. Get generated_column_name (real column name):
```
id = table_record['id']
generated_lookup_text = \
            jdbc.query('SELECT * FROM table_columns WHERE table_id=' + id + ' AND original = \'lookup_text\'')[0][
                'generated']
```
**Step 3**. Select data from real table to process it:
```
input_column_name = input['column']
result = jdbc.query('SELECT * FROM ' + generated_name + ' WHERE ' + generated_lookup_text + ' = ' + input_column_name)
```

## How To Create New Tables
Taking into account the foregoing, all non temporary tables created by script **MUST** be mapped in: **tables** and **table_columns** tables.
On the other hand, temporary tables do not require this condition. Temporary tables should be understood as any table that is created during script execution time and deleted as soon as script has been executed.

Thus creating a non temporary table will be reduced to the following steps:
1. Create table with unique generated name and unique generated columns
2. Add a corresponding entry into **tables** table.
3. Add a corresponding entries into **table_columns** table.

[jdbc](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#more-about-jdbc-parameter) interface provides a function named [getNextUniqueName](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#getnextuniquename-method) which returns unique name (e.g: generated_1584473224761). This name **MUST** be used as a "generated" table name. Although there is no requirements to use [jdbc.getNextUniqueName()](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#getnextuniquename-method) for column names, it's recommended to use it.

**tables** and **table_columns** tables use `post_sequence` sequence table to generate ids, therefore all new entries in those tables **MUST** have ids generated by `post_sequence`, e.g: 
```
SELECT nextval('post_sequence');
```

It should be noted that **tables** table has two unique constraints:
1. By two fields: `name` and `word`
2. By field: `generated_name`

Using [jdbc.getNextUniqueName()](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#getnextuniquename-method) as a generated name should avoid problems with second constraint. However to avoid problems with the first one(constraint by two fields), script writers **MUST** take care of it by themselves. I see two ways of doing it:
1. enforce a rule which obliges script users to provide unique table output name, otherwise return an error code.
2. if the pair `name` and `word` violates unique constraint rule, add an unique prefix to name field using [jdbc.getNextUniqueName()](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#getnextuniquename-method)


Summarizing all let's have a look at an example below.

### Example.

#### Precondition:
We need to duplicate table provided by user for further processing. Script receives following input string: `{"table":"sample", "is_word":"true"}`.

Table "**tables**" looks as following:

| id  |     generated_name      |        name         |    word    | preprocessed |
|-----|-------------------------|---------------------|------------|--------------|
|1    | generated_1584473224765 |       sample        |      t     |       f      |

Table "**table_columns**" looks as following:

| id  |        generated        |  original   | table_id|
|-----|-------------------------|-------------|---------|
| 52  |generated_1584473224762  |lookup_id    | 1       |
| 53  |generated_1584473224763  |lookup_text  | 1       |

#### Solution:

**Step 1**. Get required info from `tables` record:
```
input_table_name = input['table']
is_word = input['is_word']

table_entry = jdbc.query('SELECT * FROM tables WHERE name=\'' + name + '\' AND word IS ' + is_word)[0]

table_id = table_entry['id']
generated_name = table_entry['generated_name']
preprocessed = table_entry['preprocessed']
if preprocessed == 'f':
    preprocessed = 'false'
else:
    preprocessed = 'true'
```

**Step 2**. Create table and duplicate content:
```
duplicated_generated_name = jdbc.getNextUniqueName()
duplicated_name = name + '_duplicated_' + jdbc.getNextUniqueName()
duplicated_id = jdbc.query('SELECT nextval(\'post_sequence\')')[0]['nextval']
jdbc.execute('CREATE TABLE ' + duplicated_generated_name + ' AS (SELECT * FROM ' + generated_name + ' )')
```
**Step 3**. Add an entry to **tables** table:
```
jdbc.execute(
                'INSERT INTO tables (id, name, generated_name, word, preprocessed) ' +
                'VALUES (' + duplicated_id + ',' +
                ' \'' + duplicated_name + '\',' +
                ' \'' + duplicated_generated_name + '\',' + is_word
                ', ' + preprocessed + ')')
```

**Step 4**. Add entries to **table_columns** table:
```
columns = jdbc.query('SELECT * FROM table_columns WHERE table_id=' + table_id)
for col in columns:
    sql = 'INSERT INTO table_columns(id, generated, original, table_id) VALUES((SELECT nextval(\'post_sequence\')), '
    sql += '\'' + col['generated'] + '\', \'' + col['original'] + '\', '
    sql += duplicated_id + ' )'
    jdbc.execute(sql)
```

After all tables: **tables** and **table_columns** should look like this:

**tables**

| id  |     generated_name      |        name         |    word    | preprocessed |
|-----|-------------------------|---------------------|------------|--------------|
|1    | generated_1584473224765 |       sample        |      t     |       f      |
|2    | generated_1584473373295 |sample_duplicated_generated_1584473367973|      t     |       f      |

**table_columns**
| id  |        generated        |  original   | table_id|
|-----|-------------------------|-------------|---------|
| 52  |generated_1584473224762  |lookup_id    | 1       |
| 53  |generated_1584473224763  |lookup_text  | 1       |
| 54  |generated_1584473284847  |lookup_id    | 2       |
| 55  |generated_1584473284845  |lookup_text  | 2       |


## Future modifications
There are two types of table in database: _system_ - without them back-end could not work properly and _uploaded_ - which are uploaded by users.

Providing an opportunity to script writers to modify system tables (and forcing them in some way) such as: **tables** and **table_columns**. We're exposed to risk of having undesired modifications.

Taking this into account in future we might want to extend [jdbc](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#more-about-jdbc-parameter) interface with new functions and on the other hand: [jdbc.execute](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#execute-method) and [jdbc.query](https://github.com/analysis24/zippydoc/wiki/Generic-Executor#query-method) might have additional restrictions on querying/modifying **system** tables.

We will keep this document updated.

# How To Upload

### Upload with REST API
```
curl -ki -X POST -H "Content-Type: application/json" --data '{"name":"xyz","sql":"xyz"}' https://zippydoc.org/api/admin/sql
```
where `name` is a unique name of the script and sql(should be renamed in future) is a python script.

For example we want to upload a `hello_world` script:
```
class Generic:
    def execute_generic(self, input, jdbc, info):
        return 'hello_world'
```
Then the following curl should be executed:

```
curl -ki -X POST -H "Content-Type: application/json" --data '{"name":"hello_world","sql":"class Generic:\n    def execute_generic(self, input, jdbc, info):\n        return '\''hello_world'\''"}' https://zippydoc.org/api/admin/sql
```

_Simplest way to escape single quote in curl is replace them with `'\''`. To convert above python script to JSON friendly string, I used [this](https://www.gillmeister-software.com/online-tools/text/remove-line-breaks.aspx) line breaks remover._


### Upload using github
Every push to https://github.com/zippydoc/basic on `master` branch will trigger zippydoc to search all python files presented in root directory and upload them to database. If you push `new_script.py` to master, then zippydoc will create a new entry in `scripts` table with following data:

- name = new_script
- python = content of the new_script.py file

If entry with name new_script already exists in `scripts` table, then it will be updated with new content.

Note: if you remove file from master branch it will be not removed from zippydoc database. In order to remove it from zippydoc you need to use REST API.

```
curl -X DELETE "https://zippydoc.org/api/admin/sql/{script_name}" -H "accept: */*"
```

# How To Execute
The above `hello_world` script could be executed with following curl:

```
curl -ki -X POST -H "Content-Type: application/json" --data '{}' https://zippydoc.org/api/admin/sql/execute/hello_world
```
A POST request to https://zippydoc.org/api/admin/sql/execute/{scipt_name} with any json object

# Example
Script bellow will trim all column values in provided tables:
```
class Generic:
    def execute_generic(self, input, jdbc, info):
        tables = input['tables']
        for tableName in tables:
            result = jdbc.query('SELECT * FROM ' + tableName + ' LIMIT 1')
            if result.size() == 0:
                continue
            query = 'UPDATE ' + tableName + ' SET '
            for columnName in result.get(0).keySet():
                if columnName == 'id':
                    continue
                query += columnName + '=LTRIM(RTRIM(' + columnName + ')), '
            jdbc.execute(query[:-2])
        return 'Done'
```

### Upload
```
curl -ki -X POST -H "Content-Type: application/json" --data '{"name":"example_script","sql":"class Generic:\n    def execute_generic(self, input, jdbc, info):\n        tables = input['\''tables'\'']\n        for tableName in tables:\n            result = jdbc.query('\''SELECT * FROM '\'' + tableName + '\'' LIMIT 1'\'')\n            if result.size() == 0:\n                continue\n            query = '\''UPDATE '\'' + tableName + '\'' SET '\''\n            for columnName in result.get(0).keySet():\n                if columnName == '\''id'\'':\n                    continue\n                query += columnName + '\''=LTRIM(RTRIM('\'' + columnName + '\'')), '\''\n            jdbc.execute(query[:-2])\n        return '\''Done'\''"}' https://zippydoc.org/api/admin/sql
```

### Execute
```
curl -ki -X POST -H "Content-Type: application/json" --data '{"tables":[]}' https://zippydoc.org/api/admin/sql/execute/example_script
```

Note. List all tables in `{"tables":[]}` for which you want to trim column values