In a Vault to External integration scenario, Vault Spark allows developers to use the Vault Java SDK to send from a vault to an external system that is able to receive messages. The external system can then make calls back to Vault using the [REST API](https://developer.veevavault.com/docs/#rest-api).

The Vault Java SDK `QueueService` and `Message` interfaces are used to implement this functionality.

For full details on the interfaces and methods used, please review the [Javadocs](https://repo.veevavault.com/).

## Code Logic

### Integration Components

<img src="/uploads/bdce35dd34fcaf80047e17219fc296ed/2019_02_25_15_40_27_Flow_Chart.png"  label="TriggerDataFlow" width="90%">

### Step 1

When new records are added to the object `vSDK AWS Hire Purchase Quote`, the [vSdkAwsQueueSampleTrigger](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/vSdkAwsQueueSampleTrigger.java) trigger demonstrates a Vault to External messaging queue. It parses through new inserts to create a `Message` object with details from the record. It also adds the current users `Vault Session Id` to the `Message` which can be used by the external system to make calls back to Vault via the REST API. This `Message` is then added to an outbound vault queue via the `QueueService`.

#### Parsing the Incoming Data

First, we need to prepare the Spark Messages based on the incoming data. In our example, we only handle inserts for _vSDK AWS Hire Purchase Quote_ records. This is indicated in the `@RecordTriggerInfo` command where the `object` and `events` are specified.

Since the Spark Messages are meant to be lightweight - each message item can only be a length 100 and you can only have 500 items per message - we have to extract the record `ID` from the insert and limit each message. The IDs are added to a Map in batches of 500 and then passed to the `moveMessagesToQueue` method. 

Processing the records in batches makes the code far more efficient, and reduces the number of API connections back to Vault from external system and should therefore be coded for wherever possible.

This method contains logic to process the IDs into the queue: 

```java 
@RecordTriggerInfo(object = "vsdk_aws_hire_purchase_quote__c", events = {RecordEvent.AFTER_INSERT})
public class vSdkAwsQueueSampleTrigger implements RecordTrigger {

    public void execute(RecordTriggerContext recordTriggerContext) {
        ...
        String event = "trigger '" + recordTriggerContext.getRecordEvent().toString() + "'";
        List vaultIds = VaultCollections.newList();
        for (RecordChange triggerRecord : recordTriggerContext.getRecordChanges()) {

            if (vaultIds.size() < 500) {
                vaultIds.add(triggerRecord.getNew().getValue("id", ValueType.STRING));
            } else {
                moveMessagesToQueue( "vsdk_aws_queue_sample__c",
                        "vsdk_aws_queue_sample_api_gateway",
                        "vsdk_aws_hire_purchase_quote__c",
                        event,
                        vaultIds);
                vaultIds.clear();
            }
        }

        if (vaultIds.size() > 0){
            moveMessagesToQueue( "vsdk_aws_queue_sample__c",
                    "vsdk_aws_queue_sample_api_gateway",
                    "vsdk_aws_hire_purchase_quote__c",
                    event,
                    vaultIds);
        }
    }
    ...

}
```
We can now start creating the `Message`.

TBD - Add a sample Message Here
