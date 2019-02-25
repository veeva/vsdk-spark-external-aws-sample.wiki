In a Vault to External integration scenario, Vault Spark allows developers to use the Vault Java SDK to send from a vault to an external system that is able to receive messages for processing. The external system can then make calls back to Vault using the [REST API](https://developer.veevavault.com/docs/#rest-api) to retrieve additional information from Vault and make any subsequent data updates.

The Vault Java SDK `QueueService` and `Message` interfaces are used to implement this functionality.

For full details on the interfaces and methods used, please review the [Javadocs](https://repo.veevavault.com/).

## Integration Components

This integration is made up of the following components:

1.  [Create AWS Application Services](../home) in the external system that will process the messages from vault.
2.  [Create Connection](#create-connection) record in the source vault that links it to AWS.
3.  [Import vault packages](#import-vault-packages) to create necessary components and Spark Message Queues.

### Component Architecture

<img src="/uploads/8935db5b3abf93d52f54c6102ac3cb30/2019_02_25_15_40_27_Flow_Chart.png"  label="TriggerDataFlow" width="90%">



