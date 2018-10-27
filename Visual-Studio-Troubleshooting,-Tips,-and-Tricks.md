### To Update Visual Studio Project Database:  
1) Search "Package Manager Console" in the "Quick Launch" search bar (located at the very top right of the VS screen) and click the first search link  
2) Type "drop-database" into the console that loads in a window to the bottom-left of the Visual Studio screen (the command prompt will be "PM>". You may also have to type "Y" to allow the command to continue running after a certain point.  
3) Once the "drop-database" command has finished, type "update-database" into the PM> command prompt. Now the project database is up to date!  
  
### Removing the white and red 'minus' warning signs next to the "blockly" folders and files:  
1) Be sure you have the "FundamentalsChatbot.sln" solution open in VS (Not the blocklybot github file folder).  
2) Delete the "blockly", "closure-library", and "lib" folders from the "wwwroot" directory in the "BotBuilder.Web" section of the solution.  
3) Re-run the solution by clicking the green arrow button in the top center of the VS window's second tool bar (so, the tool bar that contains the "open" folder icon, the "save" floppy disk icons, etc.). This should cause the folders you just deleted to rebuild correctly and show up in the "wwwroot" directory without any errors.