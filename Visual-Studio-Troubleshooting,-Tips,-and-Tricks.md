### To Update Visual Studio Project Database:  
1) Search "Package Manager Console" in the "Quick Launch" search bar (located at the very top right of the VS screen) and click the first search link  
2) Type "drop-database" into the console that loads in a window to the bottom-left of the Visual Studio screen (the command prompt will be "PM>". You may also have to type "Y" to allow the command to continue running after a certain point.  
3) Once the "drop-database" command has finished, type "update-database" into the PM> command prompt. Now the project database is up to date!  
  
### Removing the white and red 'minus' warning signs next to the "blockly" folders and files:  
1) Be sure you have the "FundamentalsChatbot.sln" solution open in VS (Not the blocklybot github file folder).  
2) Delete the "blockly", "closure-library", and "lib" folders from the "wwwroot" directory in the "BotBuilder.Web" section of the solution.  
3) Re-run the solution by clicking the green arrow button in the top center of the VS window's second tool bar (so, the tool bar that contains the "open" folder icon, the "save" floppy disk icons, etc.). This should cause the folders you just deleted to rebuild correctly and show up in the "wwwroot" directory without any errors.  
  
### Adding New Custom Blocks  
1) First, click the "Show All Files" button in the "Solution Explorer" tool bar (this button looks like three files)   
2) Navigate to the "google-blockly" file in the "BotBuilder.Web" section of the "Solutions Explorer" window - the folder will look grayed out, but this is to be expected.  
3) Navigate to the "blocks" directory, and add a new .js file with your custom blocks' JSON code.  
4) Next, navigate to the "generators/javascript" directory and add a new .js file with your custom blocks' javascript code.  
5) You will also need to add your new custom blocks to the tool box for them to show up in the blockly workspace window on the website, so navigate to "Views/Sharted/_ToolboxPartial.cshtml" in the "BotBuilder.Web" section of the "Solutions Explorer" window. Follow the example of adding SMS blocks at the end of this file.  
6) You now have to explicitly run the "build.py" script in the "google-blockly" directory. This can be done in a Python shell (running Python 2), and needs to be run each time you update the "blocks" or "generators" code.  
7) Go try out your new custom blocks!  