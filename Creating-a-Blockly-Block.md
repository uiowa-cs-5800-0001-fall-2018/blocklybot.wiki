# Adding New Custom Blocks

This process assumes you have created a block using the [Blockly Developer Tools](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html), and you are trying to integrate the block definition and generator stub into our project.

1. If performing this process in Visual Studio, enable the "Show All Files" option button in the "Solution Explorer" toolbar (this button looks like three files). 

![Show All Files option circled in red](https://i.stack.imgur.com/NmkhK.png)

2. Navigate to the "BotBuilder.Web/google-blockly/" folder - this folder will look grayed out inside Visual Studio.
3. Navigate to the "blocks" subfolder and add a new .js file with your custom block's block definition. Look at sms.js for an example. This step tells Blockly the "definition" of the block that you want to create.
4. Next, navigate to the "generators/javascript" subfolder and add a new .js file with your custom block's generator stub. Look at sms.js for an example. This step tells Blockly how to convert your block to JavaScript.
5. You will also need to add your new custom blocks to the toolbox. Open the "BotBuilder.Web/Views/Sharted/_ToolboxPartial.cshtml" file and add a `<block type="##BLOCK_TYPE##"></block>` inside the appropriate category, replacing ##BLOCK_TYPE## with the type property from your block definition.
6. Run the "BotBuilder.Web/google-blockly/build.py" script in a Python 2 environment. This needs to be run each time you update the "blocks" or "generators" code, because the blockly files are not updated automatically.
7. Start the project in Visual Studio and try out your new custom block!