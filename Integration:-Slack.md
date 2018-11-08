# Slack Integration

## Proof of Concept

TODO

## Integration Notes

###  1.) Create slack app and bot
 Before we create a slack bot you must first create an application for your slack channel.
 From your slack channel's admin settings page, click on "configure apps" on the left. You should end up on a screen like the one shown below. Click build in the upper right.
![Click build](https://s3.us-east-2.amazonaws.com/software-fundamentals-images/images-for-slack-integration-wiki/Screen+Shot+2018-11-07+at+8.59.55+PM.png)

From this screen select a name for your app and click "create app"
![Select app name](https://s3.us-east-2.amazonaws.com/software-fundamentals-images/images-for-slack-integration-wiki/Screen+Shot+2018-11-07+at+9.03.35+PM.png)

From the configuration page of the new app, select "Event subscriptions" from the side panel and toggle the event subscriptions on, and then click the "Add a bot user" button:
![event subscriptions 1](https://s3.us-east-2.amazonaws.com/software-fundamentals-images/images-for-slack-integration-wiki/Screen+Shot+2018-11-07+at+9.22.38+PM.png)
![event subscription 2](https://s3.us-east-2.amazonaws.com/software-fundamentals-images/images-for-slack-integration-wiki/Screen+Shot+2018-11-07+at+9.23.51+PM.png)

On the next page select a name for the bot user and make it appear always online:
![create bot](https://s3.us-east-2.amazonaws.com/software-fundamentals-images/images-for-slack-integration-wiki/Screen+Shot+2018-11-07+at+9.24.57+PM.png)

Now under the "subscribe to bot events" category on the "Event subscriptions" tab add a message.im event to your bot:
![message event](https://s3.us-east-2.amazonaws.com/software-fundamentals-images/images-for-slack-integration-wiki/Screen+Shot+2018-11-07+at+9.26.10+PM.png)

###  2.) Create an AWS lambda function to handle messages
###  3.) Use AWS API Gateway to create an HTTP endpoint for your lambda function
###  4.) Connect your Slack bot to your AWS HTTP endpoint
Under the event subscriptions tab of your Slack channel's settings, add the URL for your AWS API gateway:
![event subscription api](https://s3.us-east-2.amazonaws.com/software-fundamentals-images/images-for-slack-integration-wiki/Screen+Shot+2018-11-07+at+10.31.33+PM.png)
Slack will not send requests to this API until it has been verified with a challenge. Slack will send a post request to your API with a randomly generated string it puts in the "challenge" field of the request. Your lambda function needs to detect when this field is present and echo the string back in the body of the HTTP response.
