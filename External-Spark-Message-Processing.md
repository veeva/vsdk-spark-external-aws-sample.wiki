The external system will then receive the messages via a gateway from where it must first validate the message has definitely come from Vault, before adding it to it's own inbound message processing queue. 

During message processing the external system can then make calls back to Vault using the [REST API](https://developer.veevavault.com/docs/#rest-api) to retrieve additional information from Vault and make any subsequent data updates.

## Code Logic

### Integration Components

<img src="uploads/7b30914c305dfb06b9e80d55156b7413/2019_02_25_19_14_45_FlowChart.docx_Word.png"  label="TriggerDataFlow" width="90%">

### Step 3 - Parse Incoming Vault Message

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

### Step 4 - Validation and Queue in AWS

The lambda function **vsdkSparkSampleValidateAndEnqueueMessage** performs a number of different tasks. In AWS it's possible to code in any one of a number of different programming languages depending on your personal preference. In this sample this step is done using **node.js 8.10** since when used within lambda it has a built in `crypto` library, which means the code can easily be viewed and edited in-line within the **Lambda console**.

##### Retrieve environment variables

The function starts retrieve the environment variables, which in this `queueURL` this stores the URL of the SQS inbound messaging queue that the message will be queued on once it has been validated. It then calls the main `exports.handler` method to start the processing.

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

<img src="uploads/0595ab76736fc4b92d7609f20cf2e510/2019_02_28_18_10_31_Lambda_Management_Console.png"  label="TriggerDataFlow" width="70%">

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

The validation is done in **node.js 3.10** using the `crypto` library by calling the `validate` method, which requires the `` and `` values from the message transformed in the previous step.

```javascript
...
const crypto = require('crypto');
    ...
    let isValidMessageProm = validate(headers,body);
    ...
```

Validation is done in three steps, each of which is called from within the `validate` method.

First or all it's necessary to create a string to sign from the header and body values, using exactly the same rules as within Vault when signing the message. This is done within the `prepareDataToSign` method. 

```javascript
function validate(headers,body)
...
{
  // 1.  Prepare string-to-sign format to mimic the way it is
  //     done in Vault
  let stringToSign = prepareDataToSign(headers,body);
  ...
```
The rules for creating the string format are:
1.  All `X-VaultAPISignature-*` headers in the request must be in the following format: 
    `Lowercase(<HeaderName1>)+":"+Trim(<value>)+"\n"`
    * Each header name-value pair must be separated by the newline character (`\n`)
    * Header names must be in lower case
    * Header name-value pairs must not contain any spaces
    * Header names must be sorted alphabetically
2.  The json object in the HTTP body of the request must be raw text

```javascript
function prepareDataToSign(headers, body)
...
{
  // The string-to-sign shall contain the following data:
  // - All “X-VaultAPISignature-***” headers in the request in the following format:
  //   Lowercase(<HeaderName1>)+":"+Trim(<value>)+"\n"
  //   Lowercase(<HeaderName2>)+":"+Trim(<value>)+"\n"
  //   Where: 
  //    - Each header name is in lowercase
  //    - Each header name and value pairs are separated by the newline character ("\n")
  //    - Each value must not contain any spaces
  //    - All the header names are sorted alphabetically
  // - The raw text of the message json object in the HTTP body must be appended to the 
  //   header values
  
  let headersArray = [];
  Object.keys(headers).filter(propertyName => {
    return propertyName.indexOf("X-VaultAPISignature-") === 0;})
    .sort().forEach(key => {
    headersArray.push(key.toLowerCase()+":"+headers[key].trim()+"\n");
  });
  let stringToSign = headersArray.join("") + JSON.stringify(body);
  return stringToSign;
}
```

Second the public key file `pubKeyPem` associated with the `headers['X-VaultAPI-CertificateID']` value is retrieved.

```javascript
  ...
  let fs = require("fs");
  let publicKeyFilename = headers["X-VaultAPISignature-CertificateId"];
  let pubKeyPem = fs.readFileSync(__dirname + '/PublicKeys/' + publicKeyFilename + '.pem');
```

Finally the messages signature which comes from the `headers['X-VaultAPI-Signature']` is validated against the `stringToSign` and the public key file `pubKeyPem` using the method `validateSignUsingCrypto`.

```javascript
  ...
  let signature = headers['X-VaultAPI-Signature'];
  let verified = validateSignUsingCrypto(stringToSign,signature,pubKeyPem);
  return verified;
}
...
```

`crypto` verifies the `stringToSign` using the public key using `verify`.

```javascript
function validateSignUsingCrypto(stringToSign,signature,pubKeyPem)
/**
 * Validate the string-to-sign using the public key with Crypto
 * 
 * :param stringToSign: local string to sign
 * :param signature: the request signature from Vault
 * :param pubKeyPem: the Vault public PEM key required for verification
 * 
 * :return: verified: true/false whether the request has come from Vault
 * 
 */
{
  console.log('validateSignUsingCrypto starts');
  const hashAlgo = 'RSA-SHA256';

  // Verify the string-to-sign against the signature with the public key
  const verifier = crypto.createVerify(hashAlgo);
  verifier.update(stringToSign);
  const verified = verifier.verify(pubKeyPem, signature, 'base64');
  console.log('validateSignUsingCrypto=' + verified);
  return verified;
}
```

##### Send Message to the SQS inbound queue

Providing the message was successfully validated it is then sent to the SQS inbound queue **vsdk-spark-sample-external-queue** using the method `enqueueMessage`. In order to process the message only the `body` is required, therefore only this part of the message is sent to the SQS queue as a method parameter. In addition the `queueURL` is passed to identify the SQS queue based on the environment value set during configuration. 

```javascript
    ...
    if (isValidMessageProm) {
      enqueueMessage(queueURL,body);
    }
    ...
```

The method `enqueueMessage` uses the package 'aws-sdk' to en-queue a new message to an SQS queue. First a service object called `sqs` is created using the method `AWS.SQS`. A message for queuing is then created in the form of a message parameters (`params`) json string. This contains the message body and queue URL. The `body` is converted to a string with the outer brackets removed. For the `queueURL` the full URL is needed to identify the queue. Finally, the sending of the message parameters is done with the method `sqs.sendMessage`.

```javascript
function enqueueMessage(queueUrl,body)
...
{
  let queueName = queueUrl.split("/")[4];
  console.log('En-queuing Spark Message to queue "' + queueName + '"');

  let AWS = require('aws-sdk');
  let queueRegion = queueURL.split(".")[1];
  AWS.config.update({region: queueRegion});  // e.g. 'us-east-2'
  // Create an SQS service object
  let sqs = new AWS.SQS({apiVersion: '2012-11-05'});
  // Construct the message parameters
  let bodyString = JSON.stringify(body, null, 2);
  let params = {
    DelaySeconds: 10,
    MessageBody: bodyString,
    QueueUrl: queueURL
  };

  sqs.sendMessage(params, function(err, data) {
    if (err) {
      console.log("Error", err);
    } else {
      console.log("Success", data.MessageId);
    }
  });
}
```

Here is an example of the message body placed on the SQS inbound queue **vsdk-spark-sample-external-queue**.

```
{
  "vault_host_name": "sample-spark-vault.vaultdev.com",
  "vault_name": "Java SDK Spark",
  "queue_name": "vsdk_aws_queue_sample__c",
  "enter_queue_timestamp": "2019-03-01T12:15:15Z",
  "send_attempt": 1,
  "message_id": "21fce7a3-2bc0-48b6-92ef-d742ac74d980",
  "send_message_timestamp": "2019-03-01T12:15:18.616Z",
  "message": {
    "attributes": {
      "sessionId": "DCBBEA4800B6004C1CF7A8B1823F...",
      "event": "trigger 'AFTER_INSERT'",
      "object": "vsdk_loan_approval__c"
    },
    "items": [
      "V1R000000000204",
      "V1R000000000205"
    ]
  }
}
```

##### Return a response message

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
The validation and en-queuing of the message into the SQS inbound queue **vsdk-spark-sample-external-queue** is now complete.

### Step 5 - AWS Finance Logic

Messages placed in the SQS inbound queue **vsdk-spark-sample-external-queue** are processed automatically using the lambda function **vsdkSparkSampleProcessMessage**. As with the previous lambda example, this function can be written in a language of your choice. In this sample **Python 3.7** is used as it's good for retrieving queue item and making REST API calls back to Vault. 

In AWS there are a variety of different ways to handle errors. As such it's recommended to handle errors using your typical approach.

The `lambda_handler` is used as the main program handler. It starts by retrieving the message from the queue. Since the example uses bulk processing to make the integration more efficient, the message can contain multiple record id's. In order to process them together these are added to an array of `batchIds[]`. `vaultUpdateObjectAWSFinanceDetails` is then called to retrieve further details of the **loan approval** record from Vault, to generate a quote and write these details back to Vault. If a session id was included as a message attribute from when the Spark message was created this will be contained in the value `attributes.get('sessionId')` and will therefore be used to make Vault REST API calls.

```python
def lambda_handler(event, context):

    # Variables
    batchIds = []
    vaultObject = 'vsdk_loan_approval__c'

    # Retrive record from SQS queue entry
    record = event['Records'][0]
    messageId = record.get('messageId')
    print("messageId: " + messageId)

    # Retreive details from the SQS record's message body
    bodyString = record.get('body')
    body = json.loads(bodyString)
    messagecontents = body.get('message')
    # Attributes
    attributes = messagecontents.get('attributes')
    vaultEvent = attributes.get('event')  # i.e. 'External update'
    vaultSessionId = attributes.get('sessionId')

    # Items
    messageItems = messagecontents.get('items')
    for messageItem in messageItems:
        
        vaultId = messageItem
        print("vaultId: " + vaultId)

        # Add the Vault Id currently being processed to the list of 
        # batch Ids
        batchIds.append(vaultId)
        
    # Update the specified object record via the Vault REST API, to set the 
    # AWS Finance Quote fields for all the items in the batch
    processedStatus =  vaultUpdateObjectAWSFinanceDetails(vaultObject, batchIds, vaultEvent, vaultSessionId)

    return {
        'statusCode': 200,
        'body': "Function processed"
    }
...
```

##### Retrieve additional **loan approval** details from Vault

In order to facilitate calling the [Vault REST APIs](https://developer.veevavault.com/docs/#rest-api) a python file called **vault_rest.py** has been included in the project which includes the functions:

1.  `vaultLogin()` - Make the Vault login request, capture session id for the specified username
    and password
2.  `vaultPut()` - Make an HTTP PUT request to Vault for single records
3.  `vaultPutBulk()` - Make an HTTP PUT request to Vault for bulk processing
4.  `vaultPost()` - HTTP POST request to Vault
5.  `vaultGet()` - Make an HTTP GET request to Vault
6.  `apiProcessedStatus()` - Determine whether the REST API call was processed successfully

This is made available in the main lambda handler using `import vault_rest as vr`.

First a vault session id is obtained for which to make REST API calls. If one is passed as a parameter this will be used, otherwise one can be generated using `vr.vaultLogin` which uses the environment variable values `VaultIntegrationUser` and `VaultIntegrationPassword`. Should you plan to use a service account for the integration, this method should be used. A [VQL query](https://developer.veevavault.com/vql/#introduction-to-vault-queries) is then constructed from which to retrieve the additional **loan approval** records from vault for all of the provided batch ids in bulk. Calling `vr.vaultPost` returns the results of the VQL data as a JSON object. 

```python
def vaultUpdateObjectAWSFinanceDetails(vaultObject, batchIds, vaultEvent, currVaultSessionId):
    """
    Update the AWS Finance Quote Detail fields, where they haven't already been 
    populated.

    :param vaultObject: the name of Vault Object being updated
    :param batchIds: array of Vault Objects to be processed
    :param vaultEvent: event in Vault the message was created from
    :param currVaultSessionId: the Vault sessionId provided in the Spark message

    :return: processedStatus: Whether the Vault call was successful
    """

    # Obtain session id from username/password if it isn't provided in the Spark message
    if not currVaultSessionId:
        sessionId = vr.vaultLogin(VaultRESTApiBaseUrl, VaultIntegrationUser, VaultIntegrationPassword, VaultClientId)
    else:
        sessionId = currVaultSessionId
    print("sessionId: " + str(sessionId))

    # Retreive the records for the specified batches
    vqlQuery = "SELECT id, name__v, surname__c, item__c, loan_amount__c, loan_period_months__c, number_of_quotes__c "
    vqlQuery = vqlQuery + " FROM " + vaultObject
    vqlQuery = vqlQuery + " WHERE id CONTAINS ("
    for batchId in batchIds:
        vqlQuery = vqlQuery + "'" + batchId + "',"
    vqlQuery = vqlQuery[:-1] + ")"
    vqlQuery = vqlQuery + " LIMIT " + VaultVQLPageLimit
    print("vqlQuery : " + vqlQuery)

    restAPIResponseStr = vr.vaultPost(VaultRESTApiBaseUrl + 'query', {'q': vqlQuery}, sessionId, VaultClientId)
    processedStatus = vr.apiProcessedStatus(restAPIResponseStr, VaultAPIBurstLimitCutoff)
    response = json.loads(restAPIResponseStr.content)
    queryData = response.get('data')

```

##### Generate a Quote

A check is made to make sure the VQL query ran successfully and that the [API burst limit](https://developer.veevavault.com/docs/#api-rate-limits) wasn't breached. If so, the JSON data returned from the VQL query will be used to generate an AWS finance quote for each row in the `queryData` record by calling `generateLoanApprovalQuotes`.

In this example [VQL paging](https://developer.veevavault.com/vql/#paginating-results) is used, so should the number of rows return by the query be very big the processing can be done in batches.

```python
...
if ((processedStatus != vr.VAULT_REST_API_BURST_BREACH) and (processedStatus != vr.VAULT_REST_API_FAILURE)):
        hirePurchaseQuotes = generateLoanApprovalQuotes(queryData, vaultEvent)
        ...
```

For each record a quote is generated in the function `generateLoanApprovalQuotes`. A json array stored details of these quotes for which each row has the following values populated:

1.  `id` - Vault object id
2.  `quote_reference_number__c` - Quote reference combining the customers initial, surname, item and datastamp
3.  `quote_received_date__c` - Date/time when the quote is created
4.  `interest_rate_annually__c` - Annual interest rate, based on event
5.  `monthly_payment__c` - Monthly repayment amount
6.  `total_repayable__c` - Total repayment amount
7.  `approval_status__c` - Approval status
8.  `number_of_quotes__c` - Unique quote sequence number per loan approval record

The json array is populated in such a way as to be able to perform a bulk update to vault in the following step.

```python
    ....
    # Create a JSON body for the bulk update of the object
    loanApprovalQuotesJson = []

    # For each row, generate a new quote and add it to a JSON object
    # for the subsequent bulk update in Vault
    for row in queryData:
        
        # Retreive record values
        objId = row['id']
        objForename = row['name__v']
        objSurname = row['surname__c']
        objItem = row['item__c'] 
        objAmount = row['loan_amount__c'] 
        objPeriod = row['loan_period_months__c'][0]
        objNumberOfQuotes = row['number_of_quotes__c'] 
        
        # Set Loan Approval Quote Details
        
        # Calculate the repayable amounts
        annualInterestPercentage = 15
        # Give discount for requotes
        if (vaultEvent == 'Loan re-quote'):
            annualInterestPercentage = 12

        interestRateAnnual = str(annualInterestPercentage)+'%'
        periodInYears = int(objPeriod[:2]) // 12
        currYear = 1
        totalRepayable = objAmount;
        while currYear <= periodInYears:
            totalRepayable = totalRepayable // 100 * (100+annualInterestPercentage)
            currYear += 1
        monthlyRepayable = round(totalRepayable // int(objPeriod[:2]))
        totalRepayable = monthlyRepayable * int(objPeriod[:2])  

        # Get the current timestamp when the batch is run
        currDate = datetime.datetime.now()
        quoteDatestamp = currDate.replace(microsecond=0).isoformat() + '.000Z'

        # Create Quote Ref Number using sample format <initial>-<surname><item>-<currDateTime>   
        quoteRefNo = (objForename[0] + '-' + objSurname + objItem[:3] + currDate.strftime('%Y%m%d%H%M%S')).upper().replace("'","")
        
        if not objNumberOfQuotes:
            numberOfQuotes = 0
        else:
            numberOfQuotes = objNumberOfQuotes + 1
        
        # Set the approval status
        approvalStatus = 'approved__c'
        if objAmount > 100000:
            approvalStatus = 'rejected__c'

        loanApprovalQuotesJson.append({
            'id': objId,
            'quote_reference_number__c': quoteRefNo,
            'quote_received_date__c': quoteDatestamp,
            'interest_rate_annually__c' : interestRateAnnual,
            'monthly_payment__c' : monthlyRepayable,
            'total_repayable__c' : totalRepayable,
            'approval_status__c' : approvalStatus,
            'number_of_quotes__c' : numberOfQuotes
            
        })
   
    return loanApprovalQuotesJson
    ....
```

##### Write **loan approval quote** details to Vault

`vaultSetObjectAWSFinanceDetails` is responsible for writing the loan approvals quotes records back to vault.

```python
processedStatus = vaultSetObjectAWSFinanceDetails(hirePurchaseQuotes, vaultObject, sessionId)
```

In `vaultSetObjectAWSFinanceDetails`, `vr.vaultPutBulk` is used to perform a bulk update on the object `vsdk_loan_approval__c`.

```python
def vaultSetObjectAWSFinanceDetails(loanApprovalQuotes, vaultObject, sessionId):
    ...
    # Run the bulk update inserting the AWS quote details
    url = VaultRESTApiBaseUrl + 'vobjects/' + vaultObject
    params = {
        'client_id': VaultClientId
    }

    restAPIResponseStr = vr.vaultPutBulk(url, params, loanApprovalQuotes, sessionId)
    processedStatus = vr.apiProcessedStatus(restAPIResponseStr, VaultAPIBurstLimitCutoff)
    return processedStatus
    ...
```

The update is now complete, at which stage the message is automatically removed from the SQS queue.

  
