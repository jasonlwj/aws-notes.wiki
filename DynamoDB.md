DynamoDB is a fully-managed serverless NoSQL DB service. 

## Data Structure
A database consists of *tables*, containing a set of *items*, which have *attributes*. Primary keys in DynamoDB have 2 types: *Partition* and *Composite*.

* A **Partition (Hash) Key** is a single unique attribute. It is hashed and the result determines its physical location in storage.
* A **Composite (Range) Key** is comprised of a Partition Key and a secondary *Sort (Range) Key*. Used in the event where not all partition keys may be unique.

DynamoDB supports both the document and key-value pair models. Supported data types are:
* HTML
* XML
* JSON

### Indexing
Upon creating a table the primary key must be specified (partition or composite). Primary keys must be unique; this will provide fast access to items when querying. To allow efficient access to data with attributes other than the primary key, secondary indexes can be used.

A *secondary index* is a data structure containing a subset of attributes from a table, along with an *alternate key* which differs from the primary key in the *base table*. When creating a secondary index, you specify which attributes to *project* to the index. There are 3 options:

* **KEYS_ONLY**: Only include the index's alternate key and the base table's primary key.
* **ALL**: Everything in the base table.
* **INCLUDE**: Manually choose which attributes to project.

DynamoDB supports 2 types of secondary indexes:

* **Global Secondary Index (GSI)**: Same partition key as the base table's with a different sort key. Limit of 5 per table. Must be provisioned during table creation.
* **Local Secondary Index (LSI)**: Different partition and sort keys compared to the base table. Limit of 20 per table. Can be provisioned any time. More expensive option.

## Read Consistency

DynamoDB supports eventually consistent and strongly consistent reads.
* **Eventually consistent** - Consistency across all copies of data is usually reached within a few seconds.
* **Strongly consistent** - Immediately reflects all successful write operations to the database.

## Access
Access to DynamoDB is controlled using IAM policies. Fine-grained access can be provisioned in the "Condition" parameter, e.g. for comparing with the partition key, use `dynamodb:LeadingKeys`. Can be used for providing access only to records where the partition key matches with a user id, for example.
