DynamoDB is a fully-managed serverless NoSQL DB service. 

## Data Structure
A database consists of **tables**, containing a set of **items**, which have **attributes**. Primary keys in DynamoDB have 2 types: **Partition** and **Composite**.

* A **Partition Key** is a single unique attribute. It is hashed and the result determines its physical location in storage.
* A **Composite Key** is comprised of a Partition Key and a secondary Sort Key.

DynamoDB supports both the document and key-value pair models. Supported data types are:
* HTML
* XML
* JSON

## Read Consistency

DynamoDB supports eventually consistent and strongly consistent reads.
* **Eventually consistent** - Consistency across all copies of data is usually reached within a few seconds.
* **Strongly consistent** - Immediately reflects all successful write operations to the database.

## Access
Access to DynamoDB is controlled using IAM policies. Fine-grained access can be provisioned in the "Condition" parameter, e.g. for comparing with the partition key, use `dynamodb:LeadingKeys`. Can be used for providing access only to records where the partition key matches with a user id, for example.