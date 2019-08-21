# Key Management Service (KMS)
AWS KMS provides management of encryption keys for use with other AWS services (e.g. EBS, S3, RDS, etc.).

## Concepts
### Customer Master Keys (CMKs)
The primary resource of AWS KMS is the *Customer Master Key* which is used to generate, encrypt and decrypt the data keys (aka. envelope key) used for data encryption in other integrated AWS services (S3, EBS, etc.). CMKs cannot be exported outside of the KMS service. They are generated based on the key metadata attributes:

* Alias
* Creation date
* Description
* Key state
* Key material (either customer-provided or AWS-provided)

When setting up a CMK, alongside key metadata, access must be defined as well for:

* **Key Administrative Permissions**: IAM entities that can administer this key through the KMS API.
* **Key Usage Permissions**:  IAM entities that can use this key to encrypt/decrypt data when using AWS services integrated with KMS.

## API Reference
* `aws kms encrypt`
* `aws kms decrypt`
* `aws kms re-encrypt`
* `aws kms enable-key-rotation`