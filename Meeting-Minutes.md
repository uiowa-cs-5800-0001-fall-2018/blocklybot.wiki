# Presentation Prep - 3 December 2018  
* Everyone's checked through the slides to make sure they make sense  
* Demo directly linked to the slides, so the transition should be pretty smooth  
  
# Presentation Prep and Code Review - 2 December 2018  
* Slides mostly complete - everyone check them out/update them  
* Code mostly working - just a few issues to be resolved  
* Most front-end content has been updated and is ready to go  
  
# Breugger's Meeting - 29 November 2018  
* Several things left to do:  
    * Add content to "About" page, describing the team and the goal of BotBuilder
    * Add content to the "Contact" page, describing how to get in touch with the BotBuilder team (maybe link this page to the "About" page)
    * Add content to the "Docs" page, describing custom blocks and what they do/are used for. This will be more involved than the other two pages, and will allow contributions from several people  
    * Add content to the "Confirm Email" page, generated when a user successfully confirms their email. This could be anything, really, including useful next steps, javascript elements to interact with, etc. 
    * Add to slides (see the "Project Presentation Checklist" from a recent FSE email)  
    
# After class meeting 26 November 2018  
* Check Slack for "bootstrap chat window" example  
* New blocks being added  
* Front-end more fleshed out   
  
# Check-ins 12/13 November 2018  
* Harley working on Calendar blocks/interfacing with Google Calendar
* Cal working on Slack integrations  
* Rae working on extended conversations blocks
* Gaurav and Siddarth working on FB Messenger integration  
Some other ideas that will be nice if we can get to them:  
- Front page images   
- Demo window in work space/developer tools  
- Demo documentation   
- Cloning projects (would require database interactions)   
- "Public" projects available on front page   
    
# Meeting 8 November 2018  
Harley has been working on making an SDK for AWS - lambda functions can now be automatically created  
Rae has been working on "extended conversation" blocks that will allow users to ask-for-and-respond-to customer inputs  
Harley has been working on calendar blocks too  
Things to consider:  
* Should we create more "extended conversation" blocks, or would it be better/more useful to provide users with some good example projects? Maybe video/step-through tutorials? 
* We would need to include logic/processing abilities into "extended conversation" blocks to make them work the way we want them to - look into Shadow Blocks  
  
Action Items:  
- [ ] Look into Jira-assigned integrations, if you haven't already
- [ ] Update wiki page(s) with integration work  
- [ ] Ponder "Things to Consider" and discuss/explore options  
  
# Meeting 5 November 2018  
Demo day next week!  
Action Items:  
- [ ] Everyone add your updates to the appropriate wiki page(s)  
  
