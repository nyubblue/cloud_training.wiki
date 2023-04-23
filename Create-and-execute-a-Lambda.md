1. Create an S3 bucket : no tick checkbox "Block all public access" => finish
2. Create a Lambda Function
- enter "function name"
- Runtime : node.js 12.x/Java 
- Permission : default
3. add a Trigger:

- On the Add Trigger screen, select “S3” as the trigger 
- Select the S3 bucket name for the Bucket 
- For Event Type, select “All object create events”.
Note : This means that anytime a file is created (or uploaded) to the selected S3 bucket, the lambda function will be triggered .
- Acknowledge the Recursive invocation message  checkbox
- Click the Add button . *Congratulations, you’ve added a trigger*

4. Configure Test event

- Click on the Test button on the upper right-hand corner, to configure test event(s).
- Ensure the Event template is "Hello World".
- For the Event name enter "TestEvent".
- Update the JSON to the statement below, replacing the string value with your name.
   {
   "key1": "Place your name here"
   }

5. Modify a Lambda Function
Replace the code with the statement below, and save your code:
exports.handler = async (event) => {
    // TODO implement
    const response = {
        statusCode: 200,
        body: JSON.stringify('Hello ' + event.key1 + ' from Lambda!'),
    };
    return response;
};

- click "deploy"
6. Edit the "Basic Settings" section, and save the following values:
- click "Configuration" -> select menu left sibar "general setting" -> click edit at the content part to display "Basic Setting" section
 set Description = "My Test Function" and Timeout = "10 minutes"

7. Test a Lambda Function
- Click the Test button in the upper right-hand corner again to test your function.
The output will be displayed in the Execution results section at the top. Expand the Details to review the output.

8. add files to the bucket to trigger Function 👍 

- from S3 (created at first) upload file
- check if the lambda function is triggered:
  
  + click back the lambda console, and select my function to view its details
  + click "monitor"tab to view metrics that show the number of times the Lambda function is triggered as response to file(s) upload in the S3 bucket
  + You can view the detailed "Invocations" chart in the CloudWatch console. And click "View in metrics" at setting of "Invocations" chart .
At here, We can see my lambda function is triggered.


----END-----
