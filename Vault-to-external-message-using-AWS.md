In a Vault to External integration scenario, Vault Spark allows developers to use the Vault Java SDK to send from a vault to an external system that is able to receive messages. The external system can then make calls back to Vault using the [REST API](https://developer.veevavault.com/docs/#rest-api).

The Vault Java SDK `QueueService` and `Message` interfaces are used to implement this functionality.

For full details on the interfaces and methods used, please review the [Javadocs](https://repo.veevavault.com/).

## Code Logic

### Integration Components

<img src="/uploads/0010affb6b1e56981281c61504f82de4/AwsSampleTriggerFlow.png"  label="TriggerDataFlow" width="90%">

### Step 1

The [vSdkAwsQueueSampleTrigger](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/vSdkAwsQueueSampleTrigger.java) trigger demonstrates a Vault to External messaging queue. It parses through new insertsto create a `Message` object with details from the record. It also adds the current users `Vault Session Id` to the `Message` which can be used by the external system to make calls back to Vault via the REST API. This `Message` is then added to an outbound vault queue via the `QueueService`.