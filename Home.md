Vault Spark is a message queue system that allows developers to use the Vault Java SDK to send and receive messages from durable queue. It can be used to allow for loosely coupled, asynchronous integration within a vault, between different vaults, or between a vault and an external system. This page describes the example use cases of the integration between a vault and an external 3rd party system along with sample code, that you can use with your vault to step through the code in the Vault Java SDK Debugger.

## **Introduction**

The **vsdk-spark-external-aws-sample** project contains an example of how to send a spark messages from a vault to external Amazon Web Services (AWS) SQS queue for processing. The project will step through:

* Creation of an sample 3rd party AWS Application 
    * Amazon Simple Queue Service (SQS) - store Spark messages in AWS for processing
    * Amazon API Gateway - point of entry from Vault to AWS
    * Amazon Lambda - verify, enqueue and process Spark messages
* Vault
    * External messaging - send a simple message from a source vault to AWS for processing

### Business Use Case

#### Loan Approval

A user needs to request a loan for an item, which is done within Vault with the creation of a Loan Approval record. Basic information about the loan request must be entered such as the name of the person requiring the loan, the item, the amount and the loan duration. Once saved a request is sent to an external Finance System outside within AWS for approval or rejection based on the specified loan criteria. The loan approval record within Vault is then updated with an approval decision, and if approved with details of the loan.

Subsequent loan approval requests can be made for the same item via a **Loan re-quote** record action.

<img src="/uploads/7aa61f869d382a36fb6bbc6c751a853e/2019_02_25_16_19_59_FlowChart.docx_Word.png"  label="loanapproval" width="70%">

### General Guidelines

## **Vault to External Setup**

### Prerequisites
1.  An AWS account. If you don't have one sign up for an account at [AWS Free Tier](https://aws.amazon.com/free/free-tier/).

There are three main steps to setup this project for use.
1.  [Create AWS Application Services](#create-aws-application-services) in the external system that will process the messages from vault.
2.  [Create Connection](#create-connection) record in the source vault that links it to AWS.
3.  [Import vault packages](#import-vault-packages) to create necessary components and Spark Message Queues.

The project contains a vault packages (VPK) in the "deploy-vpk" directory with the necessary Objects, Queues, and Vault Java SDK code. 

### **Create AWS Application Services**

#### Create AWS Role

TBD

#### Create SQS Queue **vsdk-spark-sample-external-queue**

TBD

#### Create API Gateway **vsdk-spark-sample-external-queue**

TBD

#### Retrieve Vault PEM file for signature verification

TBD

#### Create Lambda function **vsdkSparkSampleValidateAndEnqueueMessage**

TBD

#### Create Lambda function **vsdkSparkSampleProcessMessage**

TBD



### **Create Connection**

The *Connection* object is used to create records that define connections between different vaults or between a vault and an external system.

In this use case, we will create Vault to External records to link a *source* vault to an *external* system.

#### In vault

1.  Log in and navigate to **Admin > Business Admin > Connections** and click **Create**
2.  Choose the **Vault to External** connection type. Select **Continue**.
3.  Enter **AWS Queue Sample API Gateway** in the **Name** field. 
4.  Enter **vsdk_aws_queue_sample_api_gateway** in the **API Name** field. 
5.  Enter your API Gateway Invoke URL in the **URL** field. This will be the value you were asked to record when creating the AWS API Gateway earlier and will look something like `https://12abcdefg2.execute-api.eu-west-2.amazonaws.com/demo`. Important - make sure **/message** is not included at the end of the URL.
6.  Select **Save**.

The connection is now ready for use!

### **Import vault packages**

The VPKs need to be deployed to your vault prior to debugging these use cases. 

#### First, you need to download the project

1.  Clone or download the sample Maven project [vSDK Spark AWS External Sample project](https://github.com/veeva/vsdk-spark-external-aws-sample) from GitHub.
2.  Run through the [Getting Started](https://developer.veevavault.com/sdk/#Getting_Started) guide to set up your deployment environment.


#### Next, deploy the required code and components to your vault

1.  In the vault, log in and navigate to **Admin > Deployment > Inbound Packages** and click **Import**: 

    > Deploy Message Processor code:  Select the **\deploy-vpk\vault\vsdk-spark-external-aws-sample-code.vpk** file.

2.  From the **Actions** menu, select **Review & Deploy**. Vault displays a list of all components in the package.  
3.  Review the prompts to deploy the package. You will receive an email when the deployment is complete.
4.  Repeat steps 1-3 for the vault components:

    > Deploy vault components:  Select the **\deploy-vpk\vault\vsdk-spark-external-aws-sample-components\vsdk-spark-external-aws-sample-components.vpk** file.

Once the package has been deployed, you will want to review the configuration and understand the normal behavior so you can observe the effects of the sample trigger code.

Below is a rundown of the included components.

##### Objects

-   **Loan approval** (vsdk_loan_approval__c)

##### Queues

-   **AWS Sample Queue** (vsdk_aws_queue_sample__c)

##### VAULT JAVA SDK - Records Triggers

-   **com.veeva.vault.custom.triggers.vSdkSparkExternalAwsSampleTrigger - AFTER INSERT** (vSdkAwsQueueSampleTrigger.java)

##### VAULT JAVA SDK - Records Actions

-   **Loan re-quote** (vSdkSparkExternalAwsSampleAction.java)

