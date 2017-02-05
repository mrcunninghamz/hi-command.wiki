# Welcome to the hi-command wiki!
This is a aws lambda function that is called upon by a slash command from slack. 
### Overview
* Create a custom slack integration: slash command
* Create an AWS Lambda function
* Create an AWS Gateway service for an API endpoint

## Technology Prereq:
* Aws User Account
* Slack team
* Visual Studio with the latest .netcore: [click here](https://www.microsoft.com/net/core#windowsvs2015)
* Visual Studio AWS Toolkit: [click here](https://aws.amazon.com/visualstudio/)


## Getting Started

### Setting up Slack
* Go to your integrations page: http://[your slack team name].slack.com/apps/build/custom-integration
* Click on "Slash Commands".
* Create a command, in this case "/hi".
* Click "Add Slash Command Integration".
* In the next page take note of the "URL" field. 
    * This will be the AWS Gateway API endpoint we create.
* Make sure "Method" is set to "POST".
* The "Token" field is for added security, we will not be secure... (for fun!).
* Set "Customize Name" to "hi-command".
* The other fields are optional at this point.
* Click "Save Integration".

### Publish the hi-command project to an AWS Lambda instance
* Pull the code down and checkout the "develop" branch.
* Open the solution
* Notice two projects
    * HiCommand
         * This is the project we want to publish
    * HiCommand.Tests
         * This is the test project
* Right click on "HiCommand"
* Select "Publish to AWS Lambda..."
    * If you do not see this please get the latest AWS Toolkit [here](https://aws.amazon.com/visualstudio/).
    * ![publish](https://i.imgsafe.org/761973cc21.png)
* In the next screen click the little icon to add an aws account, ![add](https://i.imgsafe.org/76317bc6a7.png).
    * You will need your "Access Key ID" and "Secret Access Key" from your AWS account.
        * You can get this by logging into your AWS account and click the drop down below to view "Your Security Credentials"
        * ![security](https://i.imgsafe.org/764212dda8.png)
    * Click "Access Keys (Access Key ID and Secret Access Key)" on the following page.
    * This opens an accordion which you can then click "Create New Access Key".
    * A modal opens, click "Show Access Key". Copy and Paste these values to the dialog in Visual Studio.
    * ![dialog](https://i.imgsafe.org/7656de4a1f.png)
* Your account will show up in the drop down.
* Enter a "Function Name", in this case "HiCommand".
* Click "Next".
* In the "Role Name" field select "PowerUserAccess" Under the "New role based on AWS manged policy" section.
* Click "Upload".


## How the solution with an AWS Lambda function using Visual Studio was created
* Open Visual Studio
* Create a new project
    * Under installed templates select "AWS Lambda", if you don't see these templates please get the latest AWS Toolkit     [here](https://aws.amazon.com/visualstudio/).
        ![new project](https://i.imgsafe.org/75b97c79ad.png)

    * Select "Empty Function" on the next screen and click "Finish"
        ![empty function](https://i.imgsafe.org/75e2ba2b60.png)
* This creates the project
    * You will notice that there are more references added to the Hi-Command project because we want to utilize the Lambda Proxy option with our API Gateway.

### References
* Your first slash command: [click here](https://api.slack.com/tutorials/your-first-slash-command)
* Using the AWS Lambda Project in Visual Studio: [click here](https://aws.amazon.com/blogs/developer/using-the-aws-lambda-project-in-visual-studio/)