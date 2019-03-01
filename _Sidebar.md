## [Home](../wiki/Home)
* [Introduction](../wiki/Home/#introduction)
* [Business Use Case](../wiki/Home/#business-use-case)
* [Setup](../wiki/Home/#setup)
    * [Prerequisites](../wiki/Home/#prerequisites)
    * [Create AWS Application Services](../wiki/Home/#create-aws-application-services)
    * [Create Vault Connection](../wiki/Home/#create-vault-connection)
    * [Import Vault Packages](../wiki/Home/#import-vault-packages)
    * [Create Vault Queue](../wiki/Home/#create-vault-queue)
    * [Configure Public Key](../wiki/Home/#configure-public-key)

## Vault to External Example

* [Run the Project](../wiki/Run-the-Project)

### Part 1: New Loan Approval in Vault
1. [Vault to External Messages](../wiki/Vault-to-External-Messages)
    * [Step 1 - Create New Loan Approval](../wiki/Vault-to-External-Messages/#step-1---create-new-loan-approval)
    * [Step 2 - Requote Record Action](../wiki/Vault-to-External-Messages/#step-2---requote-from-aws-finance-record-action)
2. [External Spark Message Processing](../wiki/External-Spark-Message-Processing)
    * [Step 3 - Parse Incoming Vault Message](../wiki/External-Spark-Message-Processing/#step-3---parse-incoming-vault-message)
    * [Step 4 - Validation and AWS Queue](../wiki/External-Spark-Message-Processing/#step-4---validation-and-aws-queue)
    * [Step 5 - AWS Finance Logic](../wiki/External-Spark-Message-Processing/#step-5---aws-finance-logic)