# Meeting 29 October 2018  
Visual Studio now configured the same on Windows and Mac (Gaurav's laptop was the first mac to be converted, so his machine will good for reference)  
Harley and Rae working on Advanced blocks (not sure what the criteria are - asking Aleksey tonight)  
Acceptance criteria are good overall, but need things that are higher level   
  
Action Items:  
- [ ] Create example conversations  
- [ ] Create higher-level blocks (ex: request and process user phone number)  
  
# Meeting 25 October 2018  

"Reading Documentation" Jira tickets up on the Jira site to provide some good resources for the IDEs, languages, concepts, etc. we're using  

Meeting minutes will likely move to the "blockly bot" repository so we can have everything in one place. Same is true for other wiki pages, including a new one on some common Visual Studio stumbling blocks and basic troubleshooting  
  
### Action Items:  
- [ ] Check out new Jira tickets  
- [ ] Keep working on individual tasks (Harley: AWS lambdas, Callum: AWS, Rae: New "chat specific" and get/post blocks, Kevin/Sid: FB integration, Gaurav: Front-end, Sammy: looking into chat bot "side bar" APIs) 

# Meeting 22 October 2018  
Progressive meeting at Bruegger's  
  
Harley: working on demo  

Kevin and Gaurav: looking into front-end development
- currently looking into Bootstrap 3 (which our web application uses)
- looking to migrate it to Bootstrap 4

Callum: Working with AWS to do pattern recognition/message processing    

Siddarth:  

Samuel: Working on Google Calendar block options    

Rae: Working on http get/post blocks  
- Found some good starter code; still need to implement and test  
- Slowed development cause of computer death last week  
  
### Action Items: 
- [ ] Check out https://docs.microsoft.com/en-us/aspnet/core/?view=aspnetcore-2.1 to get a better grasp of project structure/actions  
- [ ] Think about how to guide users through integrations 

# Meeting 18 October 2018  
Meeting at Breuggers

JIRA is up and running - everyone check "getting started" task assignments.  
Check JIRA issue #9 Reviewing Documentation for some good resources   
  
Also check the "Resources" page on the wiki for a list of the resources Harley sent to Slack  
  
Check out blocklybot code repository and look through   
  
Kevin working with FB integration  
Sammy looking into Dialogflow  

# Meeting 15 October 2018  
Harley has been working on a basic "click through" view  

Callum is looking into ViewJS to create views and make them easily exportable to other sites - ViewJS is a sort of replacement for JQuery  
Kevin has been doing work on Android studio and an SQL database (he will then be able to transfer from Android Studio to Blockly)  

We need to set up a feature tracker so we don't do overlapping things/don't forget features - Rae will contact UI-JIRA administrator tomorrow to set up a JIRA feature tracking project for the team. Then we can begin adding/delegating features more formally   

People can make a proofs-of-concept for other interfaces (Email, FB Messenger, etc.), similar to how Harley made one for Twillio.    
Try out things you feel comfortable with/interested in 

# Meeting 11 October 2018  
Harley has been working on a simple version of our web application - setting up the landing page, etc. Most of the effort is spent writing html, css, and javascript, so this effort should be reusable regardless of framework.

Sam found the following html template resources, which look like they might be very useful for various parts of the project.
* Traversy Media - AdminStrap - https://github.com/MoonbrightSoftworks/AdminStrap
* BootPress

If we continue with ASP.NET Core and AWS, we might use Beanstalk to handle the actual application. This would make deploying very easy.

# Meeting 8 October 2018  
Harley has worked on creating custom SMS interfacing blocks as a proof of concept  
  - In Blockly (Blockly developer tools)  
  - Basic program interacts with Twillio  
  - Works using AWS lambda functions (and API gateway)  
  - Has it working on his phone  
  - Currently, can only "remember" most recent message - this will (hopefully) be fixed once we implement a database  
  - Can be extended for other services  
  
Blockly Block Factory is another option for creating custom blocks  
  - What blocks would the user want?  
  - Creating a date-selection block, etc.  

Blockly has good support for Javascript, so look at using NodeJS for interfacing with a calendar, etc.  

Need to think about front-end: how will potential chat-bot builders interact with our site? What will it look like?  
  - Look at VueJS (easy to learn)  
  - HTML/Bootstrap (?)  
  - Check out potential page-flow from earlier meeting minutes  

Check out how to work with web API's: get, post, etc.  
  - Link for reference: https://schoolofdata.org/2013/11/18/web-apis-for-non-programmers/  

### Action Items:
- [ ] Complete team evals  
- [ ] Check out blockly code  
- [ ] Think of individual tasks

# Meeting 4 October 2018  
Brief recap of Monday's class session. Our progress sounds comparable to that of other teams.

Team member made interesting demo project with DialogFlow. This might be a cool way to extend our project, if we have the time.

Our current demo project has got three custom blocks defined in the workspace, and we're working on updating the Blockly code generator to be able to generate code that actually makes those blocks function.

Many different possible SMS services (Twillo being explored currently).
We'll need to create custom blocks for calendar interfacing, SMS services, etc. and make them available to the user through the toolbox.

AWS for database things (or perhaps Now?)

### Action Items: 
- [ ] Everyone look through Blockly intro (see link on Slack)  
- [ ] Look at Scratch Chatbot example: https://scratch.mit.edu/projects/120584554/#editor
    https://codelabs.developers.google.com/codelabs/blockly-web/index.html?index=..%2F..%2Findex#0  
    https://en.scratch-wiki.info/wiki/Creating_a_Chat_Bot  
  
- [ ] Add to the Project Requirements wiki page  

# Meeting 29 September 2018  
Meeting 29 September 2018

For progress report tomorrow: 
- Creating a platform for building appointment scheduler chat bots.
- React front end (?)
- Javascript back end
- Learning NodeJS (Lynda.com has node courses)
- Telegram (Samuel has been looking into this)

- Fill in 1+ user stories in the wiki section
- This will help with requirement gathering

# Meeting 24 September 2018  
Team reviewed Scratch, individuals may want to explore Scratch more in the future

Team had trouble attending 2018-09-22 group meeting, discussion was had about finding a better time

@hwaldstein played with the Blockly Developer Tools page for creating blocks, created three example blocks and an example Workspace.

It appears that Blockly uses code generators to generate user programs into any of JavaScript, Python, PHP, Lua, and Dart. We should consider making our web server in one of these languages.

Talked about different hosting options, mentioning: AWS, Digital Ocean, Microsoft Azure

@hwaldstein thought it might be easy to create callbacks as lambda functions. They're an easy unit of management, would fit with our use cases

### Action Items:
- [ ] @everyone explore Twilio API, complete at least one getting-started tutorial 
- [ ] @everyone fill out a sample chat bot program use case (under Wiki on this project)

# Meeting 22 September 2018  
Getting to know Scratch:

Pros:
- Scratch Blocks is a fork of Google's Blockly project, which is great because Google makes good products and documents them well
- Understandable API will (hopefully) be easy to work with/expand on
- So many examples will make it easy to learn Scratch (both for us, and for those who will use our Scratch Chat-Bot maker) – hopefully it will help us learn integrations to SMS/email (or whatever we decide) as well.
- Scratch blocks was created for our exact purpose. Its intention is to expand the use cases of scratch to more technologies. By making this project open source they hope that people, like ourselves, will create projects that use scratch blocks.

Cons:
- Some of the functionality might need to be paired back due to the limitations of Scratch blocks
- Blocks require a certain amount of “stand-alone”-ness, which may make some programming integration difficult.
- The blocks could be a bottleneck for our creativity.

General Thoughts:
- Scratch will place some limits on coding (language, implementation, etc.), which will be helpful in some ways – making it somewhat easier to decide what to use, how to do things – and restricting in other ways.
- Easily implementable UI will do a lot of the heavy lifting for us when it comes to site design.

Potential Chat Bot Uses:
- Appointment Scheduling
- Inquiring about services offered
- Inquiring about personal account/setting up an account (i.e. for utilities, phone service, etc.)
- Basic Tech Support
- Event registration/questions (such as the HelloVote example bot)

# First Meeting - 17 September 2018  
Server Ideas:
- C#
- Java
- Kotlin
- Django
- AWS

MVC (Model View Controller) Framework (?) 

Who are our users?
- People who want to create chat bots
- Low/no programming background (that’s where Scratch comes in)
- *Need to think about specific user cases*

Narrow Down Medium – SMS, Email, FB Messenger, etc.

Think about how to devise scratch grammar to fit one or two specific use case(s)

### Action Items:
- [ ] Look into Scratch (practice, get to know the interface)
- [ ] Come up with use cases – decide on case/set of cases by MONDAY
- [ ] Look into where/how chat bots are used (i.e.: appointment scheduler) 