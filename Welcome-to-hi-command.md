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
** This will be the AWS Gateway API endpoint we create.
* Make sure "Method" is set to "POST".
* The "Token" field is for added security, we will not be secure... (for fun!).
* Set "Customize Name" to "hi-command".
* The other fields are optional at this point.
* Click "Save Integration".

### Create an AWS Lambda function using Visual Studio
* Open Visual Studio
* Create a new project
** Under installed templates select "AWS Lambda", if you don't see these templates please get the latest AWS Toolkit [here](https://aws.amazon.com/visualstudio/)
![new project](https://i.imgsafe.org/75b97c79ad.png)

### References
* Your first slash command: [click here](https://api.slack.com/tutorials/your-first-slash-command)
* Using the AWS Lambda Project in Visual Studio: [click here](https://aws.amazon.com/blogs/developer/using-the-aws-lambda-project-in-visual-studio/)