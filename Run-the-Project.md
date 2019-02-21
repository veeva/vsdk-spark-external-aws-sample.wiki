# Run the Project

To see the project in action, configure the  [debugger](https://developer.veevavault.com/sdk/#Debug_Setup) and set breakpoints or  [deploy](https://developer.veevavault.com/sdk/#Deploy) the code to your vault. Once the project is in debug or deployed to vault, you can run the project.

There are two parts to this project: 
* Create a AWS Hire Purchase quote record in vault. This triggers the AWS Finance application to generate a quote and use Vault's REST API's to update the quote details for the AWS Hire Purchase quote record in vault.
* Get a re-quote for the same record from the previous part by calling the record action **Requote from AWS Finance**. As previously the Vault's REST API's are used by AWS to update the quote details.

## Part 1

1.  Navigate to your  **Admin -> Business Admin -> vSDK AWS Hire Purchase Quote** tab in your vault and  **Create** a new record:    

    <img src="/uploads/a96d117a5b1dfa538e64d2157177f62c/2019_02_21_10_20_32_Veeva_Vault_Admin_vSDK_AWS_Hire_Purchase_Quote.png"  label="step1" width="90%">
   
2.  Enter values in the following fields:
    *  **Forename** e.g. John 
    *  **Surname** e.g. Smith 
    *  **Item** e.g. Bicycle
    *  **Loan Amount** e.g. 2000
    *  **Loan Period (Months)** e.g. 36

    <img src="/uploads/bf02c1fee14bc00fa95d3fbb6098b59e/2019_02_21_10_42_27_Veeva_Vault_Admin_vSDK_AWS_Hire_Purchase_Quote.png"  label="step2" width="90%">

3.  Click  **Save**.
4.  Verify that the **Approval Status** field has been updated to Pending Finance Approval, by the trigger vSdkAwsQueueSampleTrigger. The **Approval Status** field will be updated to Pending Finance Approval.

    <img src="/uploads/8e932b34c8f5bebc193a4192b58d3025/2019_02_21_10_57_07_Veeva_Vault_Admin_vSDK_AWS_Hire_Purchase_Quote.png"  label="step4" width="38%">

5.  Wait a moment then refresh the browser page
6.  Verify the AWS finance application has generate a quote and provided details by populating the fields in the **AWS Finance Details** section.

    <img src="/uploads/e9f165b2652deeddc42d676c267d1820/2019_02_21_12_13_07_Veeva_Vault_Admin_vSDK_AWS_Hire_Purchase_Quote.png"  label="step4" width="70%">

That completes the first part of the example. The second part will cover using a record action to get a re-quote.

## Part 2

1.  Open the **vSDK AWS Hire Purchase Quote** record created in **part 1**.
2.  Click the custom actions menu and select **Requote from AWS Finance**.

    <img src="/uploads/756116a6b3d3ea32dc460e8e46037448/2019_02_21_12_21_11_Veeva_Vault_Admin_vSDK_AWS_Hire_Purchase_Quote.png"  label="step2" width="90%">

3.  Verify that the **Approval Status** field has been updated to Pending Finance Approval, by the trigger vSdkAwsQueueSampleTrigger. The **Approval Status** field will be updated to Pending Finance Approval.

    <img src="/uploads/8e932b34c8f5bebc193a4192b58d3025/2019_02_21_10_57_07_Veeva_Vault_Admin_vSDK_AWS_Hire_Purchase_Quote.png"  label="step3" width="38%">

4.  Wait a moment then refresh the browser page
5.  Verify the AWS finance application has generate a re-quote and provided details by populating the fields in the **AWS Finance Details** section. The interest rate will have changed from 15% to 12% and quote reference number will have been updated.

    <img src="/uploads/ecaf7352c9acf2b2c1527f15c3a88903/2019_02_21_12_28_56_Veeva_Vault_Admin_vSDK_AWS_Hire_Purchase_Quote.png"  label="step5" width="70%">

That completes the sample project. Please refer to the wiki pages and code for more details about the project.