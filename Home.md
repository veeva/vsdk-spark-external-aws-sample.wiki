
Vault Spark is a message queue system that allows developers to use the Vault Java SDK to send and receive messages from durable queue. It can be used to allow for loosely coupled, asynchronous integration within a vault, between different vaults, or between a vault and an external system. This page describes the example use cases of the integration between a vault and an external 3rd party system along with sample code, that you can use with your vault to step through the code in the Vault Java SDK Debugger.

## **Introduction**

The **vsdk-spark-external-aws-sample** project contains an example of how to send a spark messages from a vault to external Amazon Web Services (AWS) SQS queue for processing. The project will step through:

* Creation of an sample 3rd party AWS Application 
    * Amazon Simple Queue Service (SQS) - store Spark messages in AWS for processing
    * Amazon API Gateway - point of entry from Vault to AWS
    * Amazon Lambda - verify, enqueue and process Spark messages
* Vault
    * External messaging - send a simple message from a source vault to AWS for processing

### General Guidelines

## **Vault to External Setup**

Prerequisites
1.  An AWS account. If you don't have one sign up for an account at [AWS Free Tier](https://aws.amazon.com/free/free-tier/).

There are three main steps to setup this project for use.
1.  Create AWS Application Services in the external system that will process the messages from vault.
2.  Create *Connection* record in the source vault that links it to AWS.
4.  Import the vault packages to create necessary components and Spark Message Queues.

The project contains a vault packages (VPK) in the "deploy-vpk" directory with the necessary Objects, Queues, and Vault Java SDK code. 

### **AWS Application Services Setup**

##### SQS Queue - **vsdk-spark-sample-external-queue**
    


### **Vault to Vault Connection Setup**

The *Connection* object is used to create records that define connections between different vaults or between a vault and an external system.

In this use case, we will create Vault to External records to link a *source* vault to an *external* system.

#### First, in vault

1.  Log in and navigate to **Admin > Business Admin > Connections** and click **Create**
2.  Choose the **Vault to Vault** connection type. Select **Continue**.
3.  Enter **vSDK V2V Connection** in the **Name** field. 
4.  Enter **vsdk_v2v_connection** in the **API Name** field. 
5.  Enter your target vault's ID in the **Remote Vault Id** field. 
6.  Select your vault owner as the **Authorized Connection User**.
7.  Select **Save**.

    <img src="uploads/d037cc1d54ae20cb7c65220d65bd5ff1/image.png"  label="workflowstep1" width="75%">

8. From the **Actions** menu of the new connection record, select **Download Connection File**

    *  This connection file is uploaded into the target vault to authorize a connection back to the source vault.
    ![image](uploads/1aa751d2c121e275ffc55eb3742a84d9/image.png)


#### Next, in the target vault

1.  Log in and navigate to **Admin > Business Admin > Connections** and click **Create**
2.  Choose the **Vault to Vault** connection type. Select **Continue**.
3.  Enter **vSDK V2V Connection** in the **Name** field. 
4.  Enter **vsdk_v2v_connection** in the **API Name** field. 
5.  Select your vault owner as the **Authorized Connection User**.
6.  Select **Save**.
7. From the **Actions** menu of the new connection record, select **Connect from File**

    ![image](uploads/671e8c5a91f7da8f3e586c9edc10030d/image.png)
8. At the prompt, select **Choose** and locate the connection file you downloaded from your source vault.
9. Select **Continue**.

After a successful upload of the connection file, the connections in both vaults should have a Lifecycle State of "Active" and the "Remote Vault Details" section should be populated.

The connection between vaults is now validated and ready for use!


### **Vault to Vault Package Import**

The VPKs need to be deployed to your vault prior to debugging these use cases. 

#### First, you need to download the project

1.  Clone or download the sample Maven project [vSDK Spark Sample project](https://github.com/veeva/vsdk-spark-sample) from GitHub.
2.  Run through the [Getting Started](https://developer.veevavault.com/sdk/#Getting_Started) guide to set up your deployment environment.


#### Next, deploy the required code and components to your target vault

1.  In the **target** vault, log in and navigate to **Admin > Deployment > Inbound Packages** and click **Import**: 

    > Deploy Message Processor code:  Select the **\VaultToVault\deploy-vpk\target-vault\vsdk-v2v-target-code\vsdk-spark-sample-code.vpk** file.

2.  From the **Actions** menu, select **Review & Deploy**. Vault displays a list of all components in the package.  
3.  Review the prompts to deploy the package. You will receive an email when the deployment is complete.
4.  Repeat steps 1-3 for the vault components:

    > Deploy vault components:  Select the **\VaultToVault\deploy-vpk\target-vault\vsdk-v2v-target-components\vsdk-v2v-target-components.vpk** file.


#### Lastly, deploy the required components to your source vault

1.  In the **source** vault, log in and navigate to **Admin > Deployment > Inbound Packages** and click **Import**: 

    > Deploy vault components:  Select the **\VaultToVault\deploy-vpk\source-vault\vsdk-v2v-source-components\vsdk-v2v-source-components.vpk** file.

2.  From the **Actions** menu, select **Review & Deploy**. Vault displays a list of all components in the package.  
3.  Review the prompts to deploy the package. You will receive an email when the deployment is complete.

Once the package has been deployed, you will want to review the configuration and understand the normal behavior so you can observe the effects of the sample trigger code.

Below is a rundown of the included components.

##### Objects

-   **vSDK AWS Hire Purchase Quote** (vsdk_aws_hire_purchase_quote__c)

##### VAULT JAVA SDK - Records Triggers

-   **com.veeva.vault.custom.triggers.vSdkAwsQueueSampleTrigger - FOR UPDATE** (vSdkAwsQueueSampleTrigger.java)

##### VAULT JAVA SDK - Records Actions

-   **Requote from AWS Finance** (vSdkAwsQueueSampleAction.java)

---

### Run the Project

To see the project in action, configure the  [debugger](https://developer.veevavault.com/sdk/#Debug_Setup) and set breakpoints or  [deploy](https://developer.veevavault.com/sdk/#Deploy) the code to your vault.

Once the project is in debug or deployed to vault:

1.  Navigate to your  **Admin -> Business Admin -> vSDK AWS Hire Purchase Quote** tab in your vault and  **Create** a new record:       
2.  Enter values in the following fields:
    *  **Forename** e.g. John 
    *  **Surname** e.g. Smith 
    *  **Item** e.g. Bicycle
    *  **Social Security Number** e.g. 123456789
    *  **Loan Amount** e.g. 2000
    *  **Loan Period (Months)** e.g. 36
3.  Click  **Save**.
4.  While vault attempts to save the new record, the trigger example **com.veeva.vault.custom.triggers.vSdkAwsQueueSampleTrigger** discussed in this wiki will execute.
