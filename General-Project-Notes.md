
**6/3/15:** We wiped the version of blockly that was being used and are starting over. The previous parts that were modified had bad documentation and created a few glitches so we decided to start from scratch since we want to create a custom navigation system anyways. 

**6/3/15:** From now on comments for edited code should be defined as follows:

     //#region NNB_Title

     code stuff

     //#endregion 
 
**6/16/15:** Referred to when creating the comments section is Important Blocks. Important Blocks are any block that can stand on its own without being connected. Non-important blocks are the blocks which need to be connected to important blocks.

**7/1/15:** The Quick Reference Guide contains every block with detail about it. Each block in the Quick Reference Guide has an anchor tag around the header of the block name. The anchor tag is equivalent to the type of the block. They type is an attribute of the block in the XML.

**7/7/15:** In block.js there is a function called getConnections. The description is "Returns all connections originating from this block.". May be helpful when trying to do connections by keypress.

**7/14/15:** Block prefixes will handle up to 701 blocks nested or down after that the getAlphabetical no longer handles letters. 

**7/15/15:** We are using the xml to put blocks from the toolbox to the workspace since the toolbox is very nested into the workspace and you cannot add blocks from the toolbox to the workspace without a mouse click. This way we can put blocks via the keyboard instead.

**7/16/15:** Each p tag in the right-hand comment box has an id equal to the id of the corresponding block. These are assigned in tree_view.js displayComments().

**7/16/15:** There is a function Blockly.hideChaff() - this hides the flyout when called.

**Prefixes:** For the first 26 function the first prefix is a letter based on how far down you are. If the blocks exceed 26 for non connected blocks it goes into double letters for ex. AA1. We use a period to show any block that is nested and add more periods for how deeply nested the block is ex. A1.1. If we go down the number increases us until the outter most block is changed. First block is A1.1 Second block is A1.2. Lastly if we have a value we get a lower case letter added to the end ex. A1.2.1a

** About Reading the Menu**  
     The default strings for each block in Blockly are stored in messages.js however, each block is formed by a concatenation of several different strings and there was no reasonable way to procedurally combine the strings for each block. That is where the blockToString() function comes in, it contains a switch statement that takes the blocks type and returns the string for that block.
     The readToolbox() function is called after menu_navDown() or menu_navUp() is called to read the block. It calls blockToString() and updates an invisible Div <blockReader> on the page that has an aria _assertive_ attribute attached. It then puts the _aria-labelledby_ attribute on the category and has it labelled by the div. On change, the label of the category will be changed by the _assertive_ attribute which causes the block to be read immediately.
     When blocks are added to the workspace the inputs can be edited audibly by altering the parts of the strings enclosed in '' that usually contain a letter 'A' or word 'variable'. 