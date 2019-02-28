In a Vault to External integration scenario, Vault Spark messaging allows developers to use the Vault Java SDK to send messages from a vault to an external system's inbound queue for processing. 

The Vault Java SDK `QueueService` and `Message` interfaces are used to implement the sending of messages from within vault.

For full details on the interfaces and methods used, please review the [Javadocs](https://repo.veevavault.com/).

The external system will then receive the messages via a gateway from where it must first validate the message has definitely come from Vault, before adding it to it's own inbound message processing queue. 

During message processing the external system can then make calls back to Vault using the [REST API](https://developer.veevavault.com/docs/#rest-api) to retrieve additional information from Vault and make any subsequent data updates.

## Code Logic

### Integration Components

<img src="/uploads/7b30914c305dfb06b9e80d55156b7413/2019_02_25_19_14_45_FlowChart.docx_Word.png"  label="TriggerDataFlow" width="90%">

### Step 1

When new records are added to the object `Loan approval`, the [vSdkSparkExternalAwsSampleTrigger](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/triggers/vSdkSparkExternalAwsSampleTrigger.java) trigger demonstrates a Vault to External messaging queue. It parses through new inserts to create a `Message` object with details from the record. It also adds the current users `Vault Session Id` to the `Message` which can be used by the external system to make calls back to Vault via the REST API. This `Message` is then added to an outbound vault queue via the `QueueService`.

#### Parsing the Incoming Data

First, we need to prepare the Spark Messages based on the incoming data. In our example, we only handle inserts for _Loan Approval_ records. This is indicated in the `@RecordTriggerInfo` command where the `object` and `events` are specified.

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

##### Spark Messages, Session ID and the Outbound Queue

Once in the `moveMessagesToQueue` method, the Spark Message is constructed and put into the queue. 

The Queue, Connection and Object parameters passed into the method dictate where Spark Messages will be delivered to. The outbound `vsdk_aws_queue_sample__c` queue is configured to use the `vsdk_aws_queue_sample_api_gateway` connection that is connected to your external AWS finance application.

When a `Message` are added to the `vsdk_aws_queue_sample__c`, they will be forwarded to the queue connections that are defined on the queue; therefore, the messages will be delivered to the AWS systems inbound SQS queue for processing.

The below code shows how to initialize a `Message` and `QueueService` object against the `vsdk_aws_queue_sample__c` outbound queue. The attributes `object`, `event` and `sessionId` are used when processing the message in AWS. 

`sessionId` is a special attribute which represents the current users **Vault Session**, which can be used to make REST API calls back to the Vault from within the target application. This is called using the method `.setAttributeWithToken`. All other attribute are set using the method `.setAttribute`. Up to 10 attributes can be set within a Spark Message.

```java 
    // Move to the Spark Queue AFTER the record has successfully been inserted.
    public void moveMessagesToQueue(String queueName, String connectionName, String objectName, String recordEvent, List vaultIds) {

        QueueService queueService = ServiceLocator.locate(QueueService.class);
        LogService logService = ServiceLocator.locate(LogService.class);
        RecordService recordService = ServiceLocator.locate(RecordService.class);
        List<Record> recordList = VaultCollections.newList();
        Message message = queueService.newMessage(queueName)
                .setAttribute("object", objectName)
                .setAttribute("event", recordEvent)
                .setAttributeWithToken("sessionId", "${Session.SessionId}")
                .setMessageItems(vaultIds)
                .appendPath(connectionName, "/message");
        PutMessageResponse response = queueService.putMessage(message);
        ...
    }

```

After the message is added to the outbound queue `vsdk_aws_queue_sample__c`, the sample code checks to see if it was successful or not.

*  On failure, the code will update the incoming record with an `approval_status__c` value of `send_for_approval_failed__c`.
*  On success, the code will and update the record with an `approval_status__c` value of `pending_loan_approval__c`.

Should a subsequent error occurs when saving the record change, an 'OPERATION_NOT_ALLOWED' error will be raise to the user through the Vault UI.

```java 
        ...

        //Check that the message queue successfully processed the message.
        //If it's successful, change the `approval_status__c` flag to 'pending_loan_approval__c'.
        //If there is an error, change the `approval_status__c` flag to 'send_for_approval_failed__c'.
        if (response.getError() != null) {
            logService.info("ERROR Queuing Failed: " + response.getError().getMessage());

            for (Object vaultId : vaultIds) {
                Record recordUpdate = recordService.newRecordWithId(objectName, vaultId.toString());
                recordUpdate.setValue("approval_status__c", VaultCollections.asList("send_for_approval_failed__c"));
                recordList.add(recordUpdate);
            }
        }
        else {
            for (Object vaultId : vaultIds) {
                Record recordUpdate = recordService.newRecordWithId(objectName, vaultId.toString());
                recordUpdate.setValue("approval_status__c", VaultCollections.asList("pending_loan_approval__c"));
                recordList.add(recordUpdate);
            }
        }

        //If a subsequent error occurs save the record change, raise an 'OPERATION_NOT_ALLOWED'
        //error through the Vault UI.
        if (recordList.size() > 0) {
            recordService.batchSaveRecords(recordList)
                .onErrors(batchOperationErrors -> {

                    //Iterate over the caught errors.
                    //The BatchOperation.onErrors() returns a list of BatchOperationErrors.
                    //The list can then be traversed to retrieve a single BatchOperationError and
                    //then extract an **ErrorResult** with BatchOperationError.getError().
                    batchOperationErrors.stream().findFirst().ifPresent(error -> {
                        String errMsg = error.getError().getMessage();
                        int errPosition = error.getInputPosition();
                        String name = recordList.get(errPosition).getValue("name__v", ValueType.STRING) + " " +
                                      recordList.get(errPosition).getValue("surname__c", ValueType.STRING);
                        throw new RollbackException("OPERATION_NOT_ALLOWED", "Unable to create '" +
                                recordList.get(errPosition).getObjectName() + "' record: '" +
                                name + "' because of '" + errMsg + "'.");
                    });
                })
                .execute();
        }

        ...

```

The Spark Message is now on route from the vault's outbound queue to the external AWS systems inbound SQS queue, via the AWS API Gateway as described in [step 3](#step-3).

### Step 2

When the record action is called for an existing `Loan approval` object records, the [vSdkSparkExternalAwsSampleAction](../blob/release/javasdk/src/main/java/com/veeva/vault/custom/actions/vSdkSparkExternalAwsSampleAction.java) action demonstrates a Vault to External messaging queue, as an alternative to the vSdkSparkExternalAwsSampleTrigger trigger demonstrated in [Step 1](#step-1). It parses through record action calls to create a `Message` object with details from the record. 

It also adds the current users `Vault Session Id` to the `Message` which can be used by the external system to make calls back to Vault via the REST API. This `Message` is then added to an outbound vault queue via the `QueueService`.

#### Parsing the Incoming Data

First, we need to prepare the Spark Messages based on the incoming data. In our example, we only handle the record action `Loan re-quote` for _Loan Approval_ records. This is indicated in the `@RecordActionInfo` command where the `object` and `label` are specified.

As with the trigger example we only extract the ID to ensure the message is lightweight - each message item can only be a length 100 and you can only have 500 items per message - we have to extract the record `ID` from the insert and limit each message. The IDs are added to a Map in batches of 500 for efficiency and then passed to the `moveMessagesToQueue` method. 

This method contains logic to process the IDs into the queue: 

```java 
@RecordActionInfo(label="Loan re-quote", object="vsdk_loan_approval__c")
public class vSdkSparkExternalAwsSampleAction implements RecordAction {
    // This action is available for configuration in Vault Admin.
    public boolean isExecutable(RecordActionContext context) {
        return true;
    }
    public void execute(RecordActionContext recordActionContext) {

        LogService logService = ServiceLocator.locate(LogService.class);

        List vaultIds = VaultCollections.newList();
        String event = "Loan re-quote";

        for (Record actionRecord : recordActionContext.getRecords()) {

            if (vaultIds.size() < 500) {
                vaultIds.add(actionRecord.getValue("id", ValueType.STRING));
            } else {
                moveMessagesToQueue( "vsdk_aws_queue_sample__c",
                        "vsdk_aws_queue_sample_api_gateway",
                        "vsdk_loan_approval__c",
                        event,
                        vaultIds);
                vaultIds.clear();
            }
        }

        if (vaultIds.size() > 0){
            moveMessagesToQueue( "vsdk_aws_queue_sample__c",
                    "vsdk_aws_queue_sample_api_gateway",
                    "vsdk_loan_approval__c",
                    event,
                    vaultIds);
        }

    }
    ...

}
```

Once in the `moveMessagesToQueue` method, the Spark Message is constructed and put into Vault's outbound queue ready for sending to the external AWS systems inbound SQS queue, in exactly the same way as with the [record trigger example](#spark-messages-session-id-and-the-outbound-queue) in step 1.

### Step 3

Messages sent from vault are passed using a POST to the API Gateway **vsdk-spark-sample-external-queue** using the URL gateway specified in the **vsdk_aws_queue_sample_api_gateway** connection.

As this is a public endpoint it is necessary to secure it to ensure the incoming request is authorized and has come from Vault. Standard authorization within AWS API Gateways is done within the Request method, however in the case of verifying Spark messages this isn't possible. Spark messages are signed for verification using both the header and body contents for added security whereas request methods can only set up to authorize messages using header values. 

As a result, in this AWS example message verification is carried out when processing the incoming messages **integration request** instead. In AWS messages integration requests only contain the message body as standard. As a result it's necessary to explicitly change the pass-through behaviour of the AWS integration to add a mapping template which passes both the body and the header values.

The following code shows the application/json mapping template used to do this:

```
{
    "body" : $input.json('$'),
    "headers": {
        #foreach($param in $input.params().header.keySet())
        "$param": "$util.escapeJavaScript($input.params().header.get($param))"
        #if($foreach.hasNext),#end
        #end
    }
}
```

Once transformed by the mapping template the spark message will be formatted as follows:

```
{
    "body": {
        "vault_host_name": "sample-spark-vault.vaultdev.com",
        "vault_name": "Java SDK Spark",
        "queue_name": "vsdk_aws_queue_sample__c",
        "enter_queue_timestamp": "2019-02-28T13:38:44Z",
        "send_attempt": 1,
        "message_id": "9a751eb1-e9b5-47f5-9ff4-59e7dfe1fdd7",
        "send_message_timestamp": "2019-02-28T13:38:46.610Z",
        "message": {
            "attributes": {
                "sessionId": "D473B3865C4C56E419ADCA0BD29911310695B...80",
                "event": "Loan re-quote",
                "object": "vsdk_loan_approval__c"
            },
            "items": [
                "V1R000000000202"
            ]
        }
    },
    "headers": {
        "Accept": "text/html, image/gif, image/jpeg, *; q=.2, */*; q=.2",
        "Cache-Control": "no-cache",
        "Content-Type": "application/json; charset=UTF-8",
        "Host": "12abcdefg2.execute-api.eu-west-2.amazonaws.com",
        "Pragma": "no-cache",
        "User-Agent": "Veeva Vault Spark Message Agent",
        "X-Amzn-Trace-Id": "Root=1-5c77e466-0e47566e958d0534f9df5778",
        "X-Forwarded-For": "34.567.890.12",
        "X-Forwarded-Port": "443",
        "X-Forwarded-Proto": "https",
        "X-VaultAPI-Signature": "N395jSlIqfY4A5h/w+PYDz1hn/LGC81qyRV...==",
        "X-VaultAPISignature-CertificateId": "00001",
        "X-VaultAPISignature-ExecutionId": "a397bede-45cb-4dbf-a7d9-49ad283a3fa8",
        "X-VaultAPISignature-RequestDateTime": "2019-02-28T13:38:46.613Z",
        "X-VaultAPISignature-RequestId": "9a751eb1-e9b5-47f5-9ff4-59e7dfe1fdd7",
        "X-VaultAPISignature-RequestNotAfter": "2019-02-28T13:43:46.613Z",
        "X-VaultAPISignature-RequestNotBefore": "2019-02-28T13:37:46.613Z",
        "X-VaultAPISignature-RequestType": "spark_message",
        "X-VaultAPISignature-URL": "https://12abcdefg2.execute-api.eu-west-2.amazonaws.com/demo/message",
        "X-VaultAPISignature-VaultId": "12345"
    }
}
```

The lambda function `vsdkSparkSampleValidateAndEnqueueMessage` is then automatically run to both validate the mapped message and to en-queue it ready for processing.

### Step 4

The lambda function **vsdkSparkSampleValidateAndEnqueueMessage** performs a number of different tasks. In AWS it's possible to code in any one of a number of different programming languages depending on your personal preference. The step is done using **node.js 8.10** since when used within lambda it has a built in `crypto` library, which means the code can easily be viewed and edited in-line within the `Lambda console`.

##### Retrieve environment variables

The function starts retrieve the environment variables, which in this  `queueURL` this stores the URL of the SQS inbound messaging queue that the message will be queued on once it has been validated. It then calls the main `exports.handler` method to start the processing.

```javascript
...
//
// Retrieve Environment variables
//
const queueURL = process.env.VAULT_SAMPLE_SQS_QUEUE_URL; // e.g. 'https://sqs.us-east-2.amazonaws.com/1234567891011/vsdk-spark-sample-external-queue'

//
// Main Handler Method
//
exports.handler = async function(event, context, callback) {
  try {
...
```

##### Retrieve Spark Message

The first processing step is to retrieve the spark messages header and body send through the API gateway for use within the lambda method.

```javascript
... 
    let headers = event.headers;
    let body = event.body;
...
```

##### Check Public Key exists locally to validate request against

Its then necessary to check the public key (PEM) file, associated with the signing of the Spark message exists locally. 

Within the AWS lambda function example **vsdkSparkSampleValidateAndEnqueueMessage**, public keys are placed in the folder **PublicKeys**, with **.pem** file extensions, for example:

<img src="/uploads/0595ab76736fc4b92d7609f20cf2e510/2019_02_28_18_10_31_Lambda_Management_Console.png"  label="TriggerDataFlow" width="70%">

The code retrieves certificate id of the public key from the Spark messages that is contained in the header record `X-VaultAPISignature-CertificateId`. 

The javascript file `keymanager.js` contains functionality to manage then calls the method `pemFileExists` which returns a status of success or failure. On failure an error is returned and no further processing is done, otherwise the code proceeds with the validation of the message.

```javascript
...
    let certificateId = headers["X-VaultAPISignature-CertificateId"];
    let pubKeyExists = await keymanager.pemFileExists(certificateId);
    if(pubKeyExists == false) {
      let response = {
      "statusCode": "403",
      "headers": {
          "Content-Type": "application/json"
      },
      "body": "Invalid Key"
    };
    callback(null,response);
    }
...
```
The `pemFileExists` method checks to see if the Public Key exists locally which in most cases it does. If it doesn't it pulls details of the key from the Vault via the Rest API. To get the vault key using the Rest API a `sessionId` is retrieved using `getSessionId` passing in `vaultHostname`, `vaultIntegrationUser` and `vaultIntegrationPassword` which are derived from the corresponding environt variable values. `getPublicKey` then retrieves the public key file contents and writes details to the **Cloudwatch logs**, so the Public key can be created manually.

Ideally the code would create the missing **.pem** file automatically, however in lambda this isn't currently possible as files cannot be written from within code.

```javascript
    pemFileExists: async function(certificateId) {
        let fs = require("fs");
        if(!fs.existsSync(__dirname + '/PublicKeys/' + certificateId + '.pem')) {
            console.log("PEM file not found");
            
            let sessionId = await getSessionId(vaultHostname, vaultIntegrationUser, vaultIntegrationPassword);
            if(sessionId) {
                let publicKey = await getPublicKey(sessionId,certificateId,vaultHostname);
                
                // Write details of the PEM file to be created to the Cloudwatch logs
                console.log("Certificate to be added to '/PublicKeys/" + certificateId + ".pem':");
                console.log(publicKey);
            }
            return false;
        } else {
            return true; 
        }
    }
```

###### Retrieve session id via REST API

Retrieving the session id is done in the method `getSessionId`, which constructs a POST request for the API endpoint `/api/auth` and sends the request using `makePostRequest`, from which the session is obtained and returned from `response["sessionId"]`.

```javascript
var getSessionId = async function(hostname, username, password) {
    
    // Build the post string from an object
    var postdata = querystring.stringify({
      'username': username,
      'password': password
    });

    var options = { method: 'POST',
      host: hostname,
      path: '/api/auth',
      headers: {
          'Content-Type': 'application/x-www-form-urlencoded',
          'Content-Length': Buffer.byteLength(postdata)
      }
    };
    
    let response = await makePostRequest(options, postdata);
    var responseStatus = response["responseStatus"];
    if (responseStatus == 'SUCCESS') {
        return response["sessionId"];
    } else {
        // Enter error handling based on your method used in AWS
        console.log("Error obtaining Session Id for user '" + username + "' in order to retrieve PEM file for configuring verification");
        return '';
    }

}
```

`makePostRequest` posts the `https.request` before using a `promise` to wait for a response and then return the data.

```javascript
var makePostRequest = function(options, postdata) {
    return new Promise((resolve, reject) => {
        const req = https.request(options, (res) => {
            const chunks = [];
            var returnData = "";    
            res.on("data", function (d) {
                returnData += d;
            });
            res.on('end', () => {
                resolve(JSON.parse(returnData));
            });
        });
    
        req.on('error', (e) => {
            reject(e.message);
        });

        // Send the request
        if(postdata) {
            req.write(postdata);
        } else {
            req.write('');
        }
        req.end();
    });
}
```
###### Retrieve public key via REST API

Retrieving the key is done in the method `getPublicKey`, which constructs a GET request for the API endpoint `/api/v18.3/services/certificate/'+certId` and sends the request using `makeGetRequest`. The key is return within the API calls response body.

```javascript
var getPublicKey = async function(sessionId,certId,hostname) {
    
    let certPath = '/api/v18.3/services/certificate/'+certId;
    console.log("certPath: " + certPath);

    var options = { method: 'GET',
      host: hostname,
      path: certPath,
      headers: {
          'authorization': sessionId
      }
    };
    
    let response = await makeGetRequest(options, '');
    return response;
}
```

##### Validate Spark Message

```javascript

```
TBD

##### Send Message to the SQS inbound queue

```javascript

```
TBD - HERE

In order to process the message only the body is required. Therefore only this part of the message is sent to the SQS queue.

##### Return a response Message

On completion of the lambda function an appropriate message is returned. For `Success` a `200` status code is used. Where the message isn't validated a `Forbidden 403` status code is used

```javascript
    ...
    let response = {
      "statusCode": isValidMessageProm ? "200" : "403",
      "headers": {
          "Content-Type": "application/json"
      },
      "body": isValidMessageProm ? "Success" : "Forbidden"
    };
    callback(null,response);
    ...
```
The validation and en-queuing of the message into the SQS inbound queue is now complete.

### Step 5

TBD


