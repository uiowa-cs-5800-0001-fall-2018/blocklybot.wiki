# Reddit Integration

## Proof of Concept
```py
import praw


reddit = praw.Reddit(client_id='7IOmu3D4e37xg',
                     client_secret='CpoELMSztuxaoibq-Y1stThofCg',
                     password='Iwilltellyou',
                     user_agent='BloclyBot ',
                     username='blocklybot')

subreddit = reddit.subreddit('blockly or any subreddit')
```
## Integration Notes
1) In order to create, reddit integrated bot, you need to have a reddit account which will allow you to create a new app, go to www.reddit.com  click the sign up button top right corner.
![create account](https://user-images.githubusercontent.com/43153333/48310674-3f7f7300-e558-11e8-82ae-dd0ddf0e73f1.png)


2)	After creating an account,  go to the preference or go to this URL https://www.reddit.com/prefs/apps (NB: you need to login here) click the preference on the top right corner then click create a new app left bottom 
![client_id](https://user-images.githubusercontent.com/43153333/48310696-9ab16580-e558-11e8-99d7-793c4448039a.png)

3)	After creating  App please  fill app name, type of the application, name and description Then click the create app button  
![app_name](https://user-images.githubusercontent.com/43153333/48310714-fc71cf80-e558-11e8-9814-71041862885c.png)

4)	Now we can get our reddit API client key, client Secret 
![client_id](https://user-images.githubusercontent.com/43153333/48310732-65594780-e559-11e8-8215-2d32c392da2d.png)

Using the Python Reddit API Wrapper (praw), we can communicate with reddit